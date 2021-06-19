## About Awesome Emacs Keymap

- The [**Awesome Emacs Keymap**](https://marketplace.visualstudio.com/items?itemName=tuttieee.emacs-mcx) is available from Visual Studio Marketplace.
- Awesome Emacs Keymap (emacs-mcx) is a Visual Studio Code extension that provides emacs-like keybindings and operations.
- Its keybindings is basically defined in json [here](https://github.com/whitphx/vscode-emacs-mcx/blob/master/keybindings.json). 

## Goal

Convert the [Awesome Emacs Keymap keybindings json definition file](https://github.com/whitphx/vscode-emacs-mcx/blob/master/keybindings.json) from json to plain text.

## Steps

### Get the json definition file

- Download the json definition file so that it can be consumed by `easygen`.
- It is _"basically"_ json because there are comments in the file, so need to filter out those comments.
- In order for `easygen` to make use of the driving json data, all useful field names have to be in CamelCase.
- Filter out the prefix of `emacs-mcx.` along the transformation too (as we don't need that part).

All above can be done in:

`curl -sL https://raw.githubusercontent.com/whitphx/vscode-emacs-mcx/master/keybindings.json | sed 's| ///* *.*$||; s/keybindings/Keybindings/; s/"key/"Key/; s/"command"/"Command"/; s/emacs-mcx.//; ' > /tmp/mcx.json`

### Convert to plain text

- Convert the json to plain text using `easygen`.
- Translate from the Awesome Emacs Keymap keybindings naming convention to Emacs'.
- Remove `C-g` from the list.

All above are done in:

`easygen test/mcx-vscode-emacs.tmpl /tmp/mcx.json | sed 's/ctrl+/C-/g; s/meta+/M-/g; s/shift+/S-/g; /^C-g\t/d;'`

