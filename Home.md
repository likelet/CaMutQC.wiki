# CaMutQC Onboarding Guide


## Overview


**CaMutQC** (Cancer Mutation Quality Control) is an R package designed for comprehensive quality control and filtration of cancer somatic mutations. The project serves cancer researchers, bioinformaticians, and computational biologists who need to process and analyze somatic mutation data from DNA sequencing studies.


### Purpose and Users


The package enables users to:
- **Process raw variant calls**: Convert VCF (Variant Call Format) files into standardized MAF (Mutation Annotation Format) data
- **Apply quality control filters**: Remove technical artifacts, sequencing errors, and likely germline variants
- **Calculate tumor metrics**: Compute Tumor Mutational Burden (TMB) using various established methodologies
- **Generate comprehensive reports**: Produce detailed HTML reports documenting the filtration process
- **Integrate with other tools**: Seamlessly connect with popular R packages like MesKit and maftools for downstream analysis


The primary users are researchers working with somatic mutation data who need robust, reproducible quality control workflows for cancer genomics studies.


### Key Capabilities


1. **Multi-caller support**: Processes VCF files from various variant callers (MuTect2, VarScan2, MuSE, Strelka)
2. **Flexible filtering strategies**: Offers both comprehensive filtering and cancer-type-specific parameter sets
3. **Interactive interface**: Provides a Shiny web application for users who prefer GUI-based workflows
4. **Standardized output**: Ensures consistent, high-quality mutation datasets for downstream analysis


## Project Organization


### Core Systems and Architecture


The CaMutQC package is organized into several interconnected systems:


#### 1. **Data Conversion System** (`R/vcfToMAF.R`)
- **Primary function**: `vcfToMAF()` - Converts VCF files to MAF format
- **Supports**: Single files, batch processing, multiple variant callers
- **Output**: Standardized MAF data frames with comprehensive annotations


#### 2. **Filtering Pipeline** (`R/mutFilter*.R`)
- **Comprehensive filtering**: `mutFilterCom()` - Applies full filtering strategy
- **Cancer-specific filtering**: `mutFilterCan()` - Uses predefined parameters for specific cancer types
- **Technical filtering**: `mutFilterTech()` - Removes technical artifacts
- **Candidate selection**: `mutSelection()` - Identifies biologically relevant variants


#### 3. **Individual Filter Components**
- **Quality filtering**: `mutFilterQual()` - Depth, allele frequency, and quality metrics
- **Database filtering**: `mutFilterDB()` - Removes likely germline variants using population databases
- **Strand bias filtering**: `mutFilterSB()` - Detects sequencing artifacts
- **Region filtering**: `mutFilterReg()` - Restricts analysis to specific genomic regions
- **PON filtering**: `mutFilterPON()` - Uses Panel of Normals to remove artifacts


#### 4. **Analysis and Calculation** (`R/TMB.R`, `R/processMut.R`)
- **TMB calculation**: `calTMB()` - Computes Tumor Mutational Burden
- **Multi-caller integration**: `processMut()` - Combines results from multiple variant callers


#### 5. **Reporting System** (`inst/rmd/`)
- **Filter reports**: Generates comprehensive HTML reports
- **Statistics and visualizations**: Documents filtration decisions and outcomes


#### 6. **User Interface** (`inst/shiny/`)
- **Interactive web application**: Provides GUI for parameter selection and data processing
- **Real-time feedback**: Progress bars and result visualization


### Directory Structure


```
CaMutQC/
├── R/                          # Core R functions
│   ├── vcfToMAF.R             # VCF to MAF conversion
│   ├── mutFilterCom.R         # Comprehensive filtering
│   ├── mutFilterCan.R         # Cancer-specific filtering
│   ├── mutFilter*.R           # Individual filter functions
│   ├── TMB.R                  # TMB calculation
│   └── [utility functions]
├── man/                        # Function documentation
├── inst/
│   ├── shiny/                 # Web application
│   │   ├── ui.R              # User interface
│   │   └── server.R          # Server logic
│   ├── rmd/                   # Report templates
│   ├── extdata/              # Example data and reference files
│   └── CITATION              # Citation information
├── vignettes/                  # Package tutorials
├── docs/                      # Generated documentation
├── DESCRIPTION                # Package metadata
└── NAMESPACE                  # Exported functions
```


### Key Functions and Classes


**Primary Entrypoints:**
- `vcfToMAF()` - Data conversion
- `mutFilterCom()` - Comprehensive filtering
- `mutFilterCan()` - Cancer-type specific filtering
- `calTMB()` - TMB calculation


