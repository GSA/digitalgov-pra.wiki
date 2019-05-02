Need to link to another site? Here is how links are formatted within markdown — `[]()`:

```
[text to be linked](https://digital.gov)
```

Need to link to another page within the site?
Use the path to the page, with the special `relative_url` filter: `{{ '/path/to/page/' | relative_url }}`

```
The vast majority of PRA approval requests go through our [standard approval process]({{'/clearance-process/' | relative_url}}).
```