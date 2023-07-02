### `compile_and_exec`


Module bulkhours
================

Functions
---------

    
`student_evaluation_function()`
:   

    
`student_explanation_function()`
:

Module bulkhours.core.evaluation
================================
Create a module object.

The name must be a string; the optional doc argument can have any type.

Functions
---------

    
`enumerate_widgets()`
:   

    
`evaluate_cell(line, cell)`
:   

Classes
-------

`Evaluation(shell)`
:   Base class for implementing magic functions.
    
    Shell functions which can be reached as %function_name. All magic
    functions should accept a string, which they can parse for their own
    needs. This can make some functions easier to type, eg `%cd ../`
    vs. `%cd("../")`
    
    Classes providing magic functions need to subclass this class, and they
    MUST:
    
    - Use the method decorators `@line_magic` and `@cell_magic` to decorate
      individual methods as magic functions, AND
    
    - Use the class decorator `@magics_class` to ensure that the magic
      methods are properly registered at the instance level upon instance
      initialization.
    
    See :mod:`magic_functions` for examples of actual implementation classes.
    
    Create a configurable given a config config.
    
    Parameters
    ----------
    config : Config
        If this is empty, default values are used. If config is a
        :class:`Config` instance, it will be used to configure the
        instance.
    parent : Configurable instance, optional
        The parent Configurable instance of this object.
    
    Notes
    -----
    Subclasses of Configurable must call the :meth:`__init__` method of
    :class:`Configurable` *before* doing anything else and using
    :func:`super`::
    
        class MyConfigurable(Configurable):
            def __init__(self, config=None):
                super(MyConfigurable, self).__init__(config=config)
                # Then any other code you need to finish initialization.
    
    This ensures that instances will be configured properly.

    ### Ancestors (in MRO)

    * IPython.core.magic.Magics
    * traitlets.config.configurable.Configurable
    * traitlets.traitlets.HasTraits
    * traitlets.traitlets.HasDescriptors

    ### Class variables

    `magics`
    :

    `registered`
    :

    ### Methods

    `evaluation_cell_id(self, line, cell='', local_ns=None)`
    :   my doc string