## Intro
Until we do have a proper REST API in place user would have to use external tool (e.g. **wget**) to programmatically download all results from a project.

This will only work for public projects.

Results are attached to the run level.

## Procedure

1) Get mappings between project, sample and run accessions. You can get those mappings from the project page (e.g. https://www.ebi.ac.uk/metagenomics/projects/ERP001736). It is very likely that we will provide an export function for this in the near future.

* ERP001736,ERS477979,ERR164409
* ERP001736,ERS477979,ERR315858
* ERP001736,ERS477979,ERR315861

2) Iterate over each mapping line and build the root URL to access results for each individual run. Make sure you set the right version number (you can get that information from the project page).

The template to build the root URL is:

`https://www.ebi.ac.uk/metagenomics/projects/{project_id}/samples/{sample_id}/runs/{run_id}/results/versions/{version_number}`

e.g.
`https://www.ebi.ac.uk/metagenomics/projects/ERP001736/samples/ERS477979/runs/ERR164409/results/versions/2.0`

3) Now iterate over the different result file domains (sequences or function) and result file names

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


e.g.
`https://www.ebi.ac.uk/metagenomics/projects/ERP001736/samples/ERS477979/runs/ERR164409/results/versions/2.0/sequences/ProcessedReads`

3a) For each result file get the number of chunks

e.g.
`https://www.ebi.ac.uk/metagenomics/projects/ERP001736/samples/ERS477979/runs/ERR315858/results/versions/2.0/sequences/ProcessedReads/chunks`


3b) Iterate over the number of chunks and download the result files using wget for instance

`//Pseudo code`

`for i in $( chunkSize); do`

`wget -O ERR315858_processedReads_$i.fasta https://www.ebi.ac.uk/metagenomics/projects/ERP001736/samples/ERS477979/runs/ERR315858/results/versions/2.0/sequences/ProcessedReads/chunks/$i`

`done`






