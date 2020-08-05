## Init

easygen's API has been the same since V2. I.e., use `easygen.NewTemplate()` to init a new template, with the built-in base template functions:

```go
        tmpl := easygen.NewTemplate().Funcs(easygen.FuncDefs())
```

## Execute

then use `easygen.Execute()`:

```go
	err := easygen.Execute(tmpl, os.Stdout, templateFile, settingVar)
```

### To variable

Or, to get the result into variable, use the following:

```go
        buf := new(bytes.Buffer)
        err := easygen.Execute(tmpl, buf, templateFile, settingVar)
        check(err)
        return buf.String()
```

## Using template string

To directly use template string instead of template file, use the following:

```go
        buf := new(bytes.Buffer)
        err := easygen.Process0(tmpl, buf, templateStr, yamlFileName)
```

## Execute0, zero template file and data file

To directly use template string on variable (without an input data file), use the following:

```go
        var b strings.Builder
        err := easygen.Execute0(tmpl, &b, templateStr, dataOfAnyType)
```

See the Example under [`Execute0()` godoc](https://godoc.org/github.com/go-easygen/easygen#Execute0) for full code. 

Finally, to use `easygen.NewTemplate()` to init a new template, with all the `easygen` provided template functions:

```go
        tmpl0 := easygen.NewTemplate().Customize()
        tmpl := tmpl0.Funcs(easygen.FuncDefs()).Funcs(egVar.FuncDefs()).Funcs(egCal.FuncDefs()).Funcs(egFilePath.FuncDefs())

```

See the Example under [`Execute()` godoc](https://godoc.org/github.com/go-easygen/easygen#Execute) for full code. 

See also, 

- https://github.com/go-easygen/easygen/wiki/V2-vs-V1
- https://github.com/go-easygen/easygen/blob/8022ae39b5b2aa9001f159eeabaa82c7d010474d/example_test.go#L12-L29
