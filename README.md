# lcov_gh_badges

## TL;DR

A GitHub Action for creating markdown embeddable badges, saved to your repository, directly from an
LCOV data file.

## Details

After looking for and testing several options to create a dynamic badge
for code coverage from [Bazel](https://bazel.io), and I couldn't find one that
cleanly read the `bazel coverage //...` output files, so, I created this.
This project is a solution for many repositories that I have under development
to get a quick view on code health from the README.md files.

This work is inspired by the work from schneegans/dynamic-badges-action@v1.6.0
with a difference in that it evaluates the LCOV data format, and downloads
the SVG file from badges.io, saving it to the repository under 'coverage.svg'.

Once generated, it MAY be linked in a README.md or other markdown file.

## Setup

Add the following ignore to your build file:

### Update Build

```yaml
on:
  push:
    branches:
      - main
    paths-ignore:
      - "**/coverage.svg"
  pull_request:
```

> IMPORTANT: YOU MUST ADD THE IGNORE TO YOUR BUILD PROCESS, FAILURE TO DO SO WILL
> CAUSE A BUILD LOOP.

#### Add a step to read the coverage file

```yaml
...
steps:
  - uses: GoogleCloudPlatform/lcov-coverage-badge@v2.1.0
    with:
      file: ./target/coverage.dat
```

### Add the badge

Add the badge file to a README.md file or AsciiDoc as a link.

```markdown
![coverage](coverage.svg)
```

Example:

![coverage](coverage.svg)

## Provide write access to the repository

The action needs write access to the repository to publish the coverage badge. You can provide it in either of these ways:

- Create a repository secret containing a fine-grained personal access token and pass it to the job.
- Grant the workflow job `contents: write` permission and pass its `GITHUB_TOKEN` to the action.

### Generate a GitHub secret

- Generate a Fine-Grained Token: In your GitHub Developer Settings, create a fine-grained Personal Access Token restricted to your specific repository, granting Read and write permissions under the Contents section.

- Save as a Repository Secret: Navigate to your repository's Settings > Secrets and variables > Actions, and add the generated token as a new repository secret named exactly COVERAGE_TOKEN.

### Grant write access to the job

Add a `permissions` block to the job and grant write access to repository contents:

```yaml
<job_name>:
  permissions:
    contents: write
  runs-on: ...
  steps:
    - ...
```

Then pass the job's `GITHUB_TOKEN` to the action using the `access_token` input:

```yaml
<job_name>:
  permissions:
    contents: write
  steps:
    - uses: GoogleCloudPlatform/lcov-coverage-badge@v2.1.0
      with:
        access_token: ${{ secrets.GITHUB_TOKEN }}
```

## Complete Configuration

```yaml
...
permissions:
  contents: write
steps:
  - uses: GoogleCloudPlatform/lcov-coverage-badge@v2.1.0
    with:
      file: ./target/coverage.dat
      access_token: ${{ secrets.GITHUB_TOKEN }}
      style: flat
      icon_name: googlecloud
      icon_color: 'ffffff'
      label: 'Coverage'
      label_color: 'ffffff'
      critical: 60
      critical_color: '9c2c9c'
      warning: 75
      warning_color: 'd68f0c'
      success_color: '43ad43'
      message_color: 'ffffff'
```

## Output Variables

* coverage_functions_found - total functions found
* coverage_functions_hit - total functions hit (any > 0)
* coverage_lines_found total line count
* coverage_lines_hit - total lines hit (any > 0)
* coverage_score - The score lines hit / lines found
* coverage_badge_url - The URL used to generate the badge

### Additional Contributing Information

Please visit the [Google Open Source](https://opensource.google/documentation/reference/releasing/template/CONTRIBUTING)
page for additional information. If you don't have a CLA on file, fill one out, it's there for your protection.

## License

This project is released under the Apache 2.0 license,
please read the [License File](./LICENSE) file, or visit
[Apache 2 License](https://www.apache.org/licenses/LICENSE-2.0)
for more information.
