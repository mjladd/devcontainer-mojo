# README

## why mojo

- python look/feel with Rust-like performance
- compiles like C
- manages memory like Rust
- AI frameworks (TensorFlow/PyTorch) are C++ wrapped in python bindings
- compiled systems language
- mojo uses static typing
- no CUDA to interact with GPU
- up to 35_000 times faster performance than standard python
- can import and run existing python code
- mojo is written to target GPUs and TPUs (tensor processor units) natively
- python libraries such as `numpy`, `scikit-learn`, and `pandas` are still usable

## Some Syntax

```shell
let name = "Mojo"   # this is immutable

var count: Int = 42 # this is mutable
``
