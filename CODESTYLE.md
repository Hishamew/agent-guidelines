
This file defines the coding standards agents must follow when adding or modifying Python code in this project. Read it before starting a coding task. After adding or modifying code, review it against these requirements and format it with YAPF.

Original standards authored by: hishamzhang.ai@qq.com


## 1. References and Precedence

When coding style rules conflict, apply the following order of precedence:

**CODESTYLE.md > Google Python Style Guide > PEP 8**

- For naming, comments, and other style rules not specified here, follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) first, then [PEP 8](https://peps.python.org/pep-0008).
- Refer to the [Mypy documentation](https://mypy.readthedocs.io/en/stable/) and [PEP 484](https://peps.python.org/pep-0484/) for type annotations, while following the specific requirements in this file.

## 2. Naming

- Use descriptive names for variables, classes, functions, files, and other identifiers. Names should clearly convey a variable's meaning, a function's behavior, or an object's purpose.
- Do not use names such as `a` or `c2` that fail to convey their meaning. Examples of descriptive names include `running_mean`, `attention_mask`, and `_string_normalize`.
- Use an abbreviation only if it is used frequently throughout the project and documented in the project's README.
- Avoid abbreviations for names used only within a particular class or function.

### 2.1 Private Methods and Attributes

- Prefix private methods and attributes with a single underscore `_`.
- Do not access a class's private methods or attributes directly from outside the class.
- When a private attribute needs to be readable externally, expose it through a read-only `property` without a setter to prevent reassignment through that public interface.

```python
class Example:

    def __init__(self) -> None:
        self._value = 5

    @property
    def value(self) -> int:
        return self._value
```

## 3. Imports

### 3.1 Relative Imports

- Use relative imports within the same library.
- Use absolute imports only when the directory nesting is too deep and you need to import a foundational module.

For example, given this directory structure:

```text
PACKAGE
└── package
    ├── utils.py
    └── module
        ├── __init__.py
        └── category
            └── my_module.py
```

When importing the foundational `utils` module from the deeply nested `my_module.py`, you may use:

```python
from package.utils import something
```

Instead of:

```python
from ...utils import something
```

### 3.2 Wildcard Imports

- In a package's `__init__.py`, use `from .module import *` to import the module's public API. For example:

  ```python
  from .utils import *
  ```

- Do not use `import *` anywhere other than a package's `__init__.py`, as it reduces readability and can cause naming conflicts.
- Control exports through each module's `__all__` so that changes to its public API do not also require changes to `__init__.py`.

### 3.3 Defining `__all__`

- Define `__all__` at the beginning of the module file, after the module docstring if one exists.
- Include all public APIs of the module in `__all__`.
- Put each element on its own line with a trailing comma. Preserve this layout and trailing comma even when there is only one element.

```python
__all__ = [
    'foo',
    'Example',
]
```

Use the same layout for a single element:

```python
__all__ = [
    'Example',
]
```

## 4. String Quotes

- Use double quotes `""` for strings intended for users to read, including printed strings, log messages, and error messages.
- Use single quotes `''` for other strings.
- Use triple double quotes `"""` for all docstrings.

```python
field_name = 'status'
print("Processing completed.")
raise ValueError("Invalid status.")
```

## 5. Type Annotations

### 5.1 Variables

- Add an explicit type annotation when defining a variable whose type cannot be inferred.
- If a variable's type should genuinely be `Any`, annotate it explicitly rather than relying on implicit inference.

### 5.2 Function Signatures

- Annotate parameter types and return types in all function signatures.
- Type annotations are not required for `cls`, `self`, `*args`, or `**kwargs`.
- Prefer broader parameter types that satisfy the function's actual requirements. For example, use `Iterable` if the parameter only needs to be iterable and does not require ordering or indexed access.
- Explicitly annotate the return type of `__init__` as `None`.

### 5.3 Built-in Types and Generics

- In Python 3.9 and later, do not use legacy annotations such as `typing.List` or `typing.Tuple`. Use built-in types such as `list`, `tuple`, `int`, and `str` directly.
- Specify type arguments for generic types. For example, use `list[str]` rather than omitting the element type.

```python
from collections.abc import Iterable


class Example:

    def __init__(
        self,
        *args,
        max_items: int = -1,
        **kwargs,
    ) -> None:
        ...

    def reset(self) -> None:
        ...

    def example(
        self,
        names: list[str],
        items: Iterable[str],
    ) -> None:
        ...
```

### 5.4 Correcting Type Inference and Suppressing Errors

- When a variable's type changes and Mypy cannot infer it correctly, use `typing.cast` to correct the static type information. A cast does not perform a runtime type conversion; ensure the declared type matches the actual value.
- Use `# type: ignore` only when the error is confirmed to result from a Mypy issue that cannot currently be resolved. Avoid using it whenever possible.

## 6. Mandatory YAPF Formatting After Code Changes

This section adds a mandatory execution requirement to the original standards.

1. After adding or modifying Python code, you must format the affected Python files with YAPF. If you make further changes to those files, format them again afterward.
2. Prefer the project's existing YAPF configuration, such as `.style.yapf`, the `[yapf]` section in `setup.cfg`, or the `[tool.yapf]` section in `pyproject.toml`. Run YAPF from an appropriate project directory so that it uses the correct project configuration. Do not change formatting configuration without authorization.
3. For projects managed with uv, prefer:

   ```bash
   uv run yapf -i <modified_python_files>
   ```

   Replace the placeholder with actual file paths. You can pass multiple files in one command, for example:

   ```bash
   uv run yapf -i package/module.py package/utils.py
   ```

4. For projects that do not use uv, run the following in the project's environment:

   ```bash
   yapf -i <modified_python_files>
   ```

5. Format only the Python files added or modified for the current task. Do not format unrelated files.
6. Review the changes after formatting to ensure they still comply with this file, especially string quotes and the one-element-per-line layout of `__all__`. YAPF does not replace a full review of these standards. If its output conflicts with these rules, apply the precedence in Section 1 without changing the project configuration on your own.
7. Do not substitute another formatter for YAPF. If YAPF is unavailable or fails, report the blocker and the formatting steps that remain incomplete. Do not claim formatting is complete.

## 7. Agent Completion Checklist

Before delivering code, verify that:

- Names are descriptive, and abbreviations comply with the project's README conventions.
- Private methods, private attributes, and read-only properties follow these requirements.
- Imports within the library follow the relative import rules, and `import *` appears only in package `__init__.py` files.
- The placement, public API entries, one-element-per-line layout, and trailing commas of `__all__` comply with these requirements.
- User-facing strings, other strings, and docstrings use the required quotes.
- Variable annotations, function signatures, and generic type arguments comply with these requirements, with no unnecessary `# type: ignore` comments.
- All Python files added or modified for this task have been formatted with YAPF using the project configuration, and the resulting changes have been reviewed.
