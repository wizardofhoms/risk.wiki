
Upon first use of the tool, run `risk` CLI once:
```bash
master@dom0 $ risk
risk  .  Creating RISK directory in /home/user/.risk
risk  .  Writing default configuration file to /home/user/.risk/config.ini
```

At the root `~/.risk/`, the `config.ini` file stores all options with `risk config` commands.
At this point you should have read the [software setup](./Software-Setup) page for various configurations,
which also serves as a small intro to the tool. 


## Attaching
Before creating and using identities we open our hush device in the vault.
Several ways of doing this exist.

If you know by advance the hush device dom0 notation, and that it will not change
(eg. if you have a device permanently inserted in the computer) you can preset it
and use the command without any further argument.
```bash
master@dom0 $ risk config set SDCARD_BLOCK sys-usb:sda1
master@dom0 $ risk hush attach
risk (*) Block sys-usb:sda1 has been attached to vault
```
If you want to attach a specific hush device (auto completed), not used by the config:
```bash
master@dom0 $ risk hush attach sys-usb:sda1 vault       # 'vault' is the name of the vault qube
risk (*) Block sys-usb:sda1 has been attached to vault
```

If you want to directly attach and mount (unlock) the device at once, you can
either set the `AUTO_MOUNT_HUSH` option to `true`, or use the `-m/--mount` flag:
```bash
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
```bash
master@dom0 $ risk backup attach
master@dom0 $ risk backup attach sys-usb:sdb1 vault
master@dom0 $ risk backup detach
master@dom0 $ risk backup detach sys-usb:sdb1
```

## Detaching
Once you do not need access to the hush device anymore, you can issue:
```bash
master@dom0 $ risk hush detach
risk  .  Unmounting hush device before detaching
risk (*) Block sys-usb:sdb has been detached from vault-demo
```
Or with arguments (auto completed with attached devices):
```bash
master@dom0 $ risk hush detach sys-usb:sda1 vault
...
```

The commands above will fail if an identity is opened. If one is not, the hush device will 
automatically be unmounted/closed from the vault, showing you progress in a spawned terminal.
For the `backup` commands, if the backup is attached and an identity has its backup directory
unlocked, it will be closed and unmounted.


