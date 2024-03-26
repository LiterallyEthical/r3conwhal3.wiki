# Options

| Flag             | Description                                                       |
| :--------------- | :---------------------------------------------------------------- |
| -A, --all        | Perform all passive & active recon process                        |
| -a, --active     | Perform active recon process (DNS bruteforce & DNS permutation)   |
| -c, --config-dir | Path to directory which config.env exists (default "embedded")    |
| -d, --domain     | Target domain to enumerate                                        |
| -o, --out-dir    | Directory to keep all output (default "$HOME/r3conwhal3/results") |
| -p, --passive    | Perform passive subdomain enumeration process                     |
| -h, --help       | Show help menu                                                    |

<div align="center">

|                                                   :exclamation: **Disclaimer**                                                    |
| :-------------------------------------------------------------------------------------------------------------------------------: |
| See the [**wiki**](https://github.com/LiterallyEthical/r3conwhal3/wiki) for running the **r3conwhal3** with custom configuration. |

</div>

## Example Usage

### Running the scan with default options

```
r3conwhal3 -d <domain-name>
```

### Running the scan with custom options

```
r3conwhal3  -d <domain> [-c <path-to-config-dir>] [-outDir <path-to-out-dir>]
```
