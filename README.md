# python.blood

`python.blood` embeds CPython through its C API. The package wraps interpreter startup, source execution, module and attribute lookup, no-argument calls, and Unicode conversion. The end-to-end test is in [`ffi_test.blood`](ffi_test.blood).

## Requirements

- A CPython development/runtime library available to the linker.
- Blood and Clang 16 or newer for native tests.
- On Linux, the checked-in linker configuration targets `libpython3.14` and also links `dl` and `m`. Update `package.blood`'s `Ffi.linux` link for another CPython version. Other platforms need their corresponding CPython link configuration.
- Consumers using this package as a dependency must allow its FFI imports (`allow_ffi: true` on the direct dependency).

## API

| API | Behavior |
|---|---|
| `initialize()` / `is_initialized()` | Initialize CPython if needed; query its state. Initialization does not release the GIL. |
| `run(source)` | Execute source in `__main__`; arbitrary Python code, not sandboxed. |
| `import_module(name)` | Import a module and return an owned `Object`. |
| `Object.get_attr(name)` | Return an owned reference to an attribute. |
| `Object.call0()` | Call with no positional or keyword arguments; return an owned result. |
| `string(value)` | Create a Python Unicode object from UTF-8, including embedded NULs. |
| `Object.to_utf8()` | Copy a Python Unicode object's UTF-8 contents into an owned Blood string. |
| `Object.close()` | Decrement the owned Python reference. |
| `has_error()` / `clear_error()` | Check for or clear a pending Python exception. |
| `finalize()` | Finalize the process-wide interpreter; returns whether finalization succeeded. |

Calls that convert Blood strings to C strings (`run`, `import_module`, and `get_attr`) need `std.mem.Arena`. `Object.to_utf8()` needs `std.Unsafe` to copy from CPython's borrowed byte pointer. These services, plus `python.blood.Python`, are provided at the call root; the integration test shows the exact wiring.

## Ownership and threading

`Object` is linear: close every owned object before finalizing CPython. The host owns interpreter lifetime and GIL policy. `initialize()` does not release the GIL, and this wrapper does not acquire it automatically; call the C API only while the host has the GIL. Finalization is process-wide and can affect other Python-embedding components.

CPython exceptions are returned as `python.blood.Error.PythonRaised`. The Python exception remains pending; `has_error()` detects it and `clear_error()` clears it. `std.Malformed` can also occur when a Blood string contains NUL where a C string is required, or when returned UTF-8 is invalid.

## Tests

From the package root:

```sh
blood check
blood test
```

The integration test initializes CPython, executes Python source, imports `__main__`, checks an attribute, calls a Python function, round-trips text, closes its references, and finalizes the interpreter.