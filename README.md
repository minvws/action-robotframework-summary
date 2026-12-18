# Robot Framework Test Summary GitHub Action

This GitHub Action can be used to parse the result of Robot Framework tests into a summary and push these to the GitHub
Action pipeline summary. The summary will contain both a count of the tests (total, successful, failed), as well as a
list of all tests with their individual test result.

## Installation

### Requirements

- A runner with Python and pip available as `python`: the action installs `requests` and `robotframework` with
  `python -m pip install` and runs a Python script.
- A Robot Framework results file (`output.xml`) created by a previous step in the job.
- Optional: endpoints that serve a `/version.json` containing a `version` key, when you want to include component
  versions in the summary.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-robotframework-summary@v1
```

## Configuration

The following parameters are available:

| Option | Required | Default value | Description |
| -- | -- | -- | -- |
| `output_file` | Yes | `tests/robot_framework/results/output.xml` | Location of the output.xml file, containing the Robot Framework test results. |
| `endpoints` | No | | Provide a comma-separated list of endpoints for which the version number should be included in the summary. The endpoints should serve a /version.json. |
| `username` | No | | Optional username for basic authentication on the endpoints. |
| `password` | No | | Optional password for basic authentication on the endpoints. |

## Usage

Add the following action to the steps section of your pipeline.

### Basic usage

```yaml
    - name: Publish test results
      uses: minvws/action-robotframework-summary@v1
      if: always()
      with:
        output_file: 'tests/robot_framework/results/output.xml'
```

### Include component versions in summary

```yaml
    - name: Publish test results
      uses: minvws/action-robotframework-summary@v1
      if: always()
      with:
        output_file: 'tests/robot_framework/results/output.xml'
        endpoints: 'https://example-environment.rdobeheer.nl,https://example-environment2.rdobeheer.nl/static'
        username: '${{ secrets.USERNAME }}'
        password: '${{ secrets.PASSWORD }}'
```

## Development

Create a virtual environment with the requirements installed (uses `python3.11`):

```shell
make venv
```

Generate a report from the included `example_output.xml`:

```shell
make generate_report
```

Remove the virtual environment:

```shell
make clean_venv
```

The CI workflow lints the Python code with `pylint` and the Markdown files with `markdownlint-cli2`.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/action-robotframework-summary). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
