
## Managing Browser qubes

Currently, management of browsing clients is quite restrained:
When creating/equiping an identity, a default browser qube is created
for this identity (a dispVM template), using `whonix-ws-16` as the default
template (unless you modify this value in the configuration file).

### Swapping browser qubes
Further on, no commands in `risk` currently enable you to explicitely create 
new browsing qubes. Therefore, if you want to swap your default browser qube
with another, you should proceed as follows:

1. Create and setup the browsing qube you want, however you need it.
2. Use `risk qube add <qube-name>` command to mark this qube as belonging 
   to an identity (which must be active when invoking this command).
3. In the `vault` (still with the identity active), run `risk kv set BROWSER_QUBE <qube-name>`.

Your qube is ready to be used as the browsing qube, in a fashion described in the next section.

### Unsetting browser qubes
If you wish not to use any qube for identity-specific web browsing, 
simply run in the vault qube (with your identity active):
```bash
user@vault $ risks kv unset BROWSER_QUBE
```
This way, none of the workflows relative to this identity 
will interact with the split-backend qube and bookmarks file.


## Split-browser & identity bookmarks

The `risk` tool has chosen to mandatorily rely on `qubes-split-browser`, because it is a lightweight
solution for more segregated and secure web browsing. In addition, it offers basic but sufficient
bookmark management out-of-the-box.

`risk` pushes the management of bookmarks a little further:
- Each identity has its own set of bookmarks (a file stored in a tomb).
- When an identity is started (from dom0 `risk identity open <identity>`),
  its bookmarks are copied onto the split-browser backend, and the latter's
  disposable VM (browser client) is changed to that of the identity's browser
  qube (as described in the previous section).
- When closing the identity, the bookmarks are copied back into the vault tomb,
  and the split-backend disposable qube reset to none.

The CLI offers a few other commands to manage and use identity bookmarks, shown below.

### Adding bookmarks
The command to add bookmarks is the following:
```bash
master@dom0 $ risk url bookmark [url] [title]
```
The command above can be used to quickly add a new bookmark from anywhere in qubes:
- If no `[url]` argument is passed, a zenity prompt allowing to enter one will be spawned
  in the qube of the currently focused window (also works in dom0, if zenity is installed).
- If an `[url]` argument is given (and optionally a second argument: a quoted title), the
  bookmark will used as is.

The target URL bookmark will be added directly to the active identity's bookmarks file in
the vault, in `qubes-split-browser`-compliant format.

### Browsing bookmarks
Similarly, `risk` gives a command for selecting and browsing bookmarked URLS:
```bash
master@dom0 $ risk url open [url]
```
- If no `[url]` argument is given, the bookmarks dmenu of the split-browser backend is opened
  for the user to select one of them, else if an argument is given, it is used as the target.
- If the command is used (let's say, bound to a global -dom0- shortcut), while the current
  focused window belongs to a browsing qube, the URL is opened with the "system browser"
  of this qube, else it's opened by spawning a new `split-browser` disposable qube.
