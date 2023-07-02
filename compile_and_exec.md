### `compile_and_exec` <a name="compile_and_exec"></a>

Working with Cuda/C++ methods



```console
usage: ipykernel_launcher.py [-h] [-t] [-c {nvcc,g++,gcc}]

compile_and_exec params

options:
  -h, --help            show this help message and exit
  -t, --timeit          flag to return timeit result instead of stdout
  -c {nvcc,g++,gcc}, --compiler {nvcc,g++,gcc}
usage: ipykernel_launcher.py [-h] [-t] [-c {nvcc,g++,gcc}]

compile_and_exec params

options:
  -h, --help            show this help message and exit
  -t, --timeit          flag to return timeit result instead of stdout
  -c {nvcc,g++,gcc}, --compiler {nvcc,g++,gcc}
```

Cuda basic extension compiles C/C++/CUDA code and exec it
```c
%%evaluation_cell_id -i demo_cuda
%%compile_and_exec -c nvcc
#include <iostream>
int main() {
    for (int i = 0; i <= 10; ++i) {
        std::cout << i << std::endl;
    }
}
```




Module bulkhours.hpc.compiler
=============================
Create a module object.

The name must be a string; the optional doc argument can have any type.

Classes
-------

`CCPPlugin(shell)`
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

    `compile_and_exec(self, line, cell='', local_ns=None)`
    :   Some documentation about this magic

    `get_cell_decomposition(self, code=None)`
    :

    `run(self, exec_file, timeit=False)`
    :