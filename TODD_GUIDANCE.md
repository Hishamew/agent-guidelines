# todd-ai Agent Guide

`todd-ai` provides reusable utilities for deep learning research. Use this guide when developing with the package. Do not reimplement functionality already provided by `todd-ai`; reuse it to keep project code clear and consistent.

The package name is `todd-ai`; the Python import name is `todd`.

## Installation

Use `uv` to manage the project environment. On servers, prefer installing it through `apt` when available.

Add `todd-ai>=0.7.0` to the dependencies in `pyproject.toml`, then run:

```bash
uv sync
```

## Configuration

`todd.configs` provides `JsonConfig` and `PyConfig`. Always use `PyConfig` for project configuration.

### Inheritance

To inherit from other configuration files, define `_base_: list[str]` with their relative paths. Values defined in the current configuration override inherited values with the same name.

```python
_base_ = [
    './base.py',
]
```

### Overrides

Use `PyConfig.override()` or `PyConfig.update()` to update nested values with dotted paths.

Given `model.py`:

```python
model = dict(
    backbone=dict(),
)
```

Apply an override:

```python
from todd.configs import PyConfig

config = PyConfig.load('model.py')
config.override({'.model.backbone.depth': 50})
# {'model': {'backbone': {'depth': 50}}}
```

## Registries

Use registries to construct objects from configuration.

### Basic Usage

Define a registry in `zoo/registry.py`:

```python
from todd.registries import Registry


class AnimalRegistry(Registry):
    pass
```

Register a class in `zoo/cat.py`:

```python
from .base import BaseAnimal
from .registry import AnimalRegistry


@AnimalRegistry.register_('Maodie') # Alias is supported
class Cat(BaseAnimal):

    def __init__(self, name: str) -> None:
        self._name = name
```

Define the object in `config.py`. The `type` value must match its registered name:

```python
animal = dict(
    type='Cat',
    name='Mimi',
)
```

Import the module containing the registered class before building the object. For example, in `run.py`:

```python
from todd.configs import PyConfig
from zoo.registry import AnimalRegistry

config = PyConfig.load('config.py')
animal = AnimalRegistry.build(config.animal, name='mimi')
```

Keyword arguments passed to `build()` override the corresponding configuration values.

### Creating Registries

Create a registry by subclassing `Registry`:

```python
from todd.registries import Registry


class NewRegistry(Registry):
    pass
```

Alternatively, define one directly with `RegistryMeta`:

```python
from todd.registries import RegistryMeta


class NewRegistry(metaclass=RegistryMeta):
    pass
```

### Registry Hierarchy

Subclassing `Registry` places the new registry in its inheritance tree. Defining a registry directly with `RegistryMeta` creates a separate root.

Keep related registries in the same tree when relying on parent-registry lookup. Check the project's lookup conventions before building a child registry's objects through a parent registry.

### `build_pre_hook`

Implement `build_pre_hook` as a class method on a registered class when its dependencies need to be built before the class itself is instantiated. Keep the registries involved in the same registry tree.

## Logging

Use the default logger:

```python
from todd.loggers import logger
```

Or create a logger under the `todd` namespace:

```python
import logging

logger = logging.getLogger('todd.zoo')
```

## Command-Line Dictionary Arguments

Use `DictAction` to parse dictionary arguments, as shown below:

```python
import argparse

from todd.patches import DictAction

parser = argparse.ArgumentParser()
parser.add_argument('--dict', action=DictAction)
args = parser.parse_args('--dict key1:1 key2::value2'.split())
# Namespace(dict={'key1': 1, 'key2': 'value2'})
```
