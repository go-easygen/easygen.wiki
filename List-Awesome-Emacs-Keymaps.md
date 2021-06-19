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

### Explantion

The `/tmp/mcx.json` looks like this:

```
$ head -31 /tmp/mcx.json | cat -n
     1  {
     2    "Keybindings": [
     3     
     4      {
     5        "Key": "ctrl+u",
     6        "Command": "universalArgument",
     7        "when": "editorTextFocus"
     8      },
     9      {
    10        "$special": "universalArgumentTypes"
    11      },
    12     
    13      {
    14        "Keys": ["right", "ctrl+f"],
    15        "Command": "forwardChar",
    16        "whens": ["editorTextFocus", "terminalFocus"] 
    17      },
    18      {
    19        "Keys": ["right", "ctrl+f"],
    20        "Command": "isearchExit",
    21        "when": "!config.cursorMoveOnFindWidget && editorFocus && findWidgetVisible && !replaceInputFocussed && !isComposing",
    22        "args": {
    23          "then": "forwardChar"
    24        }
    25      },
    26     
    27      {
    28        "Keys": ["left", "ctrl+b"],
    29        "Command": "backwardChar",
    30        "whens": ["editorTextFocus", "terminalFocus"]
    31      },
```

The content of [`test/mcx-vscode-emacs.tmpl`](https://github.com/go-easygen/easygen/blob/master/test/mcx-vscode-emacs.tmpl) is:

```
{{range .Keybindings}}
{{- if .Command }}{{ if ne .Command "isearchExit" -}}
{{- if .Key -}}{{.Key}}	{{.Command}}
{{ else }}{{$Command := .Command }}{{range .Keys}}{{.}}	{{$Command}}
{{end}}{{end}}{{end}}{{end}}{{end}}
```

Notes:

- The `{{range .Keybindings}}` loops over all keybindings map entries.
- The `{{- if .Command }}` is necessary because there are cases that there is no `"Command"` key/value pair. See line 9~11 in above `/tmp/mcx.json` output. Without it, will get error:

  `[easygen] Fatal error - template: mcx-vscode-emacs.tmpl:2:7: executing "mcx-vscode-emacs.tmpl" at <ne .Command "isearchExit">: error calling ne: incompatible types for comparison`

- Due to Awesome Emacs Keymap internal logic, the same keybindings map might show up twice, e.g. line `14` and `19` in above `/tmp/mcx.json` output, so need to filter out the repeated entry. That's why the `{{ if ne .Command "isearchExit" -}}` condition is there.
- When Awesome Emacs Keymap keybindings only has a single key map, it'll be defined with key "`Key`"; however, when there are multiple key maps, then will be defined in array with the key of "`Keys`". Thus an `if/else` condition is necessary.
- When there are multiple key maps, output each keybindings on its own, in separated lines, that's what the `{{range .Keys}}` loop is for.
- The `{{.Command}}` can be directly used in the single key map case, however, within the `{{range .Keys}}` loop, the `{{.Command}}` is no longer accessible because it resides outside of `Keys` array. Thus need to define the `{{$Command := .Command }}` variable so that it can be used within the `{{range .Keys}}` loop.

