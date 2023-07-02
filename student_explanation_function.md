# student_explanation_function

### `student_explanation_function` <a name="student_explanation_function"></a>

```python
def student_explanation_function():
    ax = plt.hist(np.round((np.random.normal(loc=teacher.answer, scale=20, size=1000))), bins=20, label="Sondage")
    plt.vlines(teacher.answer, 0, 35, color="red", label=f"Valeur actuelle: %sm" % teacher.answer)
    plt.vlines(student.answer, 0, 35, color="orange", label="Votre estimation: %sm" % student.answer)
    plt.legend()
```


`explain_student(student_data, teacher_data, raw=False)`
:   Execute the evaluation code
    My numpydoc description of a kind
    of very exhautive numpydoc format docstring.
    
    Parameters
    ----------
    first : array_like
        the 1st param name `first`
    second : {'value', 'other'}, optional
        the 3rd param, by default 'value'
    
    Returns
    -------
    string
        a value in a string

    