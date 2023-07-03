[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description
Working with Cuda/C++ methods


### Signature
```console
usage: compile_and_exec [-h] [-t] [-c {nvcc,g++,gcc}]

options:
  -h, --help            show this help message and exit
  -t, --timeit          flag to return timeit result instead of stdout
  -c {nvcc,g++,gcc}, --compiler {nvcc,g++,gcc}
```
### Parameters

### Examples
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
