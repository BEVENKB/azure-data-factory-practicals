# Azure Data Factory – Practical Activities

A curated collection of screenshots from hands-on Azure Data Factory exercises. These are separate demonstrations, not a single production pipeline.

## Activities

### Variables And Parameters
Append and set variables; pipeline parameter configuration.

- [Parameter configuration](01-variables-and-parameters/01-parameter-configuration.png)
- [Append and set variable output](01-variables-and-parameters/02-append-and-set-variable-output.png)

### Sql To Blob Copy
Copy data from Azure SQL Database to Blob Storage and inspect the destination.

- [Sql query editor](02-sql-to-blob-copy/01-sql-query-editor.png)
- [Copy activity success](02-sql-to-blob-copy/02-copy-activity-success.png)
- [Copy run details](02-sql-to-blob-copy/03-copy-run-details.png)
- [Destination file content](02-sql-to-blob-copy/04-destination-file-content.png)

### Get Metadata
Retrieve metadata and pass a value to a pipeline variable.

- [Metadata and variable success](03-get-metadata/01-metadata-and-variable-success.png)
- [Variable output](03-get-metadata/02-variable-output.png)

### Execute Pipeline Fail Wait
Invoke another pipeline and configure failure-dependent activities.

- [Execute pipeline output](04-execute-pipeline-fail-wait/01-execute-pipeline-output.png)
- [Wait configuration](04-execute-pipeline-fail-wait/02-wait-configuration.png)
- [Pipeline run result](04-execute-pipeline-fail-wait/03-pipeline-run-result.png)

### Foreach
Iterate through a file list using parameterized Copy Data activities.

- [File list variable](05-foreach/01-file-list-variable.png)
- [Foreach settings](05-foreach/02-foreach-settings.png)
- [Parameterized copy source](05-foreach/03-parameterized-copy-source.png)
- [Foreach run results](05-foreach/04-foreach-run-results.png)

### Mapping Data Flow
Configure SQL sources, preview derived columns and sorting, and demonstrate join, filter and sink configuration.

- [Sql table editor](06-mapping-data-flow/01-sql-table-editor.png)
- [Sql source query](06-mapping-data-flow/02-sql-source-query.png)
- [Source connection success](06-mapping-data-flow/03-source-connection-success.png)
- [Derived salary preview](06-mapping-data-flow/04-derived-salary-preview.png)
- [Sorted data preview](06-mapping-data-flow/05-sorted-data-preview.png)
- [Left outer join configuration](06-mapping-data-flow/06-left-outer-join-configuration.png)
- [Filter sort sink flow](06-mapping-data-flow/07-filter-sort-sink-flow.png)
- [Pipeline data flow settings](06-mapping-data-flow/08-pipeline-data-flow-settings.png)

### If Condition
Branch on a condition and inspect true and false execution outputs.

- [Condition variables](07-if-condition/01-condition-variables.png)
- [True branch success](07-if-condition/02-true-branch-success.png)
- [True branch output](07-if-condition/03-true-branch-output.png)
- [False branch output](07-if-condition/04-false-branch-output.png)

### Switch
Route Copy Data activities by a pipeline parameter; verify Case1 and default execution.

- [Switch expression and cases](08-switch/01-switch-expression-and-cases.png)
- [Case1 success](08-switch/02-case1-success.png)
- [Copy output metrics](08-switch/03-copy-output-metrics.png)
- [Default success](08-switch/04-default-success.png)
- [Destination folders](08-switch/05-destination-folders.png)

### Validation
Validate dataset existence; output reports exists: true.

- [Validation success output](09-validation/01-validation-success-output.png)

## Notes
- Screenshots show configuration, previews and selected debug results. A preview does not prove a full data flow execution.
- Case2 execution is not evidenced by the selected screenshots.
- Repeated images, empty schemas, error dialogs and redundant intermediate screens were omitted.
- Browser chrome and global account headers were cropped for privacy. Review remaining resource names, run IDs and sample data before publishing.
- This repository contains screenshots and documentation, not deployable ADF pipeline definitions.
