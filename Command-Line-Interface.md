The following CLI modules are provided under Giggles:
1. [Genotyping](#genotyping)

# Genotyping

```sh
giggles genotype [-h]
                 [-o OUTPUT]
                 [--reference-fasta FASTA]
                 [--rgfa rGFA]
                 [--read-fasta FASTA]
                 [--haplotag-tsv HAPLOTAG]
                 [--max-coverage MAX_COV]
                 [--mapping-quality QUAL]
                 [--sample SAMPLE]
                 [--chromosome CHROMOSOME]
                 [--gt-qual-threshold GT_QUAL_THRESHOLD]
                 [--keep-untagged]
                 [--realign-mode MODE]
                 [--overhang OVERHANG]
                 [--gap-start GAPSTART]
                 [--gap-extend GAPEXTEND]
                 [--mismatch MISMATCH]
                 [--em-reg-constant REG_CONSTANT]
                 [--em-score-to-prob-base-constant BASE_CONSTANT]
                 [--match-probability MATCH_PROBABILITY]
                 [--mismatch-probability MISMATCH_PROBABILITY]
                 [--insertion-probability INSERTION_PROBABILITY]
                 [--deletion-probability DELETION_PROBABILITY]
                 [--recombrate RECOMBRATE]
                 [--eff-pop-size EFFPOPSIZE]
                 VCF
                 [READS ...]
```
## Files

Please refer to the Wiki Page on "Required Input Files" for further information.

### Positional Arguments

- `VCF`: The pangenome VCF containing phased variants. This will be used as the reference panels. The output VCF will contain the same set of variants defined here.

- `READS`: BAM/GAF files containing the alignment information. Multiple BAM files can be given but for GAFs, only one file is supported.

### Optional Arguments

- `--reference-fasta`: The reference FASTA file has to be provided with BAM inputs.

- `--rgfa`: The reference rGFA file has to be provided with GAF inputs. It should have BO and NO tag information (which can be done using [gaftools](https://github.com/marschall-lab/gaftools)).

- `--read-fasta`: This refers to the FASTA file which was aligned to the rGFA. This has to be provided with the GAF input (since GAF alignment lacks the alignment sequence).

- `--haplotag-tsv`: The haplotags for the long reads can be provided to make the genotyping more informed and faster.

## Parameters

### Input Pre-processing, Selection and Filtering

- `--max-coverage MAX_COV`: Selecting reads such that maximum coverage is MAX_COV at all positions

- `--mapping-quality QUAL`: Setting minimum quality of the reads to be considered.

- `--sample SAMPLE`: Sample name (has to be provided)

- `--chromosome CHROMOSOME`: Name of chromosome to genotyped. If not given, all chromosomes in the input VCF are genotyped. Can be used multiple times.

- `--gt-qual-threshold GT_QUAL_THRESHOLD`: Phred scaled error probability threshold used for genotyping (default: 0). Must be at least 0. If error probability of genotype is higher, genotype ./. is output.

- `--keep-untagged`: Consider the untagged reads (reads without a haplotag) in the genotyping. (default: False)

### Realignment

- `--realign-mode MODE`: Select method which will be used to calculate realignment scores. Available methods are: "wfa_full", "wfa_score", and "edit". (default: edit)

- `--overhang`:

- `--gap-start`:

- `--gap-extend`:

- `--mismatch`: 

### Emission Probability Parameters

- `--match-probability`: 

- `--mismatch-probability`: 

- `--insertion-probability`: 

- `--deletion-probability`: 

### HMM Parameters

- `--recombrate`: 

- `--eff-pop-size`: 
