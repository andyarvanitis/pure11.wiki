There's not much to it. Instead of building a regular executable with
```bash
$ spago build -- -g corefn && psgo
```

you add a couple of Go environment variables:
```bash
$ spago build -- -g corefn && GOOS=js GOARCH=wasm GOFLAGS=-o=main.wasm psgo
```

You can then test it using the instructions from the [relevant section of the Go wiki](https://github.com/golang/go/wiki/WebAssembly#getting-started).

I have only tested in the browser (both Safari and Chrome on macOS) using their instructions. Specifically, I tried [TCO.purs](https://github.com/purescript/purescript/blob/v0.13.2/tests/purs/passing/TCO.purs) and it ran fine. If you test in the browser, make sure to enable your browser's javascript console to see the output.

See the Go wiki section on [WebAssembly](https://github.com/golang/go/wiki/WebAssembly) for more information.



