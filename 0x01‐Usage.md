# Options

| Flag             | Description                                                       |
| :--------------- | :---------------------------------------------------------------- |
| -A, --all        | Perform all passive & active recon process                        |
| -a, --active     | Perform active recon process (DNS bruteforce & DNS permutation)   |
| -c, --config-dir | Path to directory which config.env exists (default "embedded")    |
| -d, --domain     | Target domain to enumerate                                        |
| -o, --out-dir    | Directory to keep all output (default "$HOME/r3conwhal3/results") |
| -p, --passive    | Perform passive subdomain enumeration process                     |
| -w, --webops     | Perform web operations such as webscreenshoting, directory fuzzing etc. |
| -h, --help       | Show help menu                                                    |


## Example Usage

### Running the scan with default options

```
r3conwhal3 -d <domain-name>
```

### Running the scan with custom options

```
r3conwhal3  -d <domain> [-c <path-to-config-dir>] [-outDir <path-to-out-dir>]
```


### Running only passive scan

```
r3conwhal3  -p -d <domain>
```

### Running only active scan

```
r3conwhal3  -a -d <domain>
```

### Running passive scan & web_ops 

```
r3conwhal3  -pw -d <domain>
```

### Running active scan & web_ops 

```
r3conwhal3  -aw -d <domain>
```

