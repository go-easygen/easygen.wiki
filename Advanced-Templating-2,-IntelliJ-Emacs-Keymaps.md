## IntelliJ-Emacs Keymaps

The IntelliJ-Emacs Keymaps has two mappings:

- [Emacs Keymap](https://plugins.jetbrains.com/plugin/13089-emacs-keymap/), and 
- [Emacs+ Patched - plugin for IntelliJ IDEs](https://plugins.jetbrains.com/plugin/10045-emacs-patched)

whereas the later is the complementary to the former.

Since they are in the `.jar` and `.xml` form, their corresponding `.json` format is collect at the end of this wiki.

## Goal

Convert the above two Keymaps to plain text.

## Steps

### Get the json definition file

- Download from above sites and extract the `.xml` file from the `.jar` archive.
- Converters to JSON using some online XML to JSON Converter like [this one](https://www.freeformatter.com/xml-to-json-converter.html)
- Optionally sort the JSON alphabetically by some online tools like [this one](https://novicelab.org/jsonabc/)
- Save them as `/tmp/IntelliJ-Emacs.json` and `/tmp/Emacs+Patched.json`.

### Clean up

Clean up so that they can be consumed by `easygen`.

- `sed -ir 's/@(.)/\U\1\E/g; s/"action"/"Action"/; s/keyboard-shortcut/Shortcut/; s/-keystroke/KS/;' /tmp/IntelliJ-Emacs.json`
- `sed -ir 's/@(.)/\U\1\E/g; s/"action"/"Action"/; s/keyboard-shortcut/Shortcut/; s/-keystroke/KS/;' /tmp/Emacs+Patched.json`


### Convert to plain text

- Convert the json to plain text using `easygen`.
- Translate from the IntelliJ Emacs Keymap naming convention to Emacs'.
- Remove `C-g` from the list.

All above are done in:

- `easygen test/IntelliJ-Emacs.tmpl /tmp/IntelliJ-Emacs.json | sed -r 's/ [A-Z]\b/\L&\E/g; s/(LEFT|RIGHT|UP|DOWN|END|PAGE|INSERT|DELETE|ESCAPE|SPACE)/\L&\E/g; s/^(page)_/\1/; s/control /C-/g; s/(meta|alt) /M-/gi; s/shift /S-/gi; s/^S-C-M-/C-M-S-/; s/^S-C-/C-S-/; s/^S-M-/M-S-/; s/ENTER/RET/; s/PERIOD/./; s/SEMICOLON/;/; s|SLASH|/|; s/BACK_space/backspace/; /^C-g\t/d;' | tee /tmp/IntelliJ-Emacs.lst`
- `easygen test/IntelliJ-Emacs.tmpl /tmp/Emacs+Patched.json | sed -r 's/ [A-Z]\b/\L&\E/g; s/(LEFT|RIGHT|UP|DOWN|END|PAGE|INSERT|DELETE|ESCAPE|SPACE)/\L&\E/g; s/^(page)_/\1/; s/control /C-/g; s/(meta|alt) /M-/gi; s/shift /S-/gi; s/^S-C-M-/C-M-S-/; s/^S-C-/C-S-/; s/^S-M-/M-S-/; s/ENTER/RET/; s/PERIOD/./; s/SEMICOLON/;/; s|SLASH|/|; s/BACK_space/backspace/; /^C-g\t/d;' | tee -a /tmp/IntelliJ-Emacs.lst`

Note the second time it is `tee -a`, append. 

### Explantion

The content of [`test/IntelliJ-Emacs.tmpl`](https://github.com/go-easygen/easygen/blob/master/test/IntelliJ-Emacs.tmpl) is:

```
{{range .Action -}}
{{if eq "map[string]interface {}" (printf "%T" .Shortcut) }}{{.Shortcut.FirstKS}}{{if .Shortcut.SecondKS}} {{.Shortcut.SecondKS}}{{end}}	{{.Id}}
{{else}}{{ $Id := .Id -}}
{{range .Shortcut}}{{.FirstKS}}{{if .SecondKS}} {{.SecondKS}}{{end}}	{{$Id}}
{{end}}{{end}}{{end}}
```

<a name="notes"/>
Notes:

- Take a look at the [Awesome Emacs Keymap template notes](https://github.com/go-easygen/easygen/wiki/Advanced-Templating,-List-Awesome-Emacs-Keymaps#notes) first if you haven't yet.
- Unlike Awesome Emacs Keymap definition, which separates the cases of single key map and multiple key maps with different keys, `IntelliJ` uses the same key for both cases. In above template, checking for single key map is done by `{{if eq "map[string]interface {}" (printf "%T" .Shortcut) }}`.
- It was so difficult to get it right in one shot, that I wrote a [test program](https://play.golang.org/p/TAHAMfjKCXT) to test the templating out before putting it into the `easygen` template file. This [test program](https://play.golang.org/p/TAHAMfjKCXT) is the full blown program that starts from reading `json`, which can surely help if you need to troubleshoot your `json` reading & interpreting issues.

### Putting it all together

To collect them into a single place and put them side by side, in Markdown table form:

`join -j 1 -t "$t" -a 1 -a 2 -e'-' -o '0,1.2,2.2' /tmp/mcx.txt /tmp/IntelliJ-Emacs.txt | sed 's/\t/|/g; s/^/|/; s/$/|/;' `
