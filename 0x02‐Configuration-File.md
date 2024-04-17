# ⚙️ config.env

- The **config.env** file enables control over the entire execution of the automation chain.
- You can find the default configuration file on [here](https://github.com/LiterallyEthical/r3conwhal3/blob/main/cmd/r3conwhal3/docs/config.env).
- It is possible to set various scanning modes, tool options, personalized wordlists etc. The following explains what each of the options is for:

## General Settings
Values affecting the general workflow of the tool no matter what mode is using  
__** :warning: Warning: a wrong change here can break the output, so be careful :warning: **__

| OPTION | Default | Description |
|------------|-------------|--|
| OUT_DIR | "$HOME/r3conwhal3/results" | Directory to keep all output files |



## Passive Enum Module

| OPTION | Default | Description |
|------------|-------------|--|
| ENABLE_ASSETFINDER | true | Activate [assetfinder](https://github.com/tomnomnom/assetfinder) in passive recon chain |
| ENABLE_AMASS | true | Activate [amass](https://github.com/owasp-amass/amass) in passive recon chain |
| ENABLE_SUBKILL3R | true | Activate [subkill3r](https://github.com/LiterallyEthical/r3conwhal3/blob/main/pkg/subkill3r/subkill3r.go) in passive recon chain |
| SUBFINDER_NUM_OF_THREADS | 100 | Max Go routines |
| AMASS_TIMEOUT | 1 | Number of minutes to let enumeration run before quitting
| SUBKILL3R_WORKER_COUNT | 1000 | Max Go routines |
| SUBKILL3R_SERVER_ADDR | 8.8.8.8:53 | Default DNS server |
| SUBKILL3R_WORDLIST | embedded | Wordlist that contains subdomain prefixes |

## Active Enum Module

| OPTION | Default | Description |
|------------|-------------|--|
| PUREDNS_WORDLIST | embedded | File containing words to test as subdomains against the domain specified | 
| PUREDNS_RESOLVERS | embedded | Text file containing public resolvers |
| PUREDNS_NUM_OF_THREADS | 100 | Max Go routines | 
| GOTATOR_PERMLIST | embedded | List of permutations |
| GOTATOR_DEPTH | 1 | Permutation depth between 1-3 |
| GOTATOR_NUMBERS | 3 | Permute the numbers up and down in given range |
| GOTATOR_NUM_OF_THREADS | 100 | Max Go routines |
| GOTATOR_MINDUP | false | Flag to minimize duplicates |
| GOTATOR_ADV | false | Advanced option. Generate permutations words with subdomains and words with -. And joins permutation word in the back (depth 1). |
| GOTATOR_MD | false | Extract domains and subdomains from subdomains found in 'sub' list |

## WebOps Module

| OPTION | Default | Description |
|------------|-------------|--|
| GOWITNESS_TIMEOUT | 10 | Preflight check timeout | 
| GOWITNESS_RESOLUTION_X | 1440 | Screenshot resolution x  |
| GOWITNESS_RESOLUTION_Y | 900 | Screenshot resolution x  | 
| GOWITNESS_NUM_OF_THREADS | 4 | Max Go routines |
| GOWITNESS_FULLPAGE | false | Take fullpage screenshots |

