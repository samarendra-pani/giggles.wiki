Giggles currently supports using long-read sequences mapped to either pangenome graph references (like the HPRC graphs) of linear references (like the CHM13 assemblies). Both modes require different set of input files and might need preprocessing before being compatible with Giggles.

# Pangenome-based

## Pangenome rGFA


## Pangenome VCF

### Creating a pangenome VCF using assemblies

## Alignments

Alignment of the long reads to the pangenome graph is necessary. Different tools like [minigraph](https://github.com/lh3/minigraph) and [GraphAligner](https://github.com/maickrau/GraphAligner) can be used. 

## Haplotags

This is an optional addition. Providing haplotags for the reads makes the code significantly faster, allowing for large cohort studies. Generation of the haplotags can be done using WhathHap's [haplotag](https://whatshap.readthedocs.io/en/latest/guide.html#whatshap-haplotag) subcommand. This requires a phased vcf of the sample the user is trying to genotype and linear alignments of the sample reads to the reference that the phased vcf is based on.

```sh
whatshap haplotag --reference <reference> --sample <sample> --output-haplotag-list <output list> --output /dev/null <phased vcf> <aligned reads>
```

The main output of the command, which is a tagged alignment file, is not needed for Giggles and only the `<output list>` is needed.

The use of haplotags can use external sources of information to make the genotyping more informed. For example, using a phased panel of the sample containing SNPs and small indels can be used to help Giggles better genotype structural variants.


# Linear Reference-based