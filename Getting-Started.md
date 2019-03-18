Getting started with data-driven arbitrary text generation. 

## The driving data

### YAML

The data are provided in [.YAML](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml) [format](https://learnxinyminutes.com/docs/yaml/). E.g., [`example.yaml`](https://github.com/go-easygen/easygen/blob/master/test/example.yaml):

```yaml
# individual variables
ColorRed:   red  
ColorBlue:  blue 
ColorWhite: white

# Simple array variable
Colorlist: red blue white

# Array variable in normal way
Colors:
  - red
  - blue
  - white

# Multi-dimension array variable
Cars:

  - Make: Ford
    Module: T1

  - Make: GM
    Module: T2
```

## Examples

### [list0.tmpl](https://github.com/go-easygen/easygen/blob/master/test/list0.tmpl)

```
The colors are: {{range .Colors}}{{.}}, {{end}}.
```

The result is in [list0.ref](https://github.com/go-easygen/easygen/blob/master/test/list0.ref):

```
The colors are: red, blue, white, .
```

Also check the variation of such transforming:

- [**list1.tmpl**](https://github.com/go-easygen/easygen/blob/master/test/list1.tmpl): [list1.ref](https://github.com/go-easygen/easygen/blob/master/test/list1.ref), to use quotes in the driving data
- [**listfunc1.tmpl**](https://github.com/go-easygen/easygen/blob/master/test/listfunc1.tmpl): [listfunc1.ref](https://github.com/go-easygen/easygen/blob/master/test/listfunc1.ref), to eliminate the last comma "`,`" before the end
- [**list0E.tmpl**](https://github.com/go-easygen/easygen/blob/master/test/list0.tmpl): [list0E.ref](https://github.com/go-easygen/easygen/blob/master/test/list0E.ref), to use environment variables in template 
