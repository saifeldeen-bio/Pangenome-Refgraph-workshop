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
