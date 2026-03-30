# lat check Action

Runs `lat check` from [lat.md](https://lat.md) to validate the documentation.

## Usage
```yaml
name: lat check
on: [push, pull_request]

permissions:
  contents: read

jobs:
  lat-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: your-username/lat-check-action@v1
        with:
          node-version: "22"  # optional, defaults to 22
```