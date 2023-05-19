
## Creating network qubes

When identities need to use their own custom network chains, `risk` can help creating and managing them.
If you have some VPN-configured qubes (TemplateVMs or AppVMs), the tool can make use of them for creating
new ones, dedicated to a given identity.

See the [install documentation](./Installation#qubes-task-optional) for installing VPNs with `qubes-task`, and/or the
[setup page](./Software-Setup#gateways) for configuring which VMs to use as templates for gateway creation.
Setting up VPN using qubes-task will enable the use of the `risk vpn setup` 
command, which relies on `sys-vpn` specific scripts to be present in the qube.

### Creating a new VPN
There are various ways to create a new VPN gateway from scratch with `risk`.
Some methods will perform VPN configuration fetching (in other VMs) and setup,
with or without cloning from an existing AppVM, or using a template, etc.

Below are various alternatives, with explanations:
```bash
# Create a VPN from the configured VPN template, with a custom name but without any 
# additional setup. The netvm of this gateway is the default one for the identity, 
# or if not existing the global default one.
master@dom0 $ risk vpn create simple 
risk [W] Starting VPN qube creation
risk  .  New VPN qube
risk  .  Name:        pw-simple-vpn 
risk  .  Netvm:       pw-tor 
risk  .  Template:    t-ks-vpn 

risk  .  Done creating VPN gateway pw-simple-vpn

# Create a VPN with a fully default-generated name, overriding its netVM and label.
master@dom0 $ risk vpn create --label blue --netvm sys-firewall
risk [W] Starting VPN qube creation
risk  .  New VPN qube
risk  .  Name:        pw-vpn-1 
risk  .  Netvm:       sys-firewall 
risk  .  Template:    t-ks-vpn 

risk  .  Done creating VPN gateway pw-vpn-1

# Configure the default VPN AppVM to use for cloning new ones, 
# and create a VPN  by cloning it, with a custom name.
master@dom0 $ risk config set VPN_VM vpn
master@dom0 $ risk vpn create cloned-qube --clone
risk [W] Starting VPN qube creation
risk  .  New VPN qube
risk  .  Name:           pw-cloned-qube-vpn 
risk  .  Netvm:          pw-tor
risk  .  Cloned from:    vpn 

risk  .  Done creating VPN gateway pw-cloned-qube-vpn
```

### Individual VPN setup

Until now, we have simply created VPN qubes without performing any VPN-related configuration
steps, like fetching VPN config files from another VM and loading them onto the gateway qube.

This setup is possible provided that you have VPN qubes installed with [qubes-task](./Installation#qubes-task-optional).
As well, this setup can also be made at VPN-creation time, (using `risk vpn create`),
because both commands share the same set of related setup flags.

Below are a few alternative ways to perform setup on an existing VPN qube:
```bash
# Setup the VPN qube as the default NetVM for all subsequently created qubes.
master@dom0 $ risk vpn setup pw-simple-vpn --set-default
risk  .  Setting 'pw-simple-vpn' as default NetVM for all client machines

# Choose a VPN configuration already present in the qube 
# and set it as the default VPN configuration to use. 
# This will start a few dialong prompts and ultimately 
# a file explorer in the VPN qube, for picking the config.
master@dom0 $ risk vpn setup pw-simple-vpn --choose 
...

# If you downloaded a VPN configuration file (or zip file containing multiple
# configurations) in another VM, you can directly import them and choose one.
# If the file is a zip archive, you will be automatically prompted to choose
# one of the files in it.
master@dom0 $ risk vpn setup pw-simple-vpn --config-in disp4944
risk  .  Copying file directly to the VPN client config path
risk  .  Done transfering VPN client configuration to VM
```

### Adding a existing VPN to the network chain

Likewise, you can add an existing VPN/gateway qube to the list of identity gateways,
while optionally performing some of the steps/actions outlined above. This command
might prompt you to confirm your actions if the target qube already belongs to another
identity, or if its network VM itself belongs to another identity.
```bash
master@dom0 $ risk vpn add existing-vpn 
risk  .  Qube is networked, updating its network VM.
risk  .  Setting network VM to pw-tor
risk (*) Successfully added lightsail-frankfurt as identity gateway

# Additional config steps can be simultaneously performed
master@dom0 $ risk vpn add existing-vpn --config-in disp1923 --enable
...
```

The default `risk qube add` command also works if the argument qube provides network:
it will be treated as a gateway, and internally, the command will execute `vpn add`.
```bash
master@dom0 $ risk qube add existing-vpn 
risk  .  VM 'existing-vpn' provides network: treating it as a gateway qube.
...
```


## Managing network qubes

Like other identity qubes, gateways can be managed and deleted with `risk`.
Note that for all of these commands, the identity owning the target qubes must be active.

### Enabling/disabling VPNs

To enable (for autostart) or disable a gateway qube, you can use either of those commands:
```bash
# Enable a gateway qube
risk vpn enable pw-vpn
risk qube enable pw-vpn

# Disable them
risk vpn disable pw-vpn
risk qube disable pw-vpn
```

### Removing & Deleting identity gateways 

The commands to delete an identity gateway are as follows.
They are equivalent, as `risk` checks if the target is a gateway.
```bash
master@dom0 $ risk vpn delete pw-vpn
risk  .  Deleting gateway VM pw-vpn
risk  .  Deleted pw-vpn

# ... Alternatively:
master@dom0 $ risk qube delete pw-vpn
```
These commands will fail if either the qube provides network to other 
qubes, or if the gateway does not belong to the active identity.
Also, if the qube was the default identity gateway, it's replaced 
by the configured Tor gateway qube.
