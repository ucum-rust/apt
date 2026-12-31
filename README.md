# ucum APT Repository

Official Debian/Ubuntu APT repository for **ucum** (last published: `0.4.6`).

## Installation

```sh
sudo install -d -m 0755 /etc/apt/keyrings

# Remove any earlier setup of this repository: apt refuses two with different keys
grep -lxF 'URIs: https://ucum-rust.github.io/apt' /etc/apt/sources.list.d/*.sources 2>/dev/null | xargs -r sudo rm -f

curl -fsSL https://ucum-rust.github.io/apt/ucum-rust.github.io-apt.asc | sudo tee /etc/apt/keyrings/ucum-rust.github.io-apt.asc >/dev/null
sudo chmod 644 /etc/apt/keyrings/ucum-rust.github.io-apt.asc

cat <<SOURCES | sudo tee /etc/apt/sources.list.d/ucum-rust.github.io-apt.sources >/dev/null
Types: deb
URIs: https://ucum-rust.github.io/apt
Suites: ./
Signed-By: /etc/apt/keyrings/ucum-rust.github.io-apt.asc
SOURCES

sudo apt update
sudo apt install ucum
```

## Available Packages

- [ucum-cli_0.4.5_amd64.deb](https://ucum-rust.github.io/apt/ucum-cli_0.4.5_amd64.deb)
- [ucum-cli_0.4.5_arm64.deb](https://ucum-rust.github.io/apt/ucum-cli_0.4.5_arm64.deb)
- [ucum_0.4.6_amd64.deb](https://ucum-rust.github.io/apt/ucum_0.4.6_amd64.deb)
- [ucum_0.4.6_arm64.deb](https://ucum-rust.github.io/apt/ucum_0.4.6_arm64.deb)

