
Run the `risk` CLI tool once:
```
master@dom0 $ risk
risk  .  Creating RISK directory in /home/user/.risk
risk  .  Writing default configuration file to /home/user/.risk/config.ini
```

At the root `~/.risk/`, the `config.ini` file stores all options with `risk config` commands.
At this point you should have read the [software setup](./Software-Setup) page for various configurations,
which also serves as a small intro to the tool. 

# Table of Contents

- [Table of Contents](#table-of-contents)
    - [Attaching devices to the vault](#attaching-devices-to-the-vault)
        - [Attaching](#attaching)
        - [Detaching](#detaching)
    - [Creating identities in Vault](#creating-identities-in-vault)
    - [Creating the identity base qubes](#creating-the-identity-base-qubes)
    - [Daily usage](#daily-usage)
    - [Managing identity qubes](#managing-identity-qubes)
    - [Creating and deleting entire identities](#creating-and-deleting-entire-identities)
    - [Creating network qubes](#creating-network-qubes)
    - [Managing network qubes](#managing-network-qubes)

## Attaching devices to the vault

### Attaching
Before creating and using identities we open our hush device in the vault.
Several ways of doing this exist.

If you know by advance the hush device dom0 notation, and that it will not change
(eg. if you have a device permanently inserted in the computer) you can preset it
and use the command without any further argument.
```
master@dom0 $ risk config set SDCARD_BLOCK sys-usb:sda1
master@dom0 $ risk hush attach
risk (*) Block sys-usb:sda1 has been attached to vault
```
If you want to attach a specific hush device (auto completed), not used by the config:
```
master@dom0 $ risk hush attach sys-usb:sda1 vault       # 'vault' is the name of the vault qube
risk (*) Block sys-usb:sda1 has been attached to vault
```

If you want to directly attach and mount (unlock) the device at once, you can
either set the `AUTO_MOUNT_HUSH` option to `true`, or use the `-m/--mount` flag:
```
# Without automount 
master@dom0 $ risk hush attach -m
risk (*) Block sys-usb:sdb has been attached to vault-demo
risk  .  Mounting hush device

# With automount
master@dom0 $ risk config set AUTO_MOUNT_HUSH true
master@dom0 $ risk hush attach
...
```
Similar commands exist for backup devices;
```
master@dom0 $ risk backup attach
master@dom0 $ risk backup attach sys-usb:sdb1 vault
master@dom0 $ risk backup detach
master@dom0 $ risk backup detach sys-usb:sdb1
```

### Detaching
Once you do not need access to the hush device anymore, you can issue:
```
master@dom0 $ risk hush detach
risk  .  Unmounting hush device before detaching
risk (*) Block sys-usb:sdb has been detached from vault-demo
```
Or with arguments (auto completed with attached devices):
```
master@dom0 $ risk hush detach sys-usb:sda1 vault
...
```

The commands above will fail if an identity is opened. If one is not, the hush device will 
automatically be unmounted/closed from the vault, showing you progress in a spawned terminal.
For the `backup` commands, if the backup is attached and an identity has its backup directory
unlocked, it will be closed and unmounted.


## Creating identities in Vault

The `risk` tool is able to create identities in the vault and the qubes they will use at once.
However, for the purpose of illustrating how to equip an existing vault identity, we first
show how to create an identity in the vault **from dom0 risk**, but without any of the qubes.

Note that the following command is equivalent to its `risks` vault [counterpart](https://github.com/wizardofhoms/risks/wiki/Usage-Tutorial#creating-an-identity), but with
an added `--vault-only` flag to skip creation of identity qubes. The following will create:
- An identity `PrimeWizard` in the vault.
- Using the GPG mail recipient `primewizard@proton.me`
- No expiration date of the GPG subkeys.
```
master@dom0 $ risk identity create PrimeWizard --mail proton.me --vault-only
identity  .  Creating identity in vault
... spawns at terminal in VAULT_VM with the identity generation process ...
identity  .  Skipping infrastructure setup
identity (*) Successfully created identity PrimeWizard 
```

Now that we have an identity, we can use some shortcut commands to identity usage in vault:
```
master@dom0 $ risk identity open PrimeWizard
risk  .  Opening identity PrimeWizard
... Spawns a terminal in vault to open identity ...
risk  .  Identity PrimeWizard is active

master@dom0 $ risk identity close
risk  .  Closing identity PrimeWizard
... Spawns a terminal in vault to close identity ...
risk  .  Identity PrimeWizard is closed
...
```
Other `identity` subcommands are geared toward the identity qubes and dom0 settings.
<!-- TODO: Update should disappear if vault subcommand is shelled out. -->
(In the future, commands having only an influence on vault will probably be entirely shelled-out)


## Creating the identity base qubes 

Run `identity equip <identity>` to create some base qubes to be used when this identity is unlocked:
```
master@dom0 $ risk identity equip PrimeWizard
risk  .  Creating qubes for identity PrimeWizard

 network [W] Global identity qubes settings
 network  .  VM prefix:    PrimeWizard
 network  .  Label:        orange

 network [W] Creating network VMs
 network  .  New TOR gateway qube
 network  .  Name:      PrimeWizard-gw
 network  .  Netvm:     sys-net
 network  .  Template:  whonix-gw-16

     web [W] Creating browsing VMs
     web  .  New browser VM
     web  .  Name:       PrimeWizard-web
     web  .  Netvm:      PrimeWizard-gw
     web  .  Template:   whonix-ws-16

     web (*) Successfully initialized infrastructure for identity PrimeWizard
```

The command above will create some qubes only if their required settings are 
either set in the configuration file, or if they are provided as command flags:
- All qubes created for this identity will be of orange color (until further change).
- All qubes created will be prefixed with `PrimeWizard`, eg. `PrimeWizard-vpn`.
- We created a new and dedicated Tor gateway, used by all machines of the identity (until further change).
- We also created an AppVM marked template for dispVMs, based on the default `WHONIX_WS_TEMPLATE` setting.

We can also very quickly delete all these qubes and their related settings for the identity:
```
master@dom0 $ risk identity nake PrimeWizard
risk [W] Stopping machines of identity PrimeWizard
risk  .  Removing identity bookmarks from split-backend

risk [W] Deleting identity VMs
risk  .  Deleting VM PrimeWizard-web
risk  .  Deleting VM PrimeWizard-gw
```

Here are other examples of commands to equip an existing identity, that you can try without risk. 
Note that some options are common with the `risk identity create` command, shown further below.
```
risk identity equip --prefix PM --label red     # all qubes will be red and named 'PM-vpn', 'PM-tor', etc.
risk identity equip --no-gw                     # Don't create a TOR gateway qube.
risk identity equip --clone-gw-from sys-whonix  # Clone sys-whonix and use it as the identity Tor gateway.
```

## Daily usage

The most practical and simple workflow for everything from starting, 
using and to stopping an identity and closing devices is this:
```
risk hush attach
risk identity start PrimeWizard
... Use primewizard either through its VMs, vault stuff, etc...
risk identity stop
... Shutdowns all running qubes of the identity, closes the identity in vault ...
risk hush detach
... Unmounts the hush device ...
```

## Managing identity qubes

The `risk qube` command allows users to either:
- Add qubes to the identity, that is tagging them with the identity, 
  assigning them the identity netvm if needed, and with various flag options.
- Delete qubes belonging to this identity.
- Update any qube with their Salt formulas.
- Enabling/disabling qubes belonging to the user for autostart when `risk identity start`.
- Possibly various other things.

```
master@dom0 $ risk qube add identity-dev --enable
risk  .  Qube is networked. Updating its network VM
risk  .  Setting network VM to PrimeWizard-gw
risk  .  Enabling VM identity-dev to autostart
risk (*) Successfully set VM identity-dev as belonging to identity PrimeWizard
```

Or we can first add a qube (tag it with identity and change its NetVM if needed),
and enable it for autostart in a separate command:
```
master@dom0 $ risk qube add identity-dev 
risk  .  Qube is networked. Updating its network VM
risk  .  Setting network VM to PrimeWizard-gw
risk (*) Successfully set qube identity-dev as belonging to identity PrimeWizard

master@dom0 $ risk qube enable identity-dev 
risk  .  Enabling VM identity-dev to autostart
```

Finally, we can disable a qube from autostarting when the identity is started, or delete the qube altogether.
```
master@dom0 $ risk qube disable identity-dev 
risk  .  Disabling VM identity-dev 

master@dom0 $ risk qube delete identity-dev 
risk  .  Deleting qube identity-dev
This will completely remove the selected VM(s)...
  identity-dev
Are you sure? [y/N] y
risk  .  Deleted qube identity-dev
```

> Note that it's not possible to simply "unmark this qube" (keep it, but without belonging to an identity), as
> some qubes added to an identity might have had a different netVM in the past, which we don't know anymore.
> You can achieve the following action like this:
```
qvm-prefs identity-dev netvm None
qvm-tags identity-dev del PrimeWizard
```

## Creating and deleting entire identities

We have seen how to:
1) Create an identity in the vault qube, with its GPG/SSH/pass credentials and related stores.
2) Create some qubes to be used by this identity, such as browsers and TOR gateways.
3) Add some existing qubes to this set of identity qubes (by tagging/changing their netvm)

The steps 1) and 2) can be condensed into a single command:
```
master@dom0 $ risk identity create Witcher
```
Exploring the command (with `--help` or with completions), you will see that:
- The command accepts all positional arguments and flags of the `risks identity create` command in vault.
- In addition, it accepts all flags of the `risk identity equip` command, that you've seen above.

Use the identity as you wish.

You can then delete the identity in the vault, and all its associated qubes with a single command:
```
master@dom0 $ risk identity delete Witcher
master@dom0 $ risk identity delete Witcher --backup  # Also delete the backup in vault if it exists.
```

## Creating network qubes


## Managing network qubes


