This page describes how to use the `packet.cpp` to generate javascript files that are directly executable within `node.js` or `nativescript`.

These bindings and definitions are found in `evalapp/maxmobility/libs/core/packet/`

To create the packet bindings (following [the emscripten guide](https://kripken.github.io/emscripten-site/docs/porting/connecting_cpp_and_javascript/embind.html)):
```bash
emcc --bind -o packet_bindings.js packet.cpp
```

You will then need to edit the generated `packet_bindings.js` so that it is loadable and executable within `{N}`.