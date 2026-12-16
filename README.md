# WisecondorX reference panels for Computel 2

Healthy reference panels used by [Computel 2](https://github.com/abi-am/computel) for copy-number adjustment of telomere length with [WisecondorX](https://github.com/CenterForMedicalGeneticsGhent/WisecondorX) (`--wise-hg19`, `--wise-hg38`, `--wise-t2t`).

The panels are attached to the release [`wisecondor-panels-v1`](https://github.com/abi-am/computel_wisecondor_refs/releases/tag/wisecondor-panels-v1), not stored in this repository's git history. Each file can be downloaded on its own.

| Computel 2 flag | File | Genome | NCBI assembly | Size |
|---|---|---|---|---|
| `--wise-hg19` | `grch37p13.npz` | GRCh37.p13 (hg19) | GCF_000001405.25 | 78 MB |
| `--wise-hg38` | `grch38p14.npz` | GRCh38.p14 (hg38) | GCF_000001405.40 | 95 MB |
| `--wise-t2t` | `t2tchm13v2.npz` | T2T-CHM13v2.0 | GCF_009914755.1 | 100 MB |

## How they were built

Each panel was built from reads simulated with ART Illumina (HiSeq 2000 profile, 100 bp paired-end, 200 ± 10 bp fragments; 50 samples at 5x for each assembly), aligned back to their genome with Bowtie 2 and combined with `WisecondorX newref` (WisecondorX 1.2.10, commit `3b5e5ba`) at its default 100 kb bins and `--yfrac 1`. Sex chromosomes are not adjusted. The panels contain no human sample data.

## Use with Computel 2

Computel 2 downloads the panel it needs on the first `--wise-*` run and checks it against its SHA-256; `computel-panels fetch [hg19|hg38|t2t|all]` downloads them in advance. On a server without internet, download the files here, put them in one folder and set:

```
export COMPUTEL_PANEL_DIR=/path/to/panels
```

Direct download of one panel:

```
curl -LO https://github.com/abi-am/computel_wisecondor_refs/releases/download/wisecondor-panels-v1/grch37p13.npz
```

## Checksums (SHA-256)

```
6c1b37237a4b6a8fbd662238aef29d59b7e1000bda0d15a64889c33988ea1b34  grch37p13.npz
4132a60ed6252e18ae188b7dbebb2ed29a79f0c9ccfe5b46c6aadb05907d4560  grch38p14.npz
895a35bf23548a731fef0eb373503c56bd1c091e4be1894ec59e54283c3c89d0  t2tchm13v2.npz
```

Check with `sha256sum -c SHA256SUMS.txt`.

## Contact

Armenian Bioinformatics Institute, https://github.com/abi-am/computel
