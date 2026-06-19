# Manually install superpowers for speckit `superb` extension

## Install superpowers
```shell
mkdir -p ~/.agents/skills
# Install hard requirements (minimum to unblock)
git clone https://github.com/obra/superpowers ~/.agents/superpowers-src

# (optional) checkout to a tag
git fetch origin
git checkout tags/v6.0.3

```

### Install skills

#### Use soft link to install all skills
```bash

# Use soft link to install all skills
cd ~/.agents
ln -s superpowers-src/skills skills
```

#### Copy selected skills

```bash
# Install hard requirements (minimum to unblock)
git clone https://github.com/obra/superpowers ~/.agents/superpowers-src
cp -r ~/.agents/superpowers-src/skills/test-driven-development     ~/.agents/skills/
cp -r ~/.agents/superpowers-src/skills/verification-before-completion ~/.agents/skills/

# Optional: install remaining skills
cp -r ~/.agents/superpowers-src/skills/systematic-debugging         ~/.agents/skills/
cp -r ~/.agents/superpowers-src/skills/receiving-code-review        ~/.agents/skills/
cp -r ~/.agents/superpowers-src/skills/finishing-a-development-branch ~/.agents/skills/
```

## install speckit `superb` extension

```bash
specify extension add superb

# update if it's already installed
specify extension update superb
```

## Validate in vs code GitHub Copilot extension

```bash
/speckit.superb.check
```