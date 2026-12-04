[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

# step-security/runs-on-cli

Secure drop-in replacement for [runs-on/cli](https://github.com/runs-on/cli). Installs the RunsOn CLI (`roc`) on GitHub Actions runners.

## Usage

```yaml
- uses: step-security/runs-on-cli@v3
  with:
    version: 'latest'  # Optional: defaults to 'latest'
```

## Example

```yaml
name: Lint RunsOn Config

on:
  pull_request:
    paths:
      - '.github/runs-on.yml'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: step-security/runs-on-cli@v3

      - name: Lint runs-on.yml
        run: roc lint .github/runs-on.yml
```

## Inputs

| Input     | Description                                              | Required | Default  |
|-----------|----------------------------------------------------------|----------|----------|
| `version` | Version of RunsOn CLI to install (e.g., `v3.7.0`)       | No       | `latest` |

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
