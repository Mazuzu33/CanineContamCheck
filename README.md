# CanineContamCheck

CanineContamCheck is a tool used to check for signs of contamination or breed mismatches in canine genetic data. The tool consists of two pipelines. The first pipeline, BamCheck, takes in BAM/CRAM files and checks the samples' mean coverage, percentage of reads aligned, freemix score, and probability of breed mismatch. It also creates a principal component analysis (PCA) plot of these samples overlaid onto a large canine reference panel containing 4461 samples, allowing for visual inspection of breed mismatches. The second pipeline, GvcfCheck, takes in GVCF files and checks the samples' Ts/Tv ratio, indel amount, CHARR, and inconsistent_ab_het_rate.

## Dependencies

- Pixi

## Initial Setup

CanineContamCheck is designed to work only on Linux operating systems.

1. Install pixi following the installation guide (https://pixi.prefix.dev/latest/installation/)
2. Clone the github repo
3. Run setup.sh in your terminal. This will pull the reference genome, reference panel, and verifybamid resource files from the Minnesota Supercomputing Institute's secondary storage.

## BamCheck

**1. Prepare input CSV file**

BamCheck expects an input CSV file with column headers Sample, Breed, and Path. This information should be entered on a new row for each sample.
```
Sample,Breed,Path
SampleA,dobp,/path/to/bam/or/cram
```
The breed should be a standardized abbreviation as specified by this document (https://docs.google.com/spreadsheets/d/1hOFzJQtt-7muhVQqF6XZjY-MHX9g5OzZaSThv7SWPqM/edit?gid=0#gid=0). Note that the path to the BAM or CRAM file can either be absolute or relative to the BamCheck directory.

Alternatively, you can specify a directory containing BAM/CRAM files and automatically generate the input CSV file. Navigate to `CanineContamCheck/BamCheck`, activate the pixi environment by running `pixi shell`, and run `python3 prep_samples_csv.py path/to/bam/or/cram/directory`. The CSV file will be generated in the location specified by samples_csv in `CanineContamCheck/BamCheck/config/config.yaml`. Note that the BAM/CRAM files in the directory must have a format of samplename.{something else}.{bam|cram}. Additionally, the breeds of each sample will still need to be added to the CSV file.

**2. Setup configurations**

BamCheck can be configured differently based on the user's own preferences. To change default configurations, open `CanineContamCheck/BamCheck/config/config.yaml`. Paths to these settings can be provided as absolute or as relative to the BamCheck directory. 
- samples_csv: The path to the input CSV file. Defaults to `config/samples.csv `.
- stats_csv: The path to the output CSV file containing samples and their relevant statistics. Defaults to `results/stats.csv`.
- contam_csv: The path to the output CSV file containing contaminated samples and their warnings. Defaults to `results/contam.csv`.
- pc_csv: The path to the output CSV file containing samples and their PC coordinates. Defaults to `results/pc.csv`.
- pc_plot: The path to the output directory where HTML files containg PC plots will be saved. Defaults to `results/pc_plots`.
- resource_files: The path to the resource files generated from VerifyBamID. VerifyBamID expects 4 files that contain this path with suffixes of .bed, .mu, .UD, and .V. Refer to (https://github.com/griffan/VerifyBamID) if you wish to generate your own. Note that the resource files must be generated using the same reference genome as specified here. Defaults to `data/verifybamid/resource_files/dog_wgs.n3973.UU_Cfam_GSD_1.0_ROSY.20251223.snps.phased.filter.prune.vcf.gz`.
- reference_genome: The path to the FASTA file containing the reference genome that samples were aligned to. Defaults to `data/reference_genomes/UU_Cfam_GSD_1.0_ROSY/UU_Cfam_GSD_1.0_ROSY.fa.gz`.
- percent_aligned: The minimum threshold for the percentage of reads that should align to the reference genome. Defaults to 95.
- mean_coverage: The minimum threshold for the mean coverage or depth of the genome. Defaults to 20.
- freemix: The maximum threshold for the freemix score. The freemix score is calculated by VerifyBamID and estimates intraspecies contamination. While the threshold is normally set to 0.05 for humans, this was found to be too strict for canines. Defaults to 0.125. 
- p_value: The minimum threshold for the p-value associated with the robust Mahalanobis distance of each sample. It represents the probability that a sample belonging to the specified breed would be found at the PC coordinates of the current sample or farther. Defaults to 0.01.

**3. Running BamCheck**

To run BamCheck, navigate to `CanineContamCheck/BamCheck`. If you are running this locally, activate the pixi environment by running `pixi shell` and then run `snakemake`. If you are running this on a supercomputing cluster using SLURM, run `sbatch submit_bamcheck.sh`. Note this script is configured specifically for the Friedenberg Lab at on the Minnesota Supercomputing Institute, so you will need to edit it as needed.

**4. Interpreting results**

BamCheck's main output is the CSV file specified by contam_csv, which will list any samples that failed the thresholds listed in `CanineContamCheck/BamCheck/config/config.yaml`. It will also specify which thresholds each sample failed. If you wish to check what the relevant statistics were for each sample, you can look at the CSV file specified by stats_csv.
- LOW PERCENT ALIGNED: Sample failed the percent_aligned threshold.
- LOW MEAN COVERAGE: Sample failed the mean_coverage threshold.
- FREEMIX CONTAMINATION: Sample failed the freemix threshold.
- BREED MISMATCH: Sample failed the p_value threshold. Note, the p-value is only calculated for breeds with >= 200 samples in the reference panel. The rest of the breeds will require visual inspection to determine breed mismatches. Even so, visual inspection should be done on all samples anyway, since this is a work in progress feature.

BamCheck's secondary output are the PCA plots located in the directory specified by pc_csv. A PCA plot will be generated for each unique breed in the input CSV file, as long as the breed is also present in the reference panel. The output HTML file will be named pc_{breed-abbreviation}.html. By opening this file in a web browser, you can manually identify breed mismatches. Blue dots correspond to the breed in question, whereas gray dots correspond to all other breeds. A black outline around a blue dot specifies that it came from a sample in the input CSV file. If such a dot is far enough away from all other blue dots, than it can be tenatively concluded that the sample's breed is incorrect.

## GvcfCheck

**1. Prepare input CSV file**

GvcfCheck expects an input CSV file with column headers Sample and Path. This information should be entered on a new row for each sample.
```
Sample,Breed,Path
SampleA,/path/to/gvcf
```
Note that the path to the GVCF file can either be absolute or relative to the GvcfCheck directory.

Alternatively, you can specify a directory containing GVCF files and automatically generate the input CSV file. Navigate to `CanineContamCheck/GvcfCheck`, activate the pixi environment by running `pixi shell`, and run `python3 prep_samples_csv.py path/to/gvcf/directory`. The CSV file will be generated in the location specified by samples_csv in `CanineContamCheck/GvcfCheck/config/config.yaml`. Note that the GVCF files in the directory must have a format of samplename.{something else}.g.vcf.gz.

**2. Setup configurations**

GvcfCheck can be configured differently based on the user's own preferences. To change default configurations, open `CanineContamCheck/GvcfCheck/config/config.yaml`. Paths to these settings can be provided as absolute or as relative to the GvcfCheck directory. 
- samples_csv: The path to the input CSV file. Defaults to `config/samples.csv `.
- stats_csv: The path to the output CSV file containing samples and their relevant statistics. Defaults to `results/stats.csv`.
- contam_csv: The path to the output CSV file containing contaminated samples and their warnings. Defaults to `results/contam.csv`.
- reference_genome: The path to the FASTA file containing the reference genome that samples were aligned to. Defaults to `data/reference_genomes/UU_Cfam_GSD_1.0_ROSY/UU_Cfam_GSD_1.0_ROSY.fa.gz`.
- reference_panel: The path to a VCF file containing a large reference panel of canines that can be used to annotate AF. Defaults to `data/reference_panels/UU_Cfam_GSD_1.0_ROSY/dog_wgs.n3973.UU_Cfam_GSD_1.0_ROSY.20251223.snps.phased.AF.vcf.gz`.
- min_indels: The minimum threshold for indels. Defaults to 1240778. This was the the mean number of indels minus three standard deviations for the reference panel.
- max_indels: The maximum threshold for indels. Defaults to 2476461. This was the mean number of indels plus three standard deviations for the reference panel.
- min_tstv: The minimum threshold for ts/tv ratio. Defaults to 1.779. This was the mean ts/tv ratio minus three standard deviations for the reference panel and minus 0.15. 0.15 was subtracted because the gvcf to vcf conversion process was found to lower the ts/tv ratio by about 0.2 compared to joint genotyping.
- max_tstv: The maximum threshold for ts/tv ratio. Defaults to 1.954. This was the mean ts/tv ratio plus three standard deviations for the reference panel and minuts 0.15. 0.15 was subtracted because the gvcf to vcf conversion process was found to lower the ts/tv ratio by about 0.2 compared to joint genotyping.
- charr: The maximum threshold for CHARR (Contamination from Homozygous Alternate Reference Reads). CHARR is calculated by sceVCF and estimates intraspecies contamination. Defaults to 0.03.
- inconsistent_ab_het_rate: The maximum threshold for inconsistent allelic balance heterozygous rate. This statistic is calculted by sceVCF and estimates intraspecies contamination. Defaults to 0.15.

**3. Running GvcfCheck**

To run GvcfCheck, navigate to `CanineContamCheck/GvcfCheck`. If you are running this locally, activate the pixi environment by running `pixi shell` and then run `snakemake`. If you are running this on a supercomputing cluster using SLURM, run `sbatch submit_gvcfcheck.sh`. Note this script is configured specifically for the Friedenberg Lab at on the Minnesota Supercomputing Institute, so you will need to edit it as needed.

**4. Interpreting results**

GvcfCheck's main output is the CSV file specified by contam_csv, which will list any samples that failed the thresholds listed in `CanineContamCheck/GvcfCheck/config/config.yaml`. It will also specify which thresholds each sample failed. If you wish to check what the relevant statistics were for each sample, you can look at the CSV file specified by stats_csv.
- LOW INDELS: Sample failed the min_indels threshold.
- HIGH INDELS: Sample failed the max_indels threshold.
- LOW TS/TV: Sample failed the min_tstv threshold.
- HIGH TS/TV: Sample failed the max_tstv threshold.
- CHARR CONTAMINATION: Sample failed the charr threshold.
- INCONSISTENT_AB_HET_RATE CONTAMINATION: Sample failed the inconsistent_ab_het_rate threshold.