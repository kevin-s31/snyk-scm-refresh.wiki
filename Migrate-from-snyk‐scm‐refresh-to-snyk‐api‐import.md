This guide aims to ease up the transition between working with the deprecated snyk-scm-refresh tool and the snyk-api-import tool.

# Some Differences
## Language
snyk-scm-refresh was written in `Python` whereas snyk-api-import is written in `Typescript`

snyk-scm-refresh was ran using either `Python` or a standalone executable whereas snyk-api-import can be run using `npm or yarn` or a standalone executable. Please refer to [Snyk's Public Documentation](https://docs.snyk.io/snyk-api-info/other-tools/tool-snyk-api-import#installation) for more information. 

# Migration
## Detecting an Importing New Manifests
Use Snyk-API-Import tool following the [Kicking off an Import Section](https://github.com/snyk-tech-services/snyk-api-import#table-of-contents)


## Removing Projects for manifests that no longer exist

## Update projects when a repo has been renamed

## Detect and update default branch change (not renaming)

## Enable Snyk Code analysis for repos

## Detect deleted repos and log for review