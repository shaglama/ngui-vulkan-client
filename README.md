# ngui-vulkan-client

**⚠️ BIG WARNING ⚠️**

This client library and its corresponding server (`ngui-vulkan-server`) provide a Vulkan rendering backend for the `ngui` framework. However, they **DO USE A C BACKEND** under the hood via the `libnitpick_vulkan_shim` library.

To comply with strict safety audits and prevent fatal crashes crossing the FFI boundary, the rendering logic has been isolated. This client library is 100% pure Nitpick and communicates with a separate server process via an IPC bridge. This design is significantly safer than using raw C FFI directly, as any crash in the Vulkan/C driver layer will only take down the isolated server process, allowing your main application's failsafe handlers to trigger properly.

Nevertheless, **it relies on C binaries**. If your project has absolute requirements against running any C-based dependencies anywhere in the process tree, this backend will not be suitable for your use case.

## Usage
Include this library in your NGUI project build to enable Vulkan rendering. It replaces the old `nitpick-vulkan` FFI wrappers with identical API signatures but operates entirely over IPC. Make sure you are running the `ngui-vulkan-server` daemon, or rendering commands will fail gracefully with no connection.
