
Now that all components and templates are installed, we can now set up our `risk` configuration.
This setup has several goals:
- Tell `risk` which templates and qubes should be used by commands.
- Tell `risk` which devices we should use as vaults and backup mediums by default.
- Set up various other things such as terminal and shells to use for commands.

This way, users can make use either of builtin/standard qubes/templates for identities, or custom ones.

Upon first use of the tool, run `risk` CLI once:
```bash
master@dom0 $ risk
risk  .  Creating RISK directory in /home/user/.risk
risk  .  Writing default configuration file to /home/user/.risk/config.ini
```

Most of the setup steps below are performed with the `risk config` command.
The configuration file is created the first time `risk` is ran, and is located in `~/.risk/config.ini`.
You can either edit it in place, or use the `config` command to query and change it.


## General Dom0 Setup

We first deal with settings related to terminal emulators and shells to use in dom0 and qubes commands:
```bash
# Dom0
risk config set DOM0_SHELL zsh          # Default: bash
risk config set DOM0_TERMINAL alacritty # Default: xterm

# Other qubes
risk config set VM_SHELL zsh            # Default: bash
risk config set VM_TERMINAL alacritty   # Default: xterm
```

## Vault & devices Setup (RISK config)

We have a working [vault installation](https://github.com/wizardofhoms/risks/wiki/Installation) by now, with at least a dedicated hush device, and optionally a backup device.
The following section is used to tell `risk` which devices/partitions should be used when running commands such as
`risk hush attach/detach` or `risk backup attach/detach`, as well as other related settings.

We first set the name our vault VM (assuming its name is `vault` here):
```bash
risk config set VAULT_VM vault
```

In dom0, the device notation is `<qube-name>:<partition>`, for example `sys-usb:sda1`, which says that 
a device named `sda` (and its first partition, `sda1`) is currently attached to the `sys-usb` qube. 

For the following example, we assume that:
- The [hush device encrypted partition](https://github.com/wizardofhoms/risks/wiki/Components-And-Roles#sdcard-and-keys) is `sys-usb:sda1`.
- The backup device is `sys-usb:sdb1`.

We first set those values as our defaults:
```bash
risk config set SDCARD_BLOCK sys-usb:sda1
risk config set BACKUP_BLOCK sys-usb:sdb1
```
This way, running `risk hush attach` without arguments will automatically attempt to mount `sys-usb:sda1` to the vault VM.

The last setting we configure is `AUTO_MOUNT_HUSH`. If `True`, `true` or `yes`, when using `risk hush attach`,
the CLI will automatically run `risks hush mount` in the vault VM, spawning a terminal for you to enter
the hush device password.
```bash
risk config set AUTO_MOUNT_HUSH true
```

## Qubes Setup (RISK config) 

We can now take care of the settings related to the qubes used by our identities at large.
Those include the templates from which create new qubes, browser qubes, gateways, etc.

### Gateways

First setting the Tor gateways and workstations:
```bash
# Templates
risk config set WHONIX_WS_TEMPLATE whonix-ws-16         # Workstation, with browsers.
risk config set WHONIX_GW_TEMPLATE whonix-gw-16         # Gateway, with routers.

# AppVMs (used when cloning instead of creating from template)
risk config set WHONIX_WS anon-whonix
```

If using VPN qubes, we can also set the following values:
```bash
risk config set VPN_TEMPLATE template-mullvad                       # This is a qubes-task template
risk config set VPN_VM mullvad                                      # When cloning VPN from an existing AppVM
risk config set DEFAULT_VPN_CONF /rw/config/vpn/vpn-client.conf     # qubes-task VPN config path is this one.
```

Overriding these values is possible when using some `risk` commands, as will be shown later.

### Browsers

The same types of settings apply to our browsing VMs, including the `split-browser` backend,
which is needed by the `risk url` (bookmark management commands) and related functionality.
```bash
risk get SPLIT_BROWSER
risk get SPLIT_BROWSER_TEMPLATE
```
The `risks` CLI behaves as follows when creating identities:
1) **Neither `SPLIT_BROWSER_TEMPLATE` nor `SPLIT_BROWSER` values are set**: When creating an identity, no split-browser 
 backend will be created or cloned, and all further usage of the identity will not use split-browser functionality.
2) **Only `SPLIT_BROWSER_TEMPLATE` is set**: When creating the identity, `risks` will create a split-backend from this
 template, and will set the `SPLIT_BROWSER` config value, so that subsequent identities also use this backend.
3) **Only `SPLIT_BROWSER` is set**: When creating the identity, no new split-backend will be created, and this one
 will be used instead.

Accordingly, you might have an existing and working split-browser AppVM, ideally one that is dedicated
only to identities managed by `risks` (the bookmarks file will be regularly written/removed to/from the vault).
```bash
# Split-browser backend
risk config set SPLIT_BROWSER split-backend
```

Alternatively, if you followed the [split-browser install instructions](./Installation#split-browser), you should have a template 
set up for split-browser clients/backends. Supposing the template for the backend is named `template-split-backend`:
```bash
risk config set SPLIT_BROWSER_TEMPLATE template-split-backend
```

