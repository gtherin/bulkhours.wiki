[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description

This function is used for explanation purposes.
**For each cell, a teacher might define one to explain an exercice in the cell.**

In a cell with the magic method `evaluation_cell_id` activated, 
the codes of the student and the codes of the teacher are both run (using the current notebook previous variables).
So variables of the cells are available in 2 different contexts: ``teacher` `student`.


### Signature
```python
student_explanation_function(debug=False, run=False, show_code=False)
```

```c++
student_explanation_function(bool debug=false, bool run=false, bool show_code=false)
```

### Parameters

* **debug**: run in debug mode
* **run**: run the code for the current cell
* **show_code**: show the code of the evaluation method


### Examples

```python
def student_explanation_function():
    ax = plt.hist(np.round((np.random.normal(loc=teacher.answer, scale=20, size=1000))), bins=20, label="Sondage")
    plt.vlines(teacher.answer, 0, 35, color="red", label=f"Valeur actuelle: %sm" % teacher.answer)
    plt.vlines(student.answer, 0, 35, color="orange", label="Votre estimation: %sm" % student.answer)
    plt.legend()
```

    