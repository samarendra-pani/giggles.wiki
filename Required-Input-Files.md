Giggles currently supports using long-read sequences mapped to either pangenome graph references (like the HPRC graphs) of linear references (like the CHM13 assemblies). Both modes require different set of input files and might need preprocessing before being compatible with Giggles.

# Pangenome-based

## Pangenome rGFA

Giggles requires the rGFA (format described [here](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md)) pangenome. This rGFA should be pre-processed using [gaftools](https://github.com/marschall-lab/gaftools) order_gfa command which adds BO and NO tags to the rGFA file.

## Pangenome VCF

Since the rGFA file does not contain the information on the path each haplotype traversed on the graph, this information needs to be re-created and then each haplotype's allele can be determined for each bubble. This is then converted to a phased VCF which acts as an phased panel representing the allele space required by Giggles.

### Creating a pangenome VCF using assemblies

The VCF can be created by aligning the assemblies (used to create the pangenome graph) back to the graph and determining the path taken by the assembly along all the bubbles. This allele is then stored as a phased VCF file which can be used by Giggles.

The requirements for Giggles is the following:
1. The ID column should correspond to the following format: `>{start node}>{end node}`.
2. The INFO field should contain:
    * AT - Allele Traversals. For the reference and alternate alleles, this field should contain the node traversal which makes up the allele.
    * AF - Allele Frequencies
    * NS - Number of samples with data.

Note: Currently, Giggles does not have a module to create such a VCF but later it will be made available.

## Alignments

Alignment of the long reads to the pangenome graph is necessary. Different tools like [minigraph](https://github.com/lh3/minigraph) and [GraphAligner](https://github.com/maickrau/GraphAligner) can be used.

The GAF file should further be sorted using [gaftools](https://github.com/marschall-lab/gaftools) sort command. This creates an index file which is also required for Giggles to effectively process the alignments.

Note: The GAF alignments are required to be in vertex coordinate system (or the unstable segment coordinate system as specified in this [article](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) by Heng Li). If the GAF is in stable coordinate, it can converted using [gaftools](https://github.com/marschall-lab/gaftools). 

## Haplotags

This is an optional addition. Providing haplotags for the reads makes the code significantly faster, allowing for large cohort studies. Generation of the haplotags can be done using WhathHap's [haplotag](https://whatshap.readthedocs.io/en/latest/guide.html#whatshap-haplotag) subcommand. This requires a phased vcf of the sample the user is trying to genotype and linear alignments of the sample reads to the reference that the phased vcf is based on.

```sh
whatshap haplotag --reference <reference> --sample <sample> --output-haplotag-list <output list> --output /dev/null <phased vcf> <aligned reads>
```

The main output of the command, which is a tagged alignment file, is not needed for Giggles and only the `<output list>` is needed.

The use of haplotags can use external sources of information to make the genotyping more informed. For example, using a phased panel of the sample containing SNPs and small indels can be used to help Giggles better genotype structural variants.


# Linear Reference-based

Documentation will be added later