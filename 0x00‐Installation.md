# 💿 Installing r3conwhal3 

### UNIX/WSL

- `r3conwhal3` requires go >= 1.21.1+ to install and paths correctly set ($GOPATH, $GOROOT).

Run the following command to get the repo:

```
go install -v github.com/LiterallyEthical/r3conwhal3/cmd/r3conwhal3@latest
```

Run the following command to install dependencies

```
wget "https://raw.githubusercontent.com/LiterallyEthical/r3conwhal3/main/installer.sh"
chmod +x installer.sh
./installer.sh
```

OR

```
git clone https://github.com/LiterallyEthical/r3conwhal3
cd r3conwhal3/
chmod +x installer.sh
./installer.sh
```

### Docker Image 🐳

- Pull the image

```
docker pull literallyethical/r3conwhal3
```

- Run the container

```
docker run -it -v </path/to/folder>:/app/results --rm literallyethical/r3conwhal3 run -d <target-domain> -o /app/results
```

- Specify the **OutputFolder** to saving results for later and choose a **target domain** to enumerate. For detail information, please refer to the [Docker](https://hub.docker.com/r/literallyethical/r3conwhal3) documentation.

<div align="center">
  
| :exclamation:  **Disclaimer**  |
|:-------------------:|
| **This project is in active development**. Expect breaking changes with releases. |

</div>