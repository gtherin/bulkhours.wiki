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

