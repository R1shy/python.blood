---
layout: default
title: python.blood
---

# python.blood

`python.blood` embeds CPython through its C API. It wraps interpreter startup, Python source execution, module and attribute lookup, no-argument calls, and Unicode conversion.

## Requirements

- A CPython runtime library available to the native linker.
- Direct package dependencies must allow FFI (`allow_ffi: true`).
- This package's Linux linker configuration uses `libpython3.14`, `dl`, and `m`. Change the `Ffi.linux` link in `package.blood` for another CPython version. Other platforms need their matching CPython link configuration.
- `PyObject_CallNoArgs` requires CPython 3.9 or newer.

## Using the API

Provide `python.Python` at the root alongside the memory arena and unsafe-memory services required by the operations you call:

```blood
namespace example

fn finalize_after_error() needs { python.Python } {
    let _ = python.finalize()
}

fn check_message() -> () needs { python.Python, std.mem.Arena, std.Unsafe } fails { python.Error, std.Malformed } {
    let main = python.import_module("__main__")?
    defer main.close()
    let message = main.get_attr("message")?
    defer message.close()
    assert message.to_utf8()? == "hello from CPython"
}

test "call CPython" {
    provide { python.Python, std.mem.Arena, std.Unsafe } {
        python.initialize()
        errdefer finalize_after_error()
        python.run("message = 'hello from CPython'")?
        check_message()?
        assert python.finalize()
    }
}
```

The error cleanup finalizes CPython on propagated failures; `defer` closes each owned `Object` before the success-path finalization.

| API | Behavior |
|---|---|
| `initialize()` / `is_initialized()` | Initialize CPython if needed; query its state. Initialization does not release the GIL. |
| `run(source)` | Execute source in `__main__`. Arbitrary Python code; not sandboxed. |
| `import_module(name)` | Import a module and return an owned `Object`. |
| `Object.get_attr(name)` | Return an owned reference to an attribute. |
| `Object.call0()` | Call with no arguments and return an owned result. |
| `string(value)` | Create a Python Unicode object from UTF-8, including embedded NULs. |
| `Object.to_utf8()` | Copy a Python Unicode object's UTF-8 bytes into an owned Blood string. |
| `Object.close()` | Decrement the owned Python reference. |
| `has_error()` / `clear_error()` | Check for or clear a pending Python exception. |
| `finalize()` | Finalize the process-wide interpreter; returns whether it succeeded. |

`run`, `import_module`, and `get_attr` need `std.mem.Arena` to create C strings. `Object.to_utf8()` needs `std.Unsafe` to copy CPython's borrowed byte pointer. A Python exception is reported as `Error.PythonRaised` and remains pending until cleared.

## Ownership and threading

`Object` is linear; close each owned reference before interpreter finalization. The embedding host owns interpreter lifetime and GIL policy. This wrapper does not acquire the GIL automatically, and finalization is process-wide; coordinate with any other component that embeds Python.

## Running tests

From the package root:

```sh
blood check
blood test
```

Native tests require Clang 16 or newer and the CPython library configured in `package.blood`.