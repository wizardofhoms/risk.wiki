
# Table of Contents

- [Table of Contents](#table-of-contents)
    - [Attaching devices to the vault](#attaching-devices-to-the-vault)
        - [Attaching](#attaching)
        - [Detaching](#detaching)
    - [Creating identities in Vault](#creating-identities-in-vault)
    - [Creating identities base infrastructure](#creating-identities-base-infrastructure)
    - [Daily usage](#daily-usage)
    - [Managing identity qubes](#managing-identity-qubes)
    - [Creating network qubes](#creating-network-qubes)
    - [Managing network qubes](#managing-network-qubes)

## Attaching devices to the vault

### Attaching
Before creating and using identities we must open our hush device in the vault.
Several ways of doing this exist.

If you know by advance the hush device dom0 notation, and that it will not change:
```
master@dom0 $ risk config set SDCARD_BLOCK sys-usb:sda1
master@dom0 $ risk hush attach
risk (*) Block sys-usb:sda1 has been attached to vault
```

If you want to attach a specific hush device (auto completed), not saved in the config:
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
```

## Creating identities base infrastructure

## Daily usage

## Managing identity qubes

## Creating network qubes

## Managing network qubes
