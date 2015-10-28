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
 -i,--input_file                            Tab-separated file, which contains the mapping between project,
                                            sample and run.
 -b,--output-file-base <OUTPUT-FILE-BASE>   Optional, base output filename
                                            (relative or absolute path).
                                            Note that this option, the
                                            --output-dir (-d) option and
                                            the --outfile (-o) option are
                                            mutually exclusive.  The
                                            appropriate file extension for
                                            the output format(s) will be
                                            appended automatically. By
                                            default the input file
                                            path/name will be used.
 -d,--output-dir <OUTPUT-DIR>               Optional, output directory.
                                            Note that this option, the
                                            --outfile (-o) option and the
                                            --output-file-base (-b) option
                                            are mutually exclusive. The
                                            output filename(s) are the
                                            same as the input filename,
                                            with the appropriate file
                                            extension(s) for the output
                                            format(s) appended
                                            automatically .
 -dp,--disable-precalc                      Optional.  Disables use of the
                                            precalculated match lookup
                                            service.  All match
                                            calculations will be run
                                            locally.
 -f,--formats <OUTPUT-FORMATS>              Optional, case-insensitive,
                                            comma separated list of output
                                            formats. Supported formats are
                                            TSV, XML, GFF3, HTML and SVG.
                                            Default for protein sequences
                                            are TSV, XML and GFF3, or for
                                            nucleotide sequences GFF3 and
                                            XML.
 -goterms,--goterms                         Optional, switch on look up of
                                            corresponding Gene Ontology
                                            annotation (IMPLIES -iprlookup
                                            option)
 -i,--input <INPUT-FILE-PATH>               Optional, path to fasta file
                                            that should be loaded on
                                            Master startup. Alternatively,
                                            in CONVERT mode, the
                                            InterProScan 5 XML file to
                                            convert.
 -iprlookup,--iprlookup                     Switch on look up of
                                            corresponding InterPro
                                            annotation.
 -ms,--minsize <MINIMUM-SIZE>               Optional, minimum nucleotide
                                            size of ORF to report. Will
                                            only be considered if n is
                                            specified as a sequence type.
                                            Please be aware of the fact
                                            that if you specify a too
                                            short value it might be that
                                            the analysis takes a very long
                                            time!
 -o,--outfile <EXPLICIT_OUTPUT_FILENAME>    Optional explicit output file
                                            name (relative or absolute
                                            path).  Note that this option,
                                            the --output-dir (-d) option
                                            and the --output-file-base
                                            (-b) option are mutually
                                            exclusive. If this option is
                                            given, you MUST specify a
                                            single output format using the
                                            -f option.  The output file
                                            name will not be modified.
                                            Note that specifying an output
                                            file name using this option
                                            OVERWRITES ANY EXISTING FILE.
```
