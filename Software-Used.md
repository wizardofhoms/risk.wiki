
| TOOL          | FEATURES                                                        | Required |
| ------------- | --------------------------------------------------------------- | -------- |
| qubes         | The risk program uses many core qubes functions and commands    | Yes      |
| risks         | The risks program used in the vault qube                        | Yes      |
| split-browser | A qube package to use browsing qubes in a split-style           | Yes      |
| risk          | A single CLI to automate and simplify the workflow              | Yes      |
| qubes-task    | A dom0 package with various pre-set qubes to install and use    | No       |
| whonix qubes  | Whonix workstations and gateway qubes for anonymous networking  | No       |
| VPN qubes     | VPN qubes to be used as parts of an identity network chain      | No       |


# Required Software

## Qubes

[Qubes](https://www.qubes-os.org) is the operating system for which the `risk` CLI tool is made.
You should have a working Qubes installation, with network access.

## Risks (vault)

The [risks](https://github.com/wizardofhoms/risks) CLI is a tool used to manage various identities, the devices storing them, 
and other settings in a dedicated, non-networked qube. See [here](https://github.com/wizardofhoms/risks/wiki/Installation) for installation.
It is strongly advised to first get a grasp of the concepts, workflow and usage of the
`risks` CLI, since it's at the core of the identity system.

## Split-browser

Each identity will likely be used to browse the web at some point. In order to provide
maximum segregation and security to browser VMs, the `qubes-app-split-browser` packages
are used to spawn browsing qubes from a backend, non-networked qube.

When opening an identity for usage, the backend will set its disposable VM to the identity's
disposable browser VM, and will also load the identity's bookmarks, if any exist. Accordingly,
all actions available through `split-browser` will only have an effect on the identity being used.

See [here](https://github.com/rustybird/qubes-app-split-browser#installation) for installation instructions. Using the `qubes-repo-contrib` packages/method is advised.


# Optional Software

## Qubes-task

The [qubes-task](https://qubes.3isec.org/tasks.html) package (developped and maintained by [unman](https://github.com/unman)) provides various pre-set qubes
to be installed for various tasks (cached updates, gpg backends, pre-set VPNs, mailing, etc). 

Some of the features of the `risk` dom0 CLI (`risk vpn` commands, for instance) heavily rely
on qubes-task `sys-vpn`-like qubes, since those are equiped with various scripts to easily
"pick, load and use" VPN configurations. 

This package is optional, since you might not want to use any VPN VMs, or that you'd like
to use your own qubes for that matter. VPN usage and setup through `risk` will be shown later.

## Whonix Qubes 

Should users of `risk` want an anonymous mean of browsing the web, whonix workstations can be
easily installed in Qubes. Those VMs are not required either, as users might prefer to use
a clearnet browser for their identity browsing needs. See later in the documentation for setup.

## VPN Qubes

Related to the [qubes-task](#qubes-task) section above. Some users might need elaborate network chains
with several VPNs/Tor gateways, while ensuring that two identities' chains never overlap.
This is one of `risk`'s aims.
