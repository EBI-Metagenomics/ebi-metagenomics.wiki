## Intro
**MGnify provides a Python script for project bulk downloads that is now a part of [MG-toolkit](https://pypi.org/project/mg-toolkit/).**

This will only work for public projects at the moment.

## Procedure

The tool iterates over all project samples and runs and builds the root URL to access results for each individual run. Make sure you set the right version number (you can get that information from the project page, https://www.ebi.ac.uk/metagenomics/).

### URL template:

```
https://www.ebi.ac.uk/metagenomics/api/v1/studies/{studies_id}/pipelines/{pipeline_version}/file/{file_name}
```

### Values for the different domains are:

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

Bulk download script was migrated to [MG-toolkit](https://pypi.org/project/mg-toolkit/) to simplify installation process on Python 3.4+. Source code can be found [here](https://github.com/EBI-Metagenomics/emg-toolkit/blob/master/mg_toolkit/bulk_download.py).
