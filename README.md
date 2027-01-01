# Awesome Genome-Wide Association Studies [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on genome-wide association studies[^definition_gwas].

![](./assets/gwas.jpg) [^image_attribution]

[^definition_gwas]: (from Wikipedia, see citation at the bottom) In [genomics](https://en.wikipedia.org/wiki/Genomics 'Genomics'), a **genome-wide association study** (**GWA study**, or **GWAS**) is an observational study of a genome-wide set of [genetic variants](https://en.wikipedia.org/wiki/Genetic_variation 'Genetic variation') in different individuals to see if any variant is associated with a [trait](https://en.wikipedia.org/wiki/Phenotypic_trait 'Phenotypic trait'). GWA studies typically focus on associations between [single-nucleotide polymorphisms](https://en.wikipedia.org/wiki/Single-nucleotide_polymorphism 'Single-nucleotide polymorphism') (SNPs) and traits like major human diseases, but can equally be applied to any other genetic variants and any other organisms. When applied to human data, GWA studies compare the [DNA](https://en.wikipedia.org/wiki/DNA 'DNA') of participants having varying [phenotypes](https://en.wikipedia.org/wiki/Phenotype 'Phenotype') for a particular trait or disease, typically genotyped with a [SNP array](https://en.wikipedia.org/wiki/SNP_array 'SNP array') and augmented by [imputation](https://en.wikipedia.org/wiki/Imputation_(genetics) 'Imputation (genetics)') against a reference panel. If one type of [allele](https://en.wikipedia.org/wiki/Allele 'Allele') is more frequent in people with the disease, the variant is said to be associated with the disease, often tagging a nearby causal variant through [linkage disequilibrium](https://en.wikipedia.org/wiki/Linkage_disequilibrium 'Linkage disequilibrium'). The first successful GWAS, published in 2005, investigated age-related macular degeneration, and the GWAS Catalog now indexes tens of thousands of trait-variant associations. CITATION: Wikipedia contributors. "Genome-wide association study." Wikipedia. Last modified June 2026. Accessed June 16, 2026. <https://en.wikipedia.org/wiki/Genome-wide_association_study>.

[^curation_details]: This list follows specific scoping guidelines. **Datasets** covers summary-statistics catalogs, biobanks, and reference panels. **Software** covers general-purpose association-testing toolkits and quality-control utilities. **Methods** covers meta-analysis, heritability and genetic correlation, fine-mapping, colocalization, Mendelian randomization, functional mapping, and imputation. **Polygenic Scores** covers PGS construction methods, calculators, and the reference catalog. **Organizations** lists the centers and consortia that generate and host GWAS. **Journals** covers venues most likely to publish GWAS methods and discovery. **Education** covers tutorials, reviews, books, and courses. Clinical embryo-screening applications of polygenic scores are intentionally light because they are covered by awesome-preimplantation-genetic-diagnosis and awesome-reprogenetics. Entries marked :octocat: have their source on GitHub.

[^image_attribution]: Image: [Illumina Hiseq 2000 sequencers, BGI Hong Kong sequencing room](https://commons.wikimedia.org/wiki/File:Illumina_Hiseq_2000_sequencers,_BGI_Hong_Kong_sequencing_room.JPG) by Scotted400, via Wikimedia Commons, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Cropped to a banner from the original. Image Description: rows of DNA sequencers in a genomics lab.

## Contents

- [Polygenic Scores](#polygenic-scores)
- [Datasets](#datasets)
- [Software](#software)
- [Methods](#methods)
- [Organizations](#organizations)
- [Journals](#journals)
- [Education](#education)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## Polygenic Scores

- [PGS Catalog](https://www.pgscatalog.org/)[^gwas-pgs-catalog] - Open database of published polygenic scores with harmonized metadata and evaluation data.
- :octocat: [pgsc_calc](https://github.com/PGScatalog/pgsc_calc) - Reproducible Nextflow pipeline for applying PGS Catalog scoring files to target genotypes.
- [PRSice-2](https://choishingwan.github.io/PRSice/) - Clumping-and-thresholding polygenic-score software with built-in high-resolution scoring.
- [LDpred2 (bigsnpr)](https://privefl.github.io/bigsnpr/) - Bayesian polygenic-score method modeling LD via the bigsnpr R package.
- :octocat: [PRS-CS](https://github.com/getian107/PRScs) / [PRS-CSx](https://github.com/getian107/PRScsx) - Continuous-shrinkage Bayesian PGS methods, with PRS-CSx for cross-ancestry prediction.
- [GCTB (SBayesR)](https://cnsgenomics.com/software/gctb/) - Bayesian summary-statistics methods for polygenic prediction and architecture estimation.
- :octocat: [lassosum](https://github.com/tshmak/lassosum) - Penalized-regression polygenic scores from summary statistics and an LD reference.

## Datasets

### Summary-Statistics Catalogs

- [GWAS Catalog (NHGRI-EBI)](https://www.ebi.ac.uk/gwas/)[^gwas-gwas-catalog-nhgri-ebi] - Curated, manually annotated catalog of published genome-wide association studies and their associations; the field's central reference resource.
- [OpenGWAS (IEU GWAS Database)](https://gwas.mrcieu.ac.uk/) - Harmonized repository of tens of thousands of complete GWAS summary-statistics datasets with a programmatic API, powering MR-Base.
- [GWAS ATLAS](https://atlas.ctglab.nl/) - Database of publicly available GWAS summary statistics with built-in genetic-correlation and annotation browsing.
- [Open Targets Platform](https://platform.opentargets.org/) - Integrates GWAS credible sets, colocalization, and locus-to-gene scores across thousands of studies for causal-gene and target prioritization.
- [LDtrait (LDlink)](https://ldlink.nih.gov/?tab=ldtrait) - Looks up GWAS Catalog trait associations for query variants and their LD proxies for cross-referencing variants and traits.

### Biobanks & Cohorts

- [UK Biobank](https://www.ukbiobank.ac.uk/)[^gwas-uk-biobank] - Prospective cohort of about 500,000 participants with deep genotyping, imaging, and linked health records; the dominant single resource for modern GWAS.
- [Pan-UK Biobank](https://pan.ukbb.broadinstitute.org/) - Multi-ancestry GWAS of thousands of UK Biobank phenotypes, with downloadable summary statistics.
- [FinnGen](https://www.finngen.fi/en) - Finnish biobank study combining genotypes with national health registries for founder-population GWAS.
- [BioBank Japan](https://biobankjp.org/en/) - Large Japanese disease-based cohort enabling East-Asian GWAS.
- [All of Us Research Program](https://allofus.nih.gov/) - NIH program building a diverse U.S. cohort of one million+ participants with genomic and EHR data.
- [Million Veteran Program](https://www.mvp.va.gov/) - U.S. Department of Veterans Affairs mega-biobank linking genomics to longitudinal clinical data.
- [Estonian Biobank](https://genomics.ut.ee/en/content/estonian-biobank) - Population-based biobank covering a large fraction of the Estonian adult population.

### Controlled-Access & Reference Data

- [dbGaP](https://www.ncbi.nlm.nih.gov/gap/) - NCBI database of genotypes and phenotypes archiving individual-level GWAS data under controlled access.
- [European Genome-phenome Archive (EGA)](https://ega-archive.org/) - Permanent archive for individual-level genetic and phenotypic data under controlled access.
- [1000 Genomes Project](https://www.internationalgenome.org/)[^gwas-1000-genomes-project] - Open catalog of human genetic variation widely used as an imputation and LD reference panel.
- [TOPMed](https://topmed.nhlbi.nih.gov/) - NHLBI whole-genome sequencing program providing a deep, diverse imputation reference panel.
- [GTEx Portal](https://www.gtexportal.org/) - Tissue-specific eQTL and expression resource for functionally interpreting GWAS loci.

## Software

### General-Purpose Association Toolkits

- [PLINK 2.0](https://www.cog-genomics.org/plink/2.0/)[^gwas-note] - The standard whole-genome association and data-management toolset for filtering, QC, and basic association testing; [PLINK 1.9](https://www.cog-genomics.org/plink/) remains widely used.
- [REGENIE](https://rgcgithub.github.io/regenie/)[^gwas-regenie] - Fast whole-genome regression for both quantitative and binary traits at biobank scale.
- [BOLT-LMM](https://alkesgroup.broadinstitute.org/BOLT-LMM/BOLT-LMM_manual.html) - Mixed-model association testing scalable to hundreds of thousands of samples.
- :octocat: [SAIGE](https://github.com/saigegit/SAIGE) - Mixed-model method with saddlepoint approximation for unbalanced case-control and binary traits.
- [GCTA](https://yanglab.westlake.edu.cn/software/gcta/) - Genome-wide complex trait analysis, including the fastGWA mixed-linear-model association tool.
- :octocat: [GEMMA](https://github.com/genetics-statistics/GEMMA) - Genome-wide efficient mixed-model association for univariate and multivariate analyses.
- [SNPTEST](https://www.well.ox.ac.uk/~gav/snptest/) - Association testing accounting for imputation uncertainty and covariates.
- [Hail](https://hail.is/) - Scalable Python/Spark framework for genomic data exploration and GWAS on the cloud.

### Quality Control & Population Structure

- [QCTOOL](https://www.well.ox.ac.uk/~gav/qctool/) - Quality control and manipulation of genotype and imputed data.
- [KING](https://www.kingrelatedness.com/) - Fast relatedness inference and kinship estimation for sample QC.
- :octocat: [EIGENSOFT](https://github.com/DReichLab/EIG)[^gwas-eigensoft] - Principal-components analysis (EIGENSTRAT) for detecting and correcting population stratification.
- [bcftools](https://samtools.github.io/bcftools/) / [VCFtools](https://vcftools.github.io/) - Utilities for filtering, querying, and manipulating VCF/BCF genotype files.

### Visualization

- [LocusZoom](https://my.locuszoom.org/) - Regional association plots overlaying GWAS signals with LD and gene annotations.
- :octocat: [qqman](https://github.com/stephenturner/qqman) - R package for Manhattan and Q–Q plots from GWAS results.
- [FUMA](https://fuma.ctglab.nl/) - Web platform for functional mapping, annotation, and visualization of GWAS results.

## Methods

### Meta-Analysis

- [METAL](https://genome.sph.umich.edu/wiki/METAL)[^gwas-metal] - Fast meta-analysis of genome-wide association summary statistics.
- [GWAMA](https://genomics.ut.ee/en/tools/gwama) - Genome-wide association meta-analysis with heterogeneity testing.
- [MR-MEGA](https://genomics.ut.ee/en/tools/mr-mega) - Trans-ethnic meta-regression of multiple GWAS accounting for ancestry.

### Heritability & Genetic Correlation

- :octocat: [LDSC (LD Score Regression)](https://github.com/bulik/ldsc)[^gwas-ldsc-ld-score-regression] - Estimates SNP heritability and genetic correlation from summary statistics while controlling for confounding.
- [GCTA-GREML](https://yanglab.westlake.edu.cn/software/gcta/#GREMLanalysis) - Estimates the variance explained by genome-wide SNPs from individual-level data.
- [LDAK](https://dougspeed.com/ldak/) - Heritability and prediction modeling under flexible SNP-weighting assumptions.

### Fine-Mapping & Colocalization

- :octocat: [SuSiE (susieR)](https://github.com/stephenslab/susieR)[^gwas-susie-susier] - Sum of single effects model producing credible sets for likely causal variants.
- [FINEMAP](http://www.christianbenner.com/) - Shotgun-stochastic-search fine-mapping using summary statistics and LD.
- :octocat: [CAVIAR](https://github.com/fhormoz/caviar) / [PAINTOR](https://github.com/gkichaev/PAINTOR_V3.0) - Probabilistic fine-mapping integrating LD and functional annotations.
- [coloc](https://chr1swallace.github.io/coloc/) - Bayesian colocalization testing of whether two traits share a causal variant at a locus.

### Mendelian Randomization

- [TwoSampleMR](https://mrcieu.github.io/TwoSampleMR/)[^gwas-twosamplemr] - R package for two-sample Mendelian randomization built on the OpenGWAS database.
- [EpiGraphDB](https://www.epigraphdb.org/) - MRC IEU graph database and web platform including pre-computed Mendelian randomization estimates across thousands of GWAS traits.
- [MendelianRandomization](https://cran.r-project.org/package=MendelianRandomization) - R package implementing IVW, MR-Egger, weighted-median, and related estimators.

### Functional Mapping & Gene-Based Tests

- [MAGMA](https://cncr.nl/research/magma/) - Gene-level and gene-set association analysis from GWAS summary data.
- :octocat: [DEPICT](https://github.com/perslab/depict) - Gene prioritization, gene-set, and tissue-enrichment analysis of GWAS loci.
- :octocat: [MetaXcan / S-PrediXcan](https://github.com/hakyimlab/MetaXcan) - Transcriptome-wide association integrating eQTL models with GWAS summary statistics.

### Imputation

- [Michigan Imputation Server](https://imputationserver.sph.umich.edu/)[^gwas-michigan-imputation-server] - Free cloud genotype-imputation service built on Minimac.
- [TOPMed Imputation Server](https://imputation.biodatacatalyst.nhlbi.nih.gov/) - Imputation against the deep, diverse TOPMed reference panel.
- :octocat: [Minimac4](https://github.com/statgen/Minimac4) - Efficient low-memory genotype imputation engine.
- [IMPUTE2](https://mathgen.stats.ox.ac.uk/impute/impute_v2.html) - Genotype imputation and haplotype phasing tool.

## Organizations

### Centers & Institutes

- [Broad Institute](https://www.broadinstitute.org/) - MIT/Harvard genomics powerhouse hosting major GWAS methods groups and analysis platforms.
- [Wellcome Sanger Institute](https://www.sanger.ac.uk/) - UK genomics institute with deep roots in human variation and association studies.
- [EMBL-EBI](https://www.ebi.ac.uk/) - European Bioinformatics Institute; co-host of the GWAS Catalog and core data infrastructure.
- [National Human Genome Research Institute (NHGRI)](https://www.genome.gov/) - NIH institute funding and stewarding human genomics, including the GWAS Catalog.
- [deCODE genetics](https://www.decode.com/) - Icelandic company pioneering population-scale genotype–phenotype discovery.

### Consortia

- [Psychiatric Genomics Consortium (PGC)](https://pgc.unc.edu/) - Largest collaborative effort in psychiatric genetics, running mega-GWAS across disorders.
- [GIANT Consortium](https://portals.broadinstitute.org/collaboration/giant/) - Genetic Investigation of Anthropometric Traits; height and BMI GWAS.
- [DIAGRAM / DIAMANTE](http://diagram-consortium.org/) - Type 2 diabetes genetics meta-analysis consortium.
- [CARDIoGRAMplusC4D](http://www.cardiogramplusc4d.org/) - Coronary artery disease and myocardial infarction GWAS consortium.
- [Global Lipids Genetics Consortium](http://www.lipidgenetics.org/) - Blood-lipid trait GWAS meta-analyses.
- [Wellcome Trust Case Control Consortium (WTCCC)](https://www.wtccc.org.uk/)[^gwas-wellcome-trust-case-control-consortium-wtccc] - Landmark early consortium that established the case-control GWAS paradigm.

## Journals

- [Nature Genetics](https://www.nature.com/ng/) - Flagship venue for high-impact GWAS discovery and methods.
- [The American Journal of Human Genetics](https://www.cell.com/ajhg/home) - Leading human-genetics journal and frequent home of statistical-genetics methods.
- [Nature Reviews Genetics](https://www.nature.com/nrg/) - Authoritative reviews and primers on GWAS methodology.
- [PLOS Genetics](https://journals.plos.org/plosgenetics/) - Open-access genetics journal publishing GWAS and methods work.
- [Genome Biology](https://genomebiology.biomedcentral.com/) - Open-access venue for genomics methods and analyses.
- [Human Molecular Genetics](https://academic.oup.com/hmg) - Disease-focused human-genetics research including association studies.
- [European Journal of Human Genetics](https://www.nature.com/ejhg/) - Official journal of the European Society of Human Genetics.
- [Genetic Epidemiology](https://onlinelibrary.wiley.com/journal/10982272) - Methods and applications at the genetics–epidemiology interface.
- [Bioinformatics](https://academic.oup.com/bioinformatics) - Frequent venue for GWAS software and computational methods.

## Education

### Tutorials & Reviews

- [Uffelmann et al. — "Genome-wide association studies" (Nature Reviews Methods Primers, 2021)](https://www.nature.com/articles/s43586-021-00056-9)[^gwas-uffelmann-et-al-genome-wide-association-studies-nature-reviews-methods-primers-2021] - Comprehensive, up-to-date primer on study design, analysis, and interpretation.
- [Marees et al. — "A tutorial on conducting GWAS" (Int. J. Methods Psychiatr. Res., 2018)](https://onlinelibrary.wiley.com/doi/10.1002/mpr.1608) - Hands-on tutorial with an accompanying [GitHub repository](https://github.com/MareesAT/GWA_tutorial) of worked examples.
- [Visscher et al. — "10 Years of GWAS Discovery" (AJHG, 2017)](https://www.cell.com/ajhg/fulltext/S0002-9297(17)30240-9) - Synthesis of GWAS achievements, lessons, and future directions.
- [Tam et al. — "Benefits and limitations of GWAS" (Nature Reviews Genetics, 2019)](https://www.nature.com/articles/s41576-019-0127-1) - Balanced review of what GWAS can and cannot deliver.
- [Choi et al. — "Tutorial: a guide to performing polygenic risk score analyses" (Nature Protocols, 2020)](https://www.nature.com/articles/s41596-020-0353-1) - Step-by-step PGS analysis guide.

### Books

- [*Handbook of Statistical Genomics* — Balding, Moltke & Marioni (eds., 2019)](https://onlinelibrary.wiley.com/doi/book/10.1002/9781119487845) - Authoritative reference spanning association mapping, heritability, and population genetics.
- [*An Introduction to Statistical Genetic Analysis of Human Traits*](https://www.wiley.com/) - Accessible introduction to the statistics underlying GWAS and quantitative genetics.

### Courses & Workshops

- [International Statistical Genetics Workshop (Boulder)](https://workshop.colorado.edu/) - Annual intensive training in statistical and behavioral genetics.
- [Summer Institute in Statistical Genetics (SISG)](https://si.biostat.washington.edu/) - Modular short courses on GWAS, mixed models, and polygenic prediction.
- [PLINK Tutorials](https://zzz.bwh.harvard.edu/plink/tutorial.shtml) - Classic walkthrough of association analysis and QC with PLINK.

## People

- [Peter Visscher](https://github.com/CNSGenomics) - University of Queensland. Statistical geneticist behind GCTA and SNP-heritability estimation.
- [Benjamin Neale](https://github.com/Nealelab) - Broad Institute / MGH. Statistical genetics, LDSC, and large-scale UK Biobank GWAS.
- [Mark Daly](https://github.com/atgu) - Broad Institute / FIMM. Statistical genetics and co-leadership of major disease consortia.
- [Jonathan Marchini](https://github.com/jmarchini) - Regeneron / Oxford. Co-developer of IMPUTE, SNPTEST, and REGENIE.
- [Cecilia Lindgren](https://github.com/lindgrengroup) - University of Oxford. Genetics of obesity and metabolic traits.
- [Hilary Finucane](https://github.com/FinucaneLab) - Broad Institute. Methods for partitioning heritability by functional annotation.
- [Bogdan Pasaniuc](https://github.com/bogdanlab) - UCLA. Fine-mapping and trans-ethnic statistical-genetics methods.

## Related Awesome Lists

- [Awesome Polygenic Scores](https://github.com/O957/awesome-polygenic-scores) - PRS methods, the PGS Catalog, and embryo-screening applications built directly on GWAS.
- [Awesome Complex Trait Genetics](https://github.com/MichelNivard/awesome-complex-trait-genetics) - Tools and resources for complex trait genetics underpinning GWAS and polygenic prediction.
- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - Bioinformatics libraries, software, and data resources.
- [Awesome Genetics](https://github.com/plashchynski/awesome-genetics) - Personal genomics software, libraries, and educational resources.
- [Awesome Reprogenetics](https://github.com/O957/awesome-reprogenetics) - Polygenic embryo screening and reproductive applications of genetics.
- [Awesome Preimplantation Genetic Diagnosis](https://github.com/O957/awesome-preimplantation-genetic-diagnosis) - Clinical genetic testing of embryos.
- [Awesome Genetic Engineering](https://github.com/O957/awesome-genetic-engineering) - CRISPR tools, synthetic biology, and gene-editing platforms.
- [Awesome Lifespan Extension](https://github.com/O957/awesome-lifespan-extension) - Adjacent longevity and human-enhancement resources.
- [Awesome Biobanks](https://github.com/O957/awesome-biobanks) - Population and disease biobanks, cohorts, and reference datasets.
- [Awesome In Vitro Gametogenesis](https://github.com/O957/awesome-in-vitro-gametogenesis) - Deriving eggs and sperm from stem cells (IVG).
- [Awesome Multi-Omics](https://github.com/mikelove/awesome-multi-omics) - Software for integrative multi-omics analysis, relevant to linking GWAS loci with molecular traits.
- [Awesome Causal Inference](https://github.com/matteocourthoud/awesome-causal-inference) - Causal inference libraries and resources, including instrumental-variable methods underlying Mendelian randomization.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^gwas-gwas-catalog-nhgri-ebi]: The field's central reference resource; see the [GWAS Catalog documentation](https://www.ebi.ac.uk/gwas/docs) for the data model and programmatic access. Background on its scope and curation: [Sollis et al. 2023](https://doi.org/10.1093/nar/gkac1010).

[^gwas-uk-biobank]: The dominant single resource for modern GWAS; cohort design and genotyping are described in [Bycroft et al. 2018](https://doi.org/10.1038/s41586-018-0579-z). Access requires an approved application via the [Access Management System](https://www.ukbiobank.ac.uk/enable-your-research/apply-for-access).

[^gwas-1000-genomes-project]: A widely used open LD and imputation reference; the phase-3 resource is described in [The 1000 Genomes Project Consortium 2015](https://doi.org/10.1038/nature15393). Note its panel is underpowered for rare-variant imputation relative to TOPMed.

[^gwas-note]: The de facto standard toolset; the PLINK 1.9 / 2.0 design and performance are described in [Chang et al. 2015](https://doi.org/10.1186/s13742-015-0047-8). PLINK 2.0 handles dosages and biobank-scale data better, but some features remain only in 1.9.

[^gwas-regenie]: Whole-genome regression scalable to biobank data; method in [Mbatchou et al. 2021](https://doi.org/10.1038/s41588-021-00870-7) and usage in the [REGENIE documentation](https://rgcgithub.github.io/regenie/options/).

[^gwas-eigensoft]: EIGENSTRAT corrects for population stratification via principal components; method in [Price et al. 2006](https://doi.org/10.1038/ng1847). Uncorrected stratification is a classic source of spurious GWAS associations.

[^gwas-metal]: The standard summary-statistics meta-analysis tool; method in [Willer et al. 2010](https://doi.org/10.1093/bioinformatics/btq340). Harmonize alleles and effect directions across studies before meta-analysis to avoid strand errors.

[^gwas-ldsc-ld-score-regression]: Distinguishes polygenicity from confounding using only summary statistics; methods in [Bulik-Sullivan et al. 2015 (heritability)](https://doi.org/10.1038/ng.3211) and [Bulik-Sullivan et al. 2015 (genetic correlation)](https://doi.org/10.1038/ng.3406). Requires ancestry-matched LD scores.

[^gwas-susie-susier]: Produces credible sets via the sum-of-single-effects model; method in [Wang et al. 2020](https://doi.org/10.1111/rssb.12388). Fine-mapping accuracy hinges on an in-sample or well-matched LD matrix.

[^gwas-twosamplemr]: Two-sample MR using GWAS summary statistics; see [the TwoSampleMR documentation](https://mrcieu.github.io/TwoSampleMR/articles/introduction.html) and background in [Davies et al. 2018](https://doi.org/10.1136/bmj.k601). Conclusions are sensitive to pleiotropy and instrument-validity assumptions.

[^gwas-michigan-imputation-server]: Free cloud imputation built on Minimac; the server and methods are described in [Das et al. 2016](https://doi.org/10.1038/ng.3656). For deeper rare-variant coverage, consider the TOPMed Imputation Server instead.

[^gwas-pgs-catalog]: The central open catalog of published scores; see [Lambert et al. 2021](https://doi.org/10.1038/s41588-021-00783-5). For a deeper treatment of PGS construction and application, see the companion awesome-polygenic-scores list.

[^gwas-wellcome-trust-case-control-consortium-wtccc]: Established the case-control GWAS paradigm across seven common diseases; see [The Wellcome Trust Case Control Consortium 2007](https://doi.org/10.1038/nature05911).

[^gwas-uffelmann-et-al-genome-wide-association-studies-nature-reviews-methods-primers-2021]: An excellent first read covering the full GWAS workflow; the primer is [Uffelmann et al. 2021](https://doi.org/10.1038/s43586-021-00056-9).
