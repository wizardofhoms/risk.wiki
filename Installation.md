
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

## Split-browser

## Qubes-task (optional)

## Proxy/Tor qubes (optional)


# Software setup

## General Dom0 Setup

## Vault & devices Setup (RISK config)

## Qubes Setup (RISK config) 
