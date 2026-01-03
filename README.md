# README

## Install & Build (Dev Container)

- Base image is pinned to **linux/amd64** to avoid Apple Silicon arch mismatches.
- Mojo is installed via `uv` during image build.

### Rebuild steps

- VS Code: Command Palette → "Dev Containers: Rebuild Container".
- Or via terminal:

```bash
docker build -f .devcontainer/Dockerfile -t mojo-devcontainer .
```

### Installation pattern

- Uses the new public nightly index:

```bash
uv pip install --system mojo \
  --index-url https://dl.modular.com/public/nightly/python/simple/ \
  --prerelease allow
```

### Verify

```bash
mojo --version
```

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
