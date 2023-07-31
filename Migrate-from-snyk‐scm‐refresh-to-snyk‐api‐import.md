This guide aims to ease up the transition between working with the deprecated snyk-scm-refresh tool and the snyk-api-import tool.

# Some Differences
## Language
snyk-scm-refresh was written in `Python` whereas snyk-api-import is written in `Typescript`

snyk-scm-refresh could be ran using either `Python` or a standalone executable whereas snyk-api-import can be ran using `npm or yarn` or a standalone executable. Please refer to [Snyk's Public Documentation](https://docs.snyk.io/snyk-api-info/other-tools/tool-snyk-api-import#installation) for more information. 

# Migration
## Detecting an Importing New Manifests

## Removing Projects for manifests that no longer exist

## Update projects when a repo has been renamed

## Detect and update default branch change (not renaming)

## Enable Snyk Code analysis for repos

## Detect deleted repos and log for review