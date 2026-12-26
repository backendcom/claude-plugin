# backendcom plugin

Skills for working with the platform from a coding agent. Published from the
platform's own repository; changes made here are overwritten.

## Install

In Claude Code:

    /plugin marketplace add backendcom/claude-plugin
    /plugin install backendcom@backendcom

The skills drive the `platform` command-line client, which is installed
separately. macOS, with Homebrew:

    brew install backendcom/tap/platform-cli

Debian and Ubuntu:

    sudo apt-get update && sudo apt-get install -y curl ca-certificates
    sudo install -d -m 0755 /etc/apt/keyrings
    sudo curl -fsSL https://packages.beta.backend.com/platform.asc -o /etc/apt/keyrings/platform.asc
    echo "deb [signed-by=/etc/apt/keyrings/platform.asc] https://packages.beta.backend.com/apt stable main" | sudo tee /etc/apt/sources.list.d/platform.list
    sudo apt-get update && sudo apt-get install -y platform-cli

Fedora, Rocky Linux, AlmaLinux and RHEL:

```
sudo tee /etc/yum.repos.d/platform.repo <<'REPO'
[platform]
name=Platform
baseurl=https://packages.beta.backend.com/rpm/el/$basearch
enabled=1
gpgcheck=0
repo_gpgcheck=1
gpgkey=https://packages.beta.backend.com/platform.asc
REPO
sudo dnf install -y platform-cli
```

Then sign in once with `platform login`.

## Skills

| Skill | What it does |
|---|---|
| `/backendcom:deploy` | Puts a directory of website files live on a website, runs the website's server commands (install, migrate, build), sets its environment variables, checks the result, lists deploys and rolls one back; creates the website when asked |
