

## Summary

- [Creating identities in Vault](#creating-identities-in-vault)
- [Creating the identity base qubes](#creating-the-identity-base-qubes)
- [Daily usage](#daily-usage)
- [Managing identity qubes](#managing-identity-qubes)
- [Creating and deleting entire identities](#creating-and-deleting-entire-identities)

## Creating identities in Vault

The `risk` tool is able to create identities in the vault and the qubes they will use at once.
However, for the purpose of illustrating how to equip an existing vault identity, we first
show how to create an identity in the vault **from dom0 risk**, but without any of the qubes.

**Please make sure that you prepared and plugged the devices used for identity storage !
If you did not, first go through the [risk documentation](https://github.com/wizardofhoms/risks/wiki), and perform the required setup.**

Note that the following command is equivalent to its `risks` vault [counterpart](https://github.com/wizardofhoms/risks/wiki/Usage-Tutorial#creating-an-identity), but with
an added `--vault-only` flag to skip creation of identity qubes. The following will create:
- An identity `PrimeWizard` in the vault.
- Using the GPG mail recipient `primewizard@proton.me`
- No expiration date of the GPG subkeys.
```bash
master@dom0 $ risk identity create PrimeWizard --mail proton.me --vault-only
identity  .  Creating identity in vault
... spawns at terminal in VAULT_VM with the identity generation process ...
identity  .  Skipping infrastructure setup
identity (*) Successfully created identity PrimeWizard 
```

Now that we have an identity, we can use some shortcut commands to identity usage in vault:
```bash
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
```bash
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
```bash
master@dom0 $ risk identity nake PrimeWizard
risk [W] Stopping machines of identity PrimeWizard
risk  .  Removing identity bookmarks from split-backend

risk [W] Deleting identity VMs
risk  .  Deleting VM PrimeWizard-web
risk  .  Deleting VM PrimeWizard-gw
```

Here are other examples of commands to equip an existing identity, that you can try without risk. 
Note that some options are common with the `risk identity create` command, shown further below.
```bash
risk identity equip --prefix PM --label red     # all qubes will be red and named 'PM-vpn', 'PM-tor', etc.
risk identity equip --no-gw                     # Don't create a TOR gateway qube.
risk identity equip --clone-gw-from sys-whonix  # Clone sys-whonix and use it as the identity Tor gateway.
```

## Daily usage

The most practical and simple workflow for everything from starting, 
using and stopping an identity, and finally closing devices is this:
```bash
# Attach the hush device to the vault qube.
risk hush attach
# Open the identity GPG keyring and its builtin tombs (SSH/Pass,etc)
risk identity start PrimeWizard

# ...
# Use primewizard either through its VMs, vault stuff, etc...
# ...

# Done with primewizard work, shutdowns all running qubes 
# belonging to the identity, closes the identity in vault.
risk identity stop

# Cryptsetup-closes and unmounts the hush device from the vault qube.
risk hush detach
```

## Managing identity qubes

The `risk qube` command allows users to either:
- Add qubes to the identity, that is tagging them with the identity, 
  assigning them the identity netvm if needed, and with various flag options.
- Delete qubes belonging to this identity.
- Update any qube with their Salt formulas.
- Enabling/disabling qubes belonging to the user for autostart when `risk identity start`.
- Possibly various other things.

```bash
master@dom0 $ risk qube add identity-dev --enable
risk  .  Qube is networked. Updating its network VM
risk  .  Setting network VM to PrimeWizard-gw
risk  .  Enabling VM identity-dev to autostart
risk (*) Successfully set VM identity-dev as belonging to identity PrimeWizard
```

Or we can first add a qube (tag it with identity and change its NetVM if needed),
and enable it for autostart in a separate command:
```bash
master@dom0 $ risk qube add identity-dev 
risk  .  Qube is networked. Updating its network VM
risk  .  Setting network VM to PrimeWizard-gw
risk (*) Successfully set qube identity-dev as belonging to identity PrimeWizard

master@dom0 $ risk qube enable identity-dev 
risk  .  Enabling VM identity-dev to autostart
```

Finally, we can disable a qube from autostarting when the identity is started, or delete the qube altogether.
```bash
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
```bash
qvm-prefs identity-dev netvm None
qvm-tags identity-dev del PrimeWizard
```

## Creating and deleting entire identities

We have seen how to:
1.) Create an identity in the vault qube, with its GPG/SSH/pass credentials and related stores.
2.) Create some qubes to be used by this identity, like browsers and TOR gateways.
3.) Add some existing qubes to this set of identity qubes (by tagging/changing their netvm)

The steps 1) and 2) can be condensed into a single command:
```bash
master@dom0 $ risk identity create Witcher
```
Exploring the command (with `--help` or with completions), you will see that:
- The command accepts all positional arguments and flags of the `risks identity create` command in vault.
- It also accepts all flags of the `risk identity equip` command, that you've seen above.

Use the identity as you wish.

You can then delete the identity in the vault, and all its associated qubes with a single command:
```bash
master@dom0 $ risk identity delete Witcher
master@dom0 $ risk identity delete Witcher --backup  # Also delete the backup in vault if it exists.
```

