Module bulkhours_premium.equals
===============================
Create a module object.

The name must be a string; the optional doc argument can have any type.

Functions
---------

    
`aggregate_notes(teacher_data, evaluation_code, scores)`
:   This is an example of Google style.
    
    Args:
        scores: This is the first param.
    
    Returns:
        This is a description of what is returned.

    
`evaluate_student(student_data, teacher_data, raw=False, use_student_context=True)`
:   This is a reST style.
    
    :param debug: this is a first param
    :returns: this is a description of what is returned

    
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

    
`is_equal(data_test, data_ref, norm='Linf-norm', error=1e-08, policy='strict', min_score=0, max_score=10)`
:   Return the student score compared to a benchmark value
    
    Parameters:
    :param data_test: data to be checked
    :param data_ref: by default teacher.data
    
    :param norm: element wise comparison by default:
       - Linf-norm: distance = max(|data_test-data_ref|)
       - L1-norm: distance = |data_test-data_ref|_1
       - L2-norm:= distance = ||data_test-data_ref||_2
    
    :param error: tolerance on the results comparison
    :param min_score: the minimal note a student can get. defaults to 0.
    :param max_score: the maximal note a student can get. defaults to 10
    
    :param policy:
      - strict: policy is max_score if |distance| < error, 0 otherwise
      - gaussian: policy max_score * exp(-(distance/error)**2/2)
    
    :return: a note between the minimal note and maximal note
    
    examples
    return bulkhours.is_equal(data_test)
    return bulkhours.is_equal(my_func(data), teacher.my_func(data), error=1e-8)
    return bulkhours.is_equal(data_test, data_ref=0.9525741268)
    return bulkhours.is_equal(data_test, data_ref=np.array([1, 2, 3]), max_score=5, policy="strict", error=1e-8)
    return bulkhours.is_equal(data_test, data_ref=3, max_score=5, policy="gaussian", error=1e-8)