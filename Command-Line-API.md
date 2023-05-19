
## Risk
`risk` - RISKS Dom0 management application
```
  hush       Manage the hush partition attach/detach from qubes
  backup     Manage backup devices attach/detach from qubes
  identity   Create, manage and use identities and/or use their machines
  slam       Close identity, infrastructure and detach hush/backup at once
  vpn        Create, configure, manage and use VPN gateways for an identity.
  qube       Manage qubes (identity settings, update/enable/disable, etc)
  use        Execute a command in a VM belong to an identity.
  url        Browse, bookmark, verify and manage URLS/links
  config     Manage the risk global configuration
  help       Show help about a command
```

## Hush
`risk hush` - Manage the hush partition attach/detach from qubes
```
  attach   Attach the hush device to a qube. Accepts optional args to override default hush/vault
  detach   Detach the hush device from its current qube, making sure it's not in a read-write state
```

## Backup
`risk backup` - Manage backup devices attach/detach from qubes
```
  attach   Attach a backup device to a qube. Accepts optional args to override default backup/vault
  detach   Detach the backup device from its current qube, making sure it's not in a read-write state
```

## Config
`risk config` - Manage the risk global configuration
```
  set     Set a configuration variable to a value
  get     Print the value of a configuration variable
  unset   Delete the value of a configuration variable
  list    List all configuration variables
```

## Identity
`risk identity` - Create, manage and use identities and/or use their machines
```
  create   Creates associated VMs for an identity (joe-gw, joe-vpn, joe-msg, joe-web)
  equip    Creates the infrastructure for an already exiting identity.
  delete   Destroys an identity and all its associated machines and data
  nake     Delete the VMs belonging to an identity, but not the identity in the vault.
  open     Simply open the identity store in the vault
  close    Simply close the identity store in the vault
  start    Start the identity in the vault and all of its enabled VMs
  stop     Stops all machines belonging to an identity, and close its vault if active.
```

## Qube
`risk qube` - Manage qubes (identity settings, update/enable/disable, etc)
```
  add           Tag an existing VM as belonging to the active identity, and change its netVM if one is already set
  delete        Delete a VM belonging to the current identity
  enable        Enable an identity VM to autostart
  disable       Disable an identity VM to autostart
  dist-upgrade  Upgrade the distribution of a Qube template
  update        Update one or more VM templates, by name patterns or filters
  list          Show all qubes belonging to the active identity
```

## VPN
`risk vpn` - Create, configure, manage and use VPN gateways for an identity.
```
  create    Create VPN gateway from a template, or by cloning an existing one.
  setup     Manage, import network configurations and run associated setup wizards
  start     Start a VPN gateway in the background
  stop      Stop a VPN gateway
  enable    Automatically start a VPN gateway when starting the identity.
  disable   Do not autostart this VM when the identity is started
  delete    Delete a VPN gateway
```

## URL
`risk url` - Browse, bookmark, verify and manage URLS/links
```
  open       Open a target URL into a target VM, or bookmarks with no arguments.
  bookmark   Add an onion to the user/system bookmarks without verifying it.
```

## Use
`risk use` - Execute a command in a VM belong to an identity.
```
Usage:
  risk use VM [...]
  risk use --help | -h

Options:
  --help, -h
    Show this help

Arguments:
  VM
    VM in which to execute the command

The target VM does not mandatorily need to belong to the active identity, if there is one.
If it does not belongs to another non-active identity, risk will take care of:
  - Closing the active identity in the vault
  - Opening the new one
After this, the target VM is launched with the command arguments.
```

## Slam
`risk slam` - Close identity, infrastructure and detach hush/backup at once

