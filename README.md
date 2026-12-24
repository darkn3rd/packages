# darkn3rd/packages

Signed apt and dnf repositories for Linux, for amd64 (x86_64) and arm64 (aarch64), published at
<https://darkn3rd.github.io/packages>.

| Package | What it is | Source |
| --- | --- | --- |
| `vagrant-rogue` | Vagrant with its own Ruby 4.0, in `/opt/vagrant`; installs `vagrant` | [darkn3rd/rogue](https://github.com/darkn3rd/rogue), an unofficial fork of [hashicorp/vagrant](https://github.com/hashicorp/vagrant) |

`vagrant-rogue` can't be installed next to HashiCorp's `vagrant` package: remove that one first.

## Install

Debian 12 and Ubuntu 22.04, or newer:

```bash
sudo curl -fsSL https://darkn3rd.github.io/packages/key.asc -o /usr/share/keyrings/darkn3rd.asc
echo "deb [signed-by=/usr/share/keyrings/darkn3rd.asc] https://darkn3rd.github.io/packages/apt stable main" | sudo tee /etc/apt/sources.list.d/darkn3rd.list
sudo apt update
sudo apt install vagrant-rogue
```

Fedora, and AlmaLinux, Rocky Linux or RHEL 9 or newer:

```bash
sudo curl -fsSL https://darkn3rd.github.io/packages/rpm/darkn3rd.repo -o /etc/yum.repos.d/darkn3rd.repo
sudo dnf install vagrant-rogue
```

dnf asks you to accept the signing key the first time. Its fingerprint is
`E955 80C7 3C89 1147 99D2 BA82 367C E6EA 364C 9B8E`.

## How it is published

`.github/workflows/publish.yml` runs every day, on each push to `main`, and by hand. It takes the
`.deb` and `.rpm` files from the 3 newest releases that have any, for each repository in `sources`:

- **apt**: the `.deb` files and their index go on the site. The index is signed, and has each
  package's checksum.
- **dnf**: only the index goes on the site. The workflow signs each `.rpm` and keeps it in this
  repository's release named `rpms`, which the index points to. The index is signed too.

GitHub Pages allows a site of 1 GB, so `scripts/build-site` stops before that.

`scripts/test DIR` tries all of this on this computer, with Docker and a throwaway key. `DIR` is a
folder of `.deb` and `.rpm` files.

## Set up the signing key

Needed once. The private key signs what everyone who uses these repositories will trust, so use a
key made only for this, and keep it out of the repository.

1. Turn on Pages, and make the environment that holds the key, which only `main` can use:

   ```bash
   gh api -X POST repos/darkn3rd/packages/pages -f build_type=workflow
   gh api -X PUT repos/darkn3rd/packages/environments/github-pages -F "deployment_branch_policy[protected_branches]=false" -F "deployment_branch_policy[custom_branch_policies]=true"
   gh api -X POST repos/darkn3rd/packages/environments/github-pages/deployment-branch-policies -f name=main
   ```

2. Make the key, in a folder of its own, and a copy of it:

   ```bash
   export GNUPGHOME="$(mktemp -d)"
   gpg --batch --passphrase "" --quick-generate-key "darkn3rd packages" rsa4096 sign 5y
   gpg --armor --export-secret-keys > ~/darkn3rd-packages-private.asc
   ```

3. Store it where the workflow can read it. The second command should list `GPG_PRIVATE_KEY`:

   ```bash
   gh secret set GPG_PRIVATE_KEY --env github-pages --repo darkn3rd/packages < ~/darkn3rd-packages-private.asc
   gh secret list --env github-pages --repo darkn3rd/packages
   ```

4. Save the copy offline, such as in a password manager. GitHub never shows it again, and if it is
   lost, everyone has to install a new key by hand.

5. Only then, delete the file and the folder:

   ```bash
   rm ~/darkn3rd-packages-private.asc
   gpgconf --kill all
   rm -r "$GNUPGHOME"
   ```

The key lasts 5 years. To extend it before then, import the copy, run
`gpg --quick-set-expire FINGERPRINT 5y`, and repeat steps 3 and 4. People who already use the apt
repository then need to download `key.asc` again.
