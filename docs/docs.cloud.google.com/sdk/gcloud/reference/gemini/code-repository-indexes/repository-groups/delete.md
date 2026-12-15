---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete
uri: https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete
title: gcloud gemini code-repository-indexes repository-groups delete
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud gemini code-repository-indexes repository-groups delete - delete a repository group from a given code repository index instance

SYNOPSIS

`gcloud gemini code-repository-indexes repository-groups delete` ( [`REPOSITORY_GROUP`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#REPOSITORY_GROUP) : [`--code-repository-index`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#--code-repository-index) = `CODE_REPOSITORY_INDEX` [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#--location) = `LOCATION` ) \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#--async) \] \[ [`--request-id`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#--request-id) = `REQUEST_ID` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/gemini/code-repository-indexes/repository-groups/delete#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Delete a repository group from a given code repository index instance.

EXAMPLES

To delete a repository group `my-repository-group` from a code repository index instance `my-instance` in project `my-project` and location `us-central1` with a fully qualified name, run:

```bash
gcloud gemini code-repository-indexes repository-groups delete my-repository-group --code-repository-index=my-instance --project=my-project
```

POSITIONAL ARGUMENTS

RepositoryGroup resource - Name of the resource The arguments in this group can be used to specify the attributes of this resource. (NOTE) Some attributes are not given arguments in this group but can be set in other ways.

To set the `project` attribute:

- provide the argument `repository_group` on the command line with a fully specified name;
- provide the argument `--project` on the command line;
- set the property `core/project` .

This must be specified.

`REPOSITORY_GROUP`  
ID of the repositoryGroup or fully qualified identifier for the repositoryGroup.

To set the `repository_group` attribute:

- provide the argument `repository_group` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--code-repository-index` = `CODE_REPOSITORY_INDEX`  
The codeRepositoryIndex id of the repositoryGroup resource.

To set the `code-repository-index` attribute:

- provide the argument `repository_group` on the command line with a fully specified name;
- provide the argument `--code-repository-index` on the command line.

`--location` = `LOCATION`  
The location id of the repositoryGroup resource.

To set the `location` attribute:

- provide the argument `repository_group` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

FLAGS

`--async`  
Return immediately, without waiting for the operation in progress to complete.

`--request-id` = `REQUEST_ID`  
An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes after the first request.

The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000).

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `cloudaicompanion/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/gemini>