**Specialized Functions:**
- Individual filter functions (`mutFilterQual`, `mutFilterDB`, etc.)
- Utility functions (`processMut`, `readBed`, etc.)
- Integration functions (`toMesKit`, `tomaftools`)


**Data Structures:**
- MAF data frames (primary data structure throughout the package)
- Filter parameter lists
- TMB calculation results


## Glossary of Codebase-Specific Terms


### Core Package Terms


**CaMutQC** - Package name: Cancer Mutation Quality Control and filtration system for somatic variants (`DESCRIPTION`)


**CaTag** - Custom column in MAF data frames storing filtration flags (Q, S, A, N, P, F, D, T, R) (`R/mutFilter*.R`)


### Primary Functions


**vcfToMAF** - `vcfToMAF(vcfFile, ...)` - Converts VCF files to MAF format with VEP annotations (`R/vcfToMAF.R`)


**mutFilterCom** - `mutFilterCom(maf, ...)` - Comprehensive mutation filtering with all technical and biological filters (`R/mutFilterCom.R`)


**mutFilterCan** - `mutFilterCan(maf, cancerType, ...)` - Cancer-type specific filtering using predefined parameters (`R/mutFilterCan.R`)


**mutFilterTech** - `mutFilterTech(maf, ...)` - Technical artifact filtration pipeline combining quality checks (`R/mutFilterTech.R`)


**mutSelection** - `mutSelection(maf, ...)` - Candidate variant selection using database and classification filters (`R/mutSelection.R`)


**calTMB** - `calTMB(maf, assay, ...)` - Tumor Mutational Burden calculation with multiple assay support (`R/TMB.R`)


### Individual Filter Functions


**mutFilterQual** - `mutFilterQual(maf, panel, ...)` - Quality-based filtering using depth, VAF, and ratio thresholds (`R/mutFilterQual.R`)


**mutFilterDB** - `mutFilterDB(maf, dbVAF, ...)` - Database filtering against germline variant collections (`R/mutFilterDB.R`)


**mutFilterSB** - `mutFilterSB(maf, method, SBscore)` - Strand bias detection using SOR or Fisher methods (`R/mutFilterSB.R`)


**mutFilterAdj** - `mutFilterAdj(maf, maxIndelLen, minInterval)` - Adjacent indel filtering for SNV quality (`R/mutFilterAdj.R`)


**mutFilterNormalDP** - `mutFilterNormalDP(maf, dbsnpCutoff, nonCutoff)` - Normal depth filtering with dbSNP-aware cutoffs (`R/mutFilterNormalDP.R`)


**mutFilterPON** - `mutFilterPON(maf, PONfile, PONformat)` - Panel of Normals filtering for artifact removal (`R/mutFilterPON.R`)


**mutFilterReg** - `mutFilterReg(maf, bedFile, ...)` - Genomic region filtering using BED file coordinates (`R/mutFilterReg.R`)


**mutFilterType** - `mutFilterType(maf, keepType)` - Variant classification filtering (exonic, nonsynonymous, all) (`R/mutFilterType.R`)


### Processing and Analysis


**processMut** - `processMut(mafList, processMethod)` - Multi-caller MAF union/intersection operations (`R/processMut.R`)


**selectTrans** - `selectTrans(csqDat, infoDat)` - Transcript prioritization for variant annotations (`R/selectTrans.R`)


**selectMut** - `selectMut(charMatrix)` - Single transcript selection using biotype and consequence ranking (`R/selectMut.R`)


### Data Conversion and Integration


**vcfhelper** - Internal function for single VCF file processing within vcfToMAF workflow (`R/vcfToMAF.R`)


**toMesKit** - `toMesKit(maf, clinicalFile, ...)` - Convert CaMutQC MAF to MesKit package format (`R/toMesKit.R`)


**tomaftools** - `tomaftools(maf, ...)` - Convert CaMutQC MAF to maftools package format (`R/tomaftools.R`)


**jointMAF** - `jointMAF(mafDat, csqInfo, vcfMain)` - Merge consequence annotations into MAF structure (`R/jointMAF.R`)


### Utility and Helper Functions


**readBed** - `readBed(bedVar, bedHeader)` - BED file reader supporting .bed and .rds formats (`R/readBed.R`)


**readINFO** - `readINFO(vcfHeader, vcfMain)` - VCF INFO field parser for metadata extraction (`R/readINFO.R`)


**getVarFeature** - `getVarFeature(vcfPos, ref, alt, csqalt)` - Variant position and type determination (`R/getVarFeature.R`)


**getVarClass** - `getVarClass(vcfConsequence, variantType, inframe)` - Variant classification mapping (`R/getVarClass.R`)


**readBedPanel** - Internal function for TMB assay-specific BED file and gene panel loading (`R/TMB.R`)
