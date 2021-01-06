To include other Go templates from within templates, there exist a template function to be used inside template tags, which takes a “template name” and optionally a data cursor. For example, this [nested_thanks.tmpl](https://github.com/go-easygen/easygen/blob/master/test/nested_thanks.tmpl) file:

```go
{{ template "header" }}
Dear {{ .Name }},

Thank you for your order! Your order number is {{ .OrderNumber }} and it
has been shipped on {{ .ShipDate }}.
{{ template "footer" }}
```

The driving data format is simple, and can be easily guessed from the template, as shown in the [nested_data.yaml](https://github.com/go-easygen/easygen/blob/master/test/nested_data.yaml) file:

```yaml
Name: Sam
OrderNumber: 123456
ShipDate: "Wednesday, January 06, 2021"
````

To put them together, use the following command, which is a short form for the equally working `easygen nested_header.tmpl,nested_footer.tmpl,nested_thanks.tmpl nested_data.yaml` command:

`easygen nested_header,nested_footer,nested_thanks nested_data`

It'll give what is expected:

```
WidgetCo, Ltd.
463 Shoe Factory Rd.
Hamford, VT 20202

Dear Sam,

Thank you for your order! Your order number is 123456 and it
has been shipped on Wednesday, January 06, 2021.


2021-01-06

Thank you for your business,
WidgetCo Order Fulfillment Department
Ph: 818-555-0123 Email: orders@widgetco.com
```

Check out the [nested_header.tmpl](https://github.com/go-easygen/easygen/blob/master/test/nested_header.tmpl) and  [nested_footer.tmpl](https://github.com/go-easygen/easygen/blob/master/test/nested_footer.tmpl) files for more details.

Credit: the template and data are based from [this blog post](https://levelup.gitconnected.com/using-go-templates-for-effective-web-development-f7df10b0e4a0).