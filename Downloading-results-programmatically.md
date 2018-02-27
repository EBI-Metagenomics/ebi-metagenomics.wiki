## Intro
The EBI Metagenomics group provides a Python script for project bulk downloads. 

This will only work for public projects at the moment.

## Procedure

The tool iterates over all project samples and runs and builds the root URL to access results for each individual run. Make sure you set the right version number (you can get that information from the project page, https://www.ebi.ac.uk/metagenomics/).

**URL template:**

`https://www.ebi.ac.uk/metagenomics/projects/{project_id}/samples/{sample_id}/runs/{run_id}/results/versions/{version_number}/{domain}/{result_file_type}`

Values for the different domains are:

| **Domain** | **Result file type**          | **Description**                                      | **Supported versions** |
|:-----------|:------------------------------|:-----------------------------------------------------|:-----------------------|
| sequences  | ProcessedReads                | Processed nucleotide reads                           | >=1.0                  |
|            | ReadsWithPredictedCDS         | Processed reads with pCDS                            | >=1.0                  |
|            | ReadsWithMatches              | Processed reads with annotation                      | >=1.0                  |
|            | ReadsWithoutMatches           | Processed reads without annotation                   | >=1.0                  |
|            | PredictedCDS                  | All predicted CDS                                    | <=2.0                  |
|            | PredictedCDSWithAnnotation    | Predicted CDS with annotation                        | >=3.0                  |
|            | PredictedCDSWithoutAnnotation | Predicted CDS without annotation                     | >=1.0                  |
|            | PredictedORFWithoutAnnotation | Predicted ORF without annotation                     | >=1.0                  |
|            | ncRNA-tRNA-FASTA              | Predicted tRNAs                                      | >=3.0                  |
| --------   | --------                      | --------                                             | --------               |
| function   | InterProScan                  | InterPro matches                                     | >=1.0                  |
|            | GOAnnotations                 | Complete GO annotation                               | >=1.0                  |
|            | GOSlimAnnotations             | GO slim annotation                                   | >=1.0                  |
| --------   | --------                      | --------                                             | --------               |
| taxonomy   | 5S-rRNA-FASTA                 | Reads encoding 5S rRNA                               | >=1.0                  |
|            | 16S-rRNA-FASTA                | Reads encoding 16S rRNA                              | >=1.0                  |
|            | 23S-rRNA-FASTA                | Reads encoding 23S rRNA                              | >=1.0                  |
|            | OTU-TSV                       | OTUs, reads and taxonomic<br>assignments in TSV format  | >=1.0                  |
|            | OTU-BIOM                      | OTUs, reads and taxonomic<br>assignments                | 1.0                    |
|            | OTU-table-HDF5-BIOM           | OTUs, reads and taxonomic<br>assignments in HDF5 format | >=1.0                  |
|            | OTU-table-JSON-BIOM           | OTUs, reads and taxonomic<br>assignments in JSON format | >=1.0                  |
|            | NewickTree                    | Phylogenetic tree                                    | 1.0                    |
|            | NewickPrunedTree              | Phylogenetic tree                                    | >=2.0                  |

## Implementation

A Python implementation (release candidate) of the procedure, written in Python 2, can be found [here](https://raw.githubusercontent.com/ProteinsWebTeam/ebi-metagenomics/master/memi/memi-web/developers/python/mgportal_bulk_download.py). Current version 1.1.

**How to run the program:**

`python mgportal_bulk_download.py -p {project-accession} -o {output-directory} -v {1.0,2.0,3.0} -t {InterProScan, GOAnnotations, GOSlimAnnotations, ProcessedReads, ReadsWithPredictedCDS, ReadsWithMatches, ReadsWithoutMatches, PredictedCDS, PredictedCDSWithoutAnnotation, PredictedORFWithoutAnnotation}`

**usage instructions**:

```
usage: mgportal_bulk_download.py [-h] -p PROJECT_ID -o OUTPUT_PATH -v VERSION
                                 [-t FILE_TYPE]

MGPortal bulk download tool.

mandatory and optional arguments:
-h, --help                           show this help message and exit
-p,--project_id                      Project accession (e.g. ERP001736, SRP000319)
                                     from a project which is publicly available
                                     on the EBI Metagenomics website
                                     (https://www.ebi.ac.uk/metagenomics/projects).
                                     **MANDATORY**
-o,--output_path                     Location of the output directory,
                                     where the downloadable files get stored.
                                     **MANDATORY**
-v,--version                         Version of the pipeline used to
                                     generate the results.
                                     **MANDATORY**
-t,--file_type                       Supported file types are:
                                     AllFunction, AllTaxonomy, AllSequences
                                     OR a comma-separated list of
                                     supported file types:
                                     ProcessedReads, ReadsWithPredictedCDS,
                                     ReadsWithMatches, ReadsWithoutMatches,
                                     PredictedCDS, PredictedCDSWithoutAnnotation,
                                     PredictedORFWithoutAnnotation, ncRNA-tRNA-FASTA
                                     PredictedCDSWithAnnotation, InterProScan,
                                     GOAnnotations, GOSlimAnnotations, 5S-rRNA-FASTA,
                                     16S-rRNA-FASTA, 23S-rRNA-FASTA,
                                     OTU-TSV, OTU-BIOM, OTU-table-HDF5-BIOM,
                                     OTU-table-JSON-BIOM, NewickTree,
                                     NewickPrunedTree OR a single file type.
                                     **OPTIONAL**
                                     Downloads all file types if not provided. 
```

**Examples**

**1. Download all files types**

```
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0
```

**2. Download all taxonomic results**

```
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0 -t AllTaxonomy
```

**3. Download all functional results**

```
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0 -t AllFunction
```

**4. Download all sequence data**

```
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0 -t AllSequences
```

**5. Download specific files type,e.g. the InterProScan annotation file**

```shell
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0 -t InterProScan
```

**6. Download a set of files types**

```shell
python mgportal_bulk_download.py -p ERP001736 -o /home/{username}/temp -v 2.0 -t InterProScan,GOAnnotations,GOSlimAnnotations
```