
## Running applications & commands 

The `risk` CLI offers a simple command to run arbitrary commands on qubes.
The latter does not use the `--pass-io` option, to prevent any useless (and/or)
dangerous misuse of the command (like if used for starting a browser).
```bash
master@dom0 $ risk use <target-vm> command arg --option
```

## Updating qubes

The tool also offers two commands for updating and upgrading qubes.

### Simple updates

Updates use the salt infrastructure under the hood, for clean updating.
Also, you can specify multiple qubes to update, and `risk` will automatically
run updates on their template.

The completion script includes several keywords for updating known features,
such as the Tor Browser.

```bash
# Update several Qubes at once.
# The last 'pw-web' argument is not a TemplateVM, so its template will be used.
master@dom0 $ risk qube update fedora-36-minimal debian-11-minimal pw-web
risk  .  Updating following VMs:
risk  .  fedora-37-minimal
risk  .  debian-11-minimal 
risk  .  whonix-ws-16
risks (*) Done updating

# Update the Tor browser in either the identity browser VM template,
# or in the globally configured Whonix workstation.
master@dom0 $ risk qube update torbrowser
risk  [W] Updating Tor browser in whonix-ws-16
risks (*) Done updating

# Update the caching update proxy (setup with qubes-task) and dom0
master@dom0 $ risk qube update cacher dom0
risk  .  Updating following VMs:
risk  .  template-cacher
risk  .  Updating dom0
```

### Distribution upgrades

A similar command is available for running distribution upgrades.
Currently, only Fedora and Debian-based qubes support this command.
```bash
# Upgrade a Debian machine
master@dom0 $ risk qube dist-upgrade pw-vpn bookworm
risk  .  Trying to upgrade debian-vpn (template for pw-vpn)
risk  [W] You might be prompted for confirmations to import repo keys:
risk  [W] Please attend the upgrade process.
risk  .  Changing repository source names
risk  .  Starting repository update & upgrade
risk  .  Starting dist upgrade
risk  .  Done upgrading.

# Update a Fedora machine
master@dom0 $ risk qube dist-upgrade Fedora-dev 38
risk  .  Trying to upgrade template-fedora-dev (template for Fedora-dev)
risk  [W] You might be prompted for confirmations to import repo keys:
risk  [W] Please attend the upgrade process.
risk  .  Cleaning package cache
risk  .  Starting dist upgrade
risk  .  Trimming disk
risk  .  Done upgrading.

```
