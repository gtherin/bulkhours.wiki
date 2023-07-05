[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description

### Signature
```python
evaluate(cell_id, user="NEXT", show_correction=False, style=None, **kwargs)
```

### Parameters

* **cell_id**: min_score of a student for this exercice
* **show_correction**: max_score of a student for this exercice
* **style**: None, might be dark

### Examples

```python
bulkhours.admin.evaluate("my_first_exercice", user="dave.gahan@bulkhours.org", show_correction=False)
```

