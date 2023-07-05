[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description

### Signature
```python
evaluate(cell_id, user="NEXT", show_correction=False, style=None, **kwargs)
```

### Parameters

* **cell_id**: unique id of the cell, specific to an exercice
* **user**: which user I want to evaluate
> If user==NEXT, will show the first student with no evaluation
* **show_correction**: show solution of the exercice (side by side)
* **style**: light by default, might be dark

### Examples

```python
bulkhours.admin.evaluate("my_first_exercice", user="dave.gahan@bulkhours.org", show_correction=False)
```

