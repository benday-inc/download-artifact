[![build-test](https://github.com/benday-inc/download-artifact/actions/workflows/test.yml/badge.svg)](https://github.com/benday-inc/download-artifact/actions/workflows/test.yml)

# Download a specific artifact from a GitHub workflow run

Written by Benjamin Day  
Pluralsight Author | Microsoft MVP  
https://www.benday.com  
https://www.benday.com/honest-cheetah  
info@benday.com  
YouTube: https://www.youtube.com/@_benday  

*Got ideas for GitHub Actions you'd like to see? Found a bug? Let us know by submitting an issue https://github.com/benday-inc/download-artifact/issues. Want to contribute? Submit a pull request.*

This action helps you to download a specific version of an artifact from another GitHub workflow.  Each execution of a GitHub Actions pipeline is assigned a run id.  Unfortunately, the run id is not shown in the user interface but it's available in the URL for the Actions run. 

![How to find the run id](run-id-screenshot.png)

The action downloads the artifact from the supplied run id.  

NOTE: if you simply want to download the latest artifact, use the [Download Latest Artifact action](https://github.com/marketplace/actions/download-latest-artifact-from-a-github-workflow) instead.

## What's new in v3

- Action now runs on **Node 24** (was Node 20). Self-hosted runners must have Node 24 available; GitHub-hosted runners are unaffected.
- Modernized dependencies: `@actions/core` 2.x, `axios` 1.x, `jest` 30, `prettier` 3, `eslint` 9 (flat config), `@typescript-eslint` 8.
- 0 npm vulnerabilities.

**Migration:** consumers should switch from `uses: benday-inc/download-artifact@v2` to `@v3`.

## Usage

To download an artifact from a workflow:  
```yaml
- name: download workflow artifact
  uses: benday-inc/download-artifact@v3
  with:
     token: '${{ secrets.TOKEN_WITH_PERMISSIONS }}'
     repository_owner: 'benday'
     repository_name: 'actionsdemo'
     artifact_name: 'build-output'
     workflow_name: 'my-workflow'
     run_id: '4321235'
     download_path: '${{ github.workspace }}/temp'
     download_filename: 'actionsdemo-artifact.zip'
```

The token only needs read access to GitHub Actions on the repository that has the artifact: the action lists that repository's workflows, workflow runs and artifacts, then downloads the artifact zip. If the artifact is in the same repository as the running workflow, the built-in `${{ secrets.GITHUB_TOKEN }}` is enough as long as the job has the `actions: read` permission. For any other repository, use a personal access token: fine-grained with read-only Actions permission on that repository, or classic with the `repo` scope.

----
## Action Spec:

### Environment variables
- None

### Inputs
- `token` - GitHub token for the target repository
- `repository_owner` - name of the repository account owner
- `repository_name` - name of the repository
- `workflow_name` - name of the workflow that created the artifact
- `artifact_name` - name of artifact to download
- `run_id` - id of the pipeline run that you want to download an artifact from
- `download_path` - location on the agent to download the artifact to.
- `download_filename` - download the artifact file as this filename

### Outputs
- None

## Other GitHub Actions from Benjamin Day Consulting

- [deploy-ef-core-migration](https://github.com/benday-inc/deploy-ef-core-migration): deploy EF Core migrations from compiled DLLs
- [set-property-value-in-appsettings](https://github.com/benday-inc/set-property-value-in-appsettings): set a property value in a JSON file
- [edit-dbconnstr-in-appsettings](https://github.com/benday-inc/edit-dbconnstr-in-appsettings): set a connection string in appsettings.json
- [download-latest-artifact](https://github.com/benday-inc/download-latest-artifact): download the latest artifact from another workflow
