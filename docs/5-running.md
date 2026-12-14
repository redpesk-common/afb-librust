# Running/Testing

## Testing

Make sure that your dependencies are reachable from Rust scripting engine before starting your test.

```bash
    afb-binder -vvv --config=afb-samples/etc/binding-config.json
    firefox localhost://1234/devtools
```

## Debugging from vscode/codium

Rust generates standard ELF objects and either gdb or lldb allows Rust source debug. Nevertheless, in
order for gdb/lldb to understand Rust memory structures, rust-lldb/rust-gdb should be installed. When installing
with ```rustup```, rust-lldb is installed by default.

On vscode/codium install the following extensions:

* Rust-analyzer
* CodeLLDB
* Clangd
* Dev-Container (for containerized SDK local builder)

## Compiling/debugging from a container

In order to create a tiny rootfs directly from your standard desktop config, check [https://github.com/fulup-bzh/mkTinyRootFs](https://github.com/fulup-bzh/mkTinyRootFs)

## Configure binder services/options

As Rust bindings are 100% compatible with C/C++ ones, afb-rust does not require any new option/config.

```bash
# start binder process using a config.json file
afb-binder --config=config.json
```

```json
{
  // binder global options
  "name": "afb-rust",
  "no-ldpaths": true,
  "port": 1234,
  "alias": ["/devtools:/usr/share/afb-ui-devtools/binder"],
  "monitoring": true,
  "binding": [
    // one config per C/C++/Rust binding
    {
        "uid": "rust-api",
        "path": "./target/$HOSTNAME/debug/examples/libafb_samples.so",
        "info": "RUST sample API binding (Rust)"
    }
  ],
}
```
