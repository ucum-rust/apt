# ucum-cli APT Repository

Official Debian/Ubuntu APT repository for **ucum-cli** (latest: `0.4.5`).

## Installation

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://ucum-rust.github.io/apt/ucum-cli.asc | sudo tee /etc/apt/keyrings/ucum-cli.asc >/dev/null
sudo chmod 644 /etc/apt/keyrings/ucum-cli.asc

cat <<SOURCES | sudo tee /etc/apt/sources.list.d/ucum-cli.sources >/dev/null
Types: deb
URIs: https://ucum-rust.github.io/apt
Suites: ./
Signed-By: /etc/apt/keyrings/ucum-cli.asc
SOURCES

sudo apt update
sudo apt install ucum
```

## Available Packages

- [ucum-cli_0.4.5_amd64.deb](https://ucum-rust.github.io/apt/ucum-cli_0.4.5_amd64.deb)
- [ucum-cli_0.4.5_arm64.deb](https://ucum-rust.github.io/apt/ucum-cli_0.4.5_arm64.deb)

