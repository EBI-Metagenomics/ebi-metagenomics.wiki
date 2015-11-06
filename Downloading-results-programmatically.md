## Intro
Until we do have a proper REST API in place user would have to use external tool (e.g. **wget**) to programmatically download all results files for a specific project (project bulk download).

This will only work for public projects at the moment.

Downloable results are attached to the run level.

## Procedure

1) Get mappings between project, sample and run accessions. You can get those mappings from the project page (e.g. https://www.ebi.ac.uk/metagenomics/projects/ERP001736). It is very likely that we will provide an export function for this in the near future.

* ERP001736\tERS477979\tERR164409
* ERP001736\tERS477979\tERR315858
* ERP001736\tERS477979\tERR315861

2) Iterate over each mapping line and build the root URL to access results for each individual run. Make sure you set the right version number (you can get that information from the project page).

**Root URL template:**

`https://www.ebi.ac.uk/metagenomics/projects/{project_id}/samples/{sample_id}/runs/{run_id}/results/versions/{version_number}/{domain}/{result_file_type}`

Values for the different domains are:

| **Domain** | **Result file type** |
|:---------------|:-----------------|
|sequences|ProcessedReads|
||ReadsWithPredictedCDS|
||ReadsWithMatches|
||ReadsWithoutMatches|
||PredictedCDS|
||PredictedORFWithoutAnnotation|
||PredictedCDSWithoutAnnotation|
|---------------|-----------------|
|function|InterProScan|
||GOAnnotations|
||GOSlimAnnotations|
|---------------|-----------------|
|taxonomy|unsupported until further notice|

## Implementation

A Python implementation (release candidate) of the procedure, written in Python 2, can be found [here](https://github.com/ProteinsWebTeam/ebi-metagenomics/blob/master/memi/memi-web/developers/python/mgportal_bulk_download.py). Current version 1.0-rc

**How to run the program:**

`python mgportal_bulk_download.py -i {input-file-path} -o {output-directory} -v {1.0,2.0} -t {InterProScan, GOAnnotations, GOSlimAnnotations, ProcessedReads, ReadsWithPredictedCDS, ReadsWithMatches, ReadsWithoutMatches, PredictedCDS, PredicatedCDSWithoutAnnotation, PredictedORFWithoutAnnotation}`

**usage instructions**:

```
-i,--input_file                      Tab-separated file, which contains
                                     the mapping between project,
                                     sample and run. **MANDATORY**
-o,--output_path                     Location of the output directory,
                                     where the download files are stored.
                                     **MANDATORY**
-v,--version                         Version of the pipeline used to
                                     generate the results.**MANDATORY**
-t,--file_type                       Supported file types are: InterProScan,
                                     GOAnnotations, GOSlimAnnotations
                                     ProcessedReads, ReadsWithPredictedCDS,
                                     ReadsWithMatches, ReadsWithoutMatches,
                                     PredictedCDS, PredicatedCDSWithoutAnnotation,
                                     PredictedORFWithoutAnnotation.**OPTIONAL**
                                     Downloads all files if not provided. 
```

**Examples**

**1. Download all files types**

`python mgportal_bulk_download.py -i bulk-download-input.tsv -o /home/{username}/temp -v 2.0`

**2. Download specific files type,e.g. the InterProScan annotation file**

`python mgportal_bulk_download.py -i bulk-download-input.tsv -o /home/{username}/temp -v 2.0 -t InterProScan`

**3. Download a set of files types**

`python mgportal_bulk_download.py -i bulk-download-input.tsv -o /home/{username}/temp -v 2.0 -t InterProScan,GOAnnotations,GOSlimAnnotations`