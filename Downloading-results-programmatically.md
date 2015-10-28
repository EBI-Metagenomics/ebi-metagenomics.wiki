## Intro
Until we do have a proper REST API in place user would have to use external tool (e.g. **wget**) or script something together in Python for instance to programmatically download all results from a project.

This will only work for public projects at the moment.

Downloable results are attached to the run level.

## Procedure

1) Get mappings between project, sample and run accessions. You can get those mappings from the project page (e.g. https://www.ebi.ac.uk/metagenomics/projects/ERP001736). It is very likely that we will provide an export function for this in the near future.

* ERP001736\tERS477979\tERR164409
* ERP001736\tERS477979\tERR315858
* ERP001736\tERS477979\tERR315861

2) Iterate over each mapping line and build the root URL to access results for each individual run. Make sure you set the right version number (you can get that information from the project page).

**Root URL template:**

`https://www.ebi.ac.uk/metagenomics/projects/{project_id}/samples/{sample_id}/runs/{run_id}/results/versions/{version_number}/{domain}/{result_file}`

Values for the different domains are:

| **Domain** | **Result file name** |
|:---------------|:-----------------|
|sequences|ProcessedReads|
||ReadsWithPredictedCDS|
||ReadsWithMatches|
||ReadsWithoutMatches|
||PredictedCDS|
||PredictedORFWithoutAnnotation|
||PredicatedCDSWithoutAnnotation|
|---------------|-----------------|
|function|InterProScan|

A Python implementation of the procedure, written in Python 2, can be found [here](https://github.com/ProteinsWebTeam/ebi-metagenomics/blob/master/memi/memi-web/developers/python/mgportal_bulk_download.py). In its current implementation it does only works for un-chunked result files!

**How to run the program:**

`python mgportal_bulk_download.py -i {input-file-path} -o {output-directory} -v {1.0,2.0} -t {InterProScan, ProcessedReads, ReadsWithPredictedCDS, ReadsWithMatches, ReadsWithoutMatches, PredictedCDS, PredicatedCDSWithoutAnnotation, PredictedORFWithoutAnnotation}`

**usage instructions**:

```
 -i,--input_file                            Tab-separated file, which contains
                                            the mapping between project,
                                            sample and run.
 -o,--output_path                           Location of the output directory,
                                            where the download files are stored.
 -v,--version                               Version of the pipeline used to
                                            generate the results.
 -t,--file_type                             Possible file types are: InterProScan,
                                            ProcessedReads, ReadsWithPredictedCDS,
                                            ReadsWithMatches, ReadsWithoutMatches,
                                            PredictedCDS, PredicatedCDSWithoutAnnotation,
                                            PredictedORFWithoutAnnotation
```
