
## Notes

- Only two files should ever be manually installed in dom0: the `risk` CLI, and its `_risk` completion script.
  **Installing software in dom0 is and always will be a security risk**, therefore you **should** spend the **required** 
  time to thorougly review the code in them. A good hour should be needed for this, since these scripts are 
  quite long (although most of the CLI is auto-generated, and redundant, so quickly reviewed).
- It is advised first [to install](https://github.com/wizardofhoms/risks/wiki/Installation) the `risks` CLI in a vault VM. Unlike for `risks`, you won't need to build any 
  software from source in a dedicated qube.
- It is *not* mandatory to create an identity in the vault now, although you could: as you'll see later, 
  you can equip an existing vault identity with `risk`.
- The installation instructions below involve third-party software, and since installation steps might change 
  overtime for these, you should always verify the instructions below match the instructions provided in the 
  third-party tools' documentation. A link is always provided for each of them.

To follow the installation instructions, you need:
- A working Qubes installation with network access.
- A (disposable) VM through which to download various components.


# Software install

## Risk CLI

In a qube with network access, download the `risk` CLI and completions, and verify the signatures:
```bash
wget https://github.com/wizardofhoms/risk/releases/download/0.1.0/risk
wget https://github.com/wizardofhoms/risk/releases/download/0.1.0/risk.gpg
wget https://github.com/wizardofhoms/risk/releases/download/0.1.0/risk.sha
wget https://github.com/wizardofhoms/risk/releases/download/0.1.0/_risk

# Import wizardofhoms GPG key
gpg --keyserver keys.openpgp.org --search wizardofhoms@proton.me
gpg --verify risk.gpg risk
sha256sum -c risk.sha
```
Alternatively, you can get the GPG keys here: https://keys.openpgp.org/search?q=wizardofhoms@proton.me

Again, you **should take the time to inspect those scripts**, before proceeding to move them in dom0.
In a dom0 shell:
```bash
# Get the files
qvm-run --pass-io <networked_vm> 'cat risk' > risk
qvm-run --pass-io <networked_vm> 'cat _risk' > _risk

# Command CLI 
sudo mv risk /usr/local/bin && sudo chmod +x /usr/local/bin/risk

# Completions
sudo mkdir -p /usr/local/share/zsh/site-functions
sudo mv _risk /usr/local/share/zsh/site-functions/_risk
```

## Split-browser

`Qubes-app-split-browser` consists of three packages, each to be installed in a separate qube.
To install those packages through the `qubes-repo-contrib` repository, set it up first (instructions also [here](https://www.qubes-os.org/doc/installing-contributed-packages)):

In a Fedora-based template, use dnf:
```bash
sudo dnf install qubes-repo-contrib
```
In a Debian-based template, use apt:
```bash
sudo apt update && sudo apt install qubes-repo-contrib
```

Create a new persistent VM or take an existing one, and configure it to launch the right 
DisposableVMs and (optionally, for safety against user error) to have no network access itself:
```bash
qvm-create --label=purple surfer
qvm-prefs surfer default_dispvm whonix-ws-XX-dvm
qvm-prefs surfer netvm ''
```

Then, install the corresponding Split-browser packages (use either `dnf install` or `apt install`):
- In the backend: `sudo dnf install qubes-split-browser`
- In the browser VM template: `sudo dnf install qubes-split-browser-disp`

## Qubes-task (optional)

To install qubes-task (a template manager in dom0), we need to perform some manual installation.
(Since at some point qubes-task might end up in `qubes-repo-contrib`, check [here](https://qubes.3isec.org/tasks.html) if there is an
easier installation process than the one described below). 

The following is taken from the linked qubes-task documentation:

### Setting repository and verifying the keys
To test the water, we are making available a test repository, and a simple tool to access it.
The repository definition is:
```bash
[3isec-dom0-current]
name = 3isec Qubes Dom0 Repository (updates)
baseurl = https://qubes.3isec.org/rpm/r$releasever/current/dom0/fc32
skip_if_unavailable=False
enabled = 1
metadata_expire = 6h
gpgcheck = 1
gpgkey = file:///etc/pki/rpm-gpg/RPM-GPG-KEY-unman
```

Create a file in dom0 with this content at /etc/yum.repos.d/3isec-dom0.repo

All packages are signed with my Qubes OS Signing key.
You'll need to get this from a keyserver, or two, to make sure all is fine:
keyserver.ubuntu.com or pgp.mit.edu

You can also check the Qubes users mailing list or look on github.

Once you have copies of the key, check the fingerprint:
```bash
gpg -n --import --import-options import-show unman.pub
```
replacing unman.pub with the path to the key.
The output should look similar to this:
```bash
pub   rsa4096 2016-06-25 [SC]
      4B1F 400D F256 51B5 3C41  41B3 8B3F 30F9 C8C0 C2EF
uid           [ unknown] unman (Qubes OS signing key) 
sub   rsa4096 2016-06-27 [S] [expires: 2024-06-30]
sub   rsa4096 2016-06-25 [E]
```
In particular, check that the output from your command contains the fingerprint `4B1F 400D F256 51B5 3C41 41B3 8B3F 30F9 C8C0 C2EF`.

When you are happy, copy the key in to dom0:
```bash
qvm-run -p QUBE_WHERE_YOU_DOWNLOADED_KEY 'cat PATH_TO_KEY' > RPM-GPG-KEY-unman
sudo mv RPM-GPG-KEY-unman /etc/pki/rpm-gpg/
```
Add the key to the rpm keyring:
```bash
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-unman 
```

### Installing the tool
You can download a package with a basic tool [here](https://qubes.3isec.org/rpm/r4.1/current/dom0/fc32/3isec-qubes-task-manager-0.1-1.x86_64.rpm).
Download that package, check the signature, transfer it to dom0, and install in dom0.
Let's say you have downloaded that package to Downloads in disp999.
Open a terminal window in disp999, and check the signature:
```bash
cd Downloads
rpm -qi 3isec-qubes-task-manager-0.1-1.x86_64.rpm
```
On the Signature line you should see Key ID `fdd1b8244731b36c`. 
This is the signing sub key of my Qubes OS signing key - you can confirm this with
```bash
gpg --edit-key unman
```
To copy the file to dom0, open a terminal window in dom0 and run:
```bash
qvm-run -p disp999 'cat Downloads/3isec-qubes-task-manager-0.1-1.x86_64.rpm' > 3isec-qubes-task-manager-0.1-1.x86_64.rpm
```
Then install the package:
```bash
sudo dnf install ./3isec-qubes-task-manager-0.1-1.x86_64.rpm
```

### Running the tool
To run, open a terminal in dom0. There's a command line tool, `qubes-task`, and a primitive GUI, `qubes-task-gui`.
Use should be obvious. 


## Proxy/Tor qubes (optional)

You can optionally install (if not already) various proxy machines  commonly used in Qubes. 
None of those are required, as your identities might simply use the default `sys-net -> sys-firewall -> browserVM` network chain.

### Tor qubes
If you haven't done it when installing Qubes, open a dom0 terminal:
```bash
sudo qubes-dom0-update --enablerepo=qubes-templates-community qubes-template-whonix-gw-16 # The Tor gateway (with routerj)
sudo qubes-dom0-update --enablerepo=qubes-templates-community qubes-template-whonix-ws-16 # The Tor workstation (with browser)
```

### VPN qubes

VPN qubes should be installed with the `qubes-task` tool, which offers traditional 
`sys-vpn` (openVPN-based) and `mullvad-vpn` (Wireguard-based), both set up for 
easy selection and loading of VPN configurations (with a dedicated wizard).

With `qubes-task`, in a dom0 terminal:
```bash
qubes-task install sys-vpn
qubes-task install mullvad-vpn
```

This also has the advantage, when qubes-task is installed, to automatically update
those templates when changes are implemented and pushed in the upstream repository.

