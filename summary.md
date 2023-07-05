[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description

### Signature
```python
summary(
    no_admin=False,
    reload_cache=True,
    cinfo="*.n",
    update_git=False,
    columns=None,
    cmap="RdBu",  # bwr_r RdBu
    **kwargs,
)
```

### Parameters

* **no_admin**: Do not show the admin in the summary
* **reload_cache**: input data to do the test
* **cinfo**: by default, display the notes
* **columns**: Only show selecetd columns
* **cmap**: Colormap to use the notes
* **update_git**: update data on the cloud

### Returns

 * a table (Styler DataFrame) with users and exercices done


### Examples

```python
bulkhours.admin.summary()
```


