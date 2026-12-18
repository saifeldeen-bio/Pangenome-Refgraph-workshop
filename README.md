# Pangenome-Refgraph-workshop
### A hands-on tutorial: construction and visualization of genetic variations

## What this tutorial covers

You will take a small set of linear genome sequences, build them into a single
pangenome graph, inspect the graph's structure directly (nodes, edges, and the
"bubbles" where haplotypes disagree), map a small sample to it, and visualize the result with **sequenceTubeMap**.


**Tools used**
| Tool | Role |
|---|---|
| `pggb` (PanGenome Graph Builder) | builds the graph directly from a set of haplotype FASTAs |
| `odgi` | inspect / summarize / visualize the graph (comes bundled with pggb) |
| `vg` | convert the graph into the index formats sequenceTubeMap reads |
| `sequenceTubeMap` | interactive tube-map visualization in the browser |

---
## Step 0 — Install WSL on windows:
Follow these steps to enable WSL and install Ubuntu:

### 1.1 Enable Windows Features and WSL
In the search box, search for `Turn WIndows features on or off`

<img width="1071" height="1044" alt="image" src="https://github.com/user-attachments/assets/faa2a8a0-a58e-4b7a-953c-7be2df3fd9df" />

In the pop-up menu, enable the following:
   * `Virtual Machine Platform`
   * `Windows Subsystem For Linux`

<img width="520" height="464" alt="image" src="https://github.com/user-attachments/assets/6df25474-cb36-41f8-bf4e-ca171c63dd84" />

Click OK, and restart when he asks to restart your PC. After restarting, type in the search box again `command prompt` and open it.
In the command prompt terminal, type `wsl --status`, you will see that WSL has been installed successfully

<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/8e799e1f-b7fc-4740-b19f-6dbad08ea0e9" />

Now you have to update WSL to get the latest version before we install Ubuntu. 

In the **Command Prompt Terminal** run:

```powershell
wsl --update
```

<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/3d7bc981-4f5c-4bb1-990e-425c74d6d3a5" />

After installation, go to `Microsoft Store` and search for `Ubuntu` and Get it!!

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/7f88bf3b-f2e9-4dbd-9a3a-524bd7c055e6" />

### 1.2 Launch Ubuntu

Once installed, open it from and set your username and password. Don't worry if you didn't see anything typed during the password step, it's a hidden process.

<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/fcbaf3f6-50cd-41bc-8e66-542cb21a1f47" />

#### Congratulations!!! Now you have Ubuntu Installed as subsystem on Windows!!
you can open Ubuntu Terminal from windows menu

---

## Step 1 — Install Miniconda & Configure Conda Channels

We use **Miniconda** to manage bioinformatics tools.

### 1.1 Download & install Miniconda (source: conda website)

```bash
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
```
After installing, close and reopen your terminal application or refresh it by running the following command:
```bash
source ~/miniconda3/bin/activate
```
Then, initialize conda on all available shells by running the following command:

```bash
conda init --all
```
### 1.2 Configure Channels (including BioConda)

```bash
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
conda config --set channel_priority strict
```



## Step 2 — Ceate and activate Conda environemt 

```bash
conda create -n refGraph
conda activate refGraph
```
## Step 3 — Install Required tools and libraries 

### `PGGP`
```bash
conda install bioconda::pggb
```

### `vg`
```bash
conda install bioconda::vg
```

### `samtools`
```bash
conda install bioconda::samtools
```

### `Yarn`
```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt update
sudo apt install yarn
```

or

```bash
# Install the required dependencies
sudo apt install curl gnupg
sudo mkdir -p /etc/apt/keyrings

# Add the Yarn GPG key
curl -fsSL https://dl.yarnpkg.com/debian/pubkey.gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/yarn.gpg

# Configure the Yarn repository
echo "deb [signed-by=/etc/apt/keyrings/yarn.gpg] https://dl.yarnpkg.com/debian/ stable main" | \
sudo tee /etc/apt/sources.list.d/yarn.list

# Update and install Yarn

sudo apt update
sudo apt install yarn
```


### `sequenceTubeMap`

```bash
git clone https://github.com/vgteam/sequenceTubeMap.git
cd sequenceTubeMap
npm install
```
---

## Step 4 — Prepare your input data

`pggb` wants **one multi-FASTA file** containing all the genomes/haplotypes you want in the
graph, each with a unique sequence name.
You can go to NCBI and Install some genomes for any species. and save them in `.fa` format

In this seesion, we have a lightweight synthetic dataset designed for the practical exercises in pangenome graph construction and analysis. It contains 10 artificial reference genomes incorporating SNPs and structural variations,
including insertions, deletions, duplications, and inversions. A corresponding BED file provides the genomic coordinates and annotations of these variants. Additionally, paired-end FASTQ files from a simulated diploid sample are provided, containing 
homozygous and heterozygous variants, including alleles shared with the reference genomes and novel variants. The dataset is intentionally small to enable graph construction, visualisation using Sequence Tube Map, and read mapping with vg Giraffe on 
standard laptops with limited computational resources (8 GB RAM).


you can find them inside the `datasets` directory provided with this repository.
Start with the combined `haplotypes.fa` file, which contains 10 reference genomes to index them:

```bash
bgzip haplotypes.fa
samtools faidx haplotypes.fa.gz
```

---

## Step 5 — Build the graph with pggb

The three parameters you must set:

| Flag | Meaning |
|---|---|
| `-n` | number of genomes/haplotypes (skip if you used PanSN-spec naming) |
| `-s` | segment length used for the initial all-vs-all mapping |
| `-p` | minimum percent identity accepted between segments |

A minimal run for a small, closely related set of sequences:

```bash
pggb -i haplotypes.fa.gz -n 4 -s 5000 -p 90 -t 8 -o out -M
```

- `-t` = number of threads
- `-M` = also emit a multiple sequence alignment (MAF) alongside the graph — handy
  for comparing directly against the graph output
- `-o` = output directory


if you have `Command terminated by signal 4` error, just run these commands

```bash
conda deactivate

conda create -n pggb072 \
    -c conda-forge \
    -c bioconda \
    pggb=0.7.2

conda activate pggb072
pggb -i haplotypes.fa.gz -n 4 -s 5000 -p 90 -t 8 -o out -M
```
What happens under the hood:

1. **wfmash** aligns every haplotype/genome against every other haplotype/genome (all-vs-all —
   there is no reference).
2. **seqwish** induces a variation graph from those pairwise alignments.
3. **smoothxg** locally re-aligns and "smooths" the graph so that regions which are
   linear in reality stay linear in the graph, rather than being fragmented into
   lots of tiny nodes.
4. **odgi** and **gfaffix** normalize and finalize the graph.

The main output is `out/*.gfa` — your pangenome graph.

---

## Step 6 — Inspect the graph structure directly

Open the GFA in a text editor — it's just three kinds of lines, which map exactly
onto the three signals we discussed earlier:

| GFA line | Graph concept | Example |
|---|---|---|
| `S` (segment) | **Node** — a piece of shared or private sequence | `S 14 ACGTACGT` |
| `L` (link) | **Edge** — a connection between two nodes | `L 14 + 15 + 0M` |
| `P` (path) | **Path** — one haplotype's full route through the nodes | `P sampleA#1#region 14+,15+,17+ *` |

A quick sanity check with `odgi`:

```bash
odgi build -g out/*.gfa -o graph.og
odgi stats -i graph.og -S
```

This reports the number of nodes, edges, and paths — a fast way to confirm the
graph has one path per haplotype and to see how much the sequence collapsed.

For a quick static "bandage-style" picture:

```bash
odgi viz -i graph.og -o graph.png -x 1500 -y 500
```

This draws each path as a colored horizontal band across the nodes — exactly the
same visual grammar as the tube map, just non-interactive. It's a good first look
before moving to the interactive version.

---

## Step 7 — Convert the graph for sequenceTubeMap

sequenceTubeMap reads `vg`'s own index formats: an **XG** index (the graph itself)
and a **GBWT** index (the haplotype paths, so it can draw a colored track per
haplotype rather than one flat consensus line).

```bash
# Graph -> XG
vg convert -x -g out/*.gfa > graph.xg

# Haplotype paths -> GBWT (built from the paths already embedded in the graph)
vg gbwt -E -x graph.xg -o graph.gbwt
```

- `-E` tells `vg gbwt` to build the index from the paths that are already embedded
  in the graph (our haplotypes from Step 1) — again, no VCF or read alignment
  involved.

---

## Step 8 — Visualize

**Option A — smallest friction (recommended for teaching):**
Go to the sequenceTubeMap project's online demo and use the **"Use Custom Data"**
tab to upload your `graph.xg` / `graph.gbwt` (or a small `.vg`/JSON export) directly
in the browser. No server setup required — good for toy graphs built in class.

**Option B — local server (for bigger graphs):**

```bash
cd sequenceTubeMap
mkdir -p exampleData/mygraph
cp /path/to/graph.xg /path/to/graph.gbwt exampleData/mygraph/
```
Edit `src/config.json` so `dataPath` points at that folder:
Just add this section inside the `"DATA_SOURCES"` in the `src/config.json` 
```
{
      "name": "myGraph",
      "tracks": [
        {
            "trackFile": "exampleData/mygraph/graph.xg",
            "trackType": "graph"
        },
        {
            "trackFile": "exampleData/mygraph/graph.gbwt",
            "trackType": "haplotype"
        }
      ],
      "dataType": "built-in",
      "region": "ToyGenome_01:1-30000"
    }
```

then:

```bash
npm start
```

Open `http://localhost:3000`, select your dataset from the dropdown, search the
region, and render.
https://github.com/saifeldeen-bio/Pangenome-Refgraph-workshop

---
## Step 9 — Map samples against Pangenome Graph
After constructing the pangenome graph, the next step is to map sequencing reads against it. In this tutorial, we will use vg giraffe to map the simulated paired-end reads from the diploid toy sample against the pangenome graph. The resulting 
alignments will be stored in GAM (Graph Alignment/Map) format.

### 9.1 Convert GFA to GBZ and generate mapping indexes
First, go to the out file to get the final GFA file produced by PGGB. We will use vg autoindex to convert the graph into GBZ format and generate the additional indexes required by Giraffe.

```bash
cd path/to/out
vg autoindex \
    --workflow giraffe \
    -g haplotypes.fa.gz.bf3285f.11fba48.42e55e5.smooth.final.gfa \
    -p haplotypes
```

This command generates the following files:

`haplotypes.giraffe.gbz`: Graph in GBZ format, containing the graph and haplotype information.
`haplotypes.dist`: Minimum distance index used during mapping.
`haplotypes.shortread.withzip.min`: Minimizer index used to identify candidate mapping locations.


---
## Step 10 — Visualizing Aligned GAM Files

In this section, we will visualize sequencing reads aligned to a pangenome graph using Sequence Tube Map.

Sequence Tube Map allows us to display a graph reference alongside one or more GAM files containing reads aligned to that graph. Each GAM file is displayed as a separate read track, allowing us to inspect individual samples or compare multiple samples against the same graph.

### 1. Organize Your Data

Before editing the configuration file, make sure your graph and GAM files are accessible to the Sequence Tube Map application.

For example, organize your files as follows:

```text
exampleData/
└── mygraph/
    ├── graph1/
    │   ├── graph.xg
    │   ├── sample1.gam
    │   ├── sample2.gam
    │   ├── sample3.gam
    │   └── ...
    ├── graph2/
    │   ├── graph.xg
    │   ├── sample1.gam
    │   ├── sample2.gam
    │   └── ...
    ├── graph3/
    │   ├── graph.xg
    │   ├── sample1.gam
    │   └── ...
    └── graph4/
        ├── graph.xg
        ├── sample1.gam
        └── ...
```

**Note:** The directory structure above is an example. Adjust the paths according to where your actual graph and GAM files are stored.

### 2. Configure the Graph and GAM Tracks

Open `src/config.json`.

First, make sure that `dataPath` points to the directory containing your data files.

Next, locate the `"DATA_SOURCES"` section and add a new data source.

For example, to visualize the first sample aligned to the chr1 graph:

```json
{
  "name": "graph1 - Sample 1",
  "tracks": [
    {
      "trackFile": "exampleData/mygraph/graph1/graph.xg",
      "trackType": "graph"
    },
    {
      "trackFile": "exampleData/mygraph/graph1/sample1.gam",
      "trackType": "read"
    }
  ],
  "dataType": "built-in",
  "region": "REFERENCE_NAME:1-5000"
}
```

Replace `REFERENCE_NAME` with the actual reference path available in your graph. You can inspect the available paths using:

```bash
vg paths -x graph.xg
```

**Understanding the configuration:**

- `graph.xg`: The pangenome graph reference.
- `sample1.gam`: Reads from the first sample aligned to the graph.
- `trackType: graph`: Specifies the graph reference track.
- `trackType: read`: Specifies an aligned reads track.
- `region`: Specifies the genomic region to visualize.

### 3. Visualizing Multiple Samples

Sequence Tube Map also allows us to display multiple GAM files against the same graph.

To compare multiple samples, simply add additional read tracks to the `"tracks"` array.

For example:

```json
{
  "name": "graph1 - Multiple Samples",
  "tracks": [
    {
      "trackFile": "exampleData/mygraph/graph1/graph.xg",
      "trackType": "graph"
    },
    {
      "trackFile": "exampleData/mygraph/graph1/sample1.gam",
      "trackType": "read"
    },
    {
      "trackFile": "exampleData/mygraph/graph1/sample2.gam",
      "trackType": "read"
    },
    {
      "trackFile": "exampleData/mygraph/graph1/sample3.gam",
      "trackType": "read"
    }
  ],
  "dataType": "built-in",
  "region": "REFERENCE_NAME:1-5000"
}
```

Each GAM file will appear as an independent read track, allowing you to inspect the alignments of different samples against the same graph.

You can add all 10 samples if needed. However, for the initial visualization, it is recommended to start with one sample and then add more samples to explore how their alignments differ.

### 4. Repeat the Process for Other Graphs

Repeat the configuration process for the remaining pangenome graphs:

- graph2
- graph3
- graph4

You can create a separate data source for each graph, or create additional data sources for different sample combinations.

For example:

| Data source | Graph | GAM files |
|---|---|---|
| graph1 - Sample 1 | graph1 graph | Sample 1 |
| graph1 - Multiple Samples | graph1 graph | Samples 1–10 |
| graph2 - Multiple Samples | graph2 graph | Samples 1–10 |
| graph3 - Multiple Samples | graph3 graph | Samples 1–10 |
| graph4 - Multiple Samples | graph4 graph | Samples 1–10 |

### 5. Launch the Visualization

After saving `config.json`, restart the Sequence Tube Map application if it is already running.

Select your newly configured data source from the Data menu.

Specify the genomic region you want to inspect and click **Go**.

You should now see the pangenome graph alongside the aligned reads from the selected GAM files.

**Important:** Make sure that each GAM file was aligned against the corresponding graph. For example, GAM files aligned against the graph1 graph should be visualized with the graph1 graph, not with graph2 or another graph.

---
