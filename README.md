# ngui-vulkan-client

> [!WARNING]
> **TRANSPARENCY NOTICE: C-FFI BACKEND DEPENDENCY**
> 
> This package is a 100% pure Nitpick IPC client with zero C FFI. However, **it relies on a C-backed render daemon (`ngui-vulkan-server`) to actually draw to the screen.** 
> 
> Because this client communicates with the server over an isolated Unix Domain Socket, a crash in the closed-source GPU driver (`libvulkan.so`) will only kill the external server, leaving your main application safe and your Nitpick failsafes intact. 
> 
> Despite this IPC isolation, the rendering chain **still relies on C binaries underneath.** If your use case requires 100% formal verification from top to bottom and absolutely zero C dependencies anywhere in the system, this Vulkan rendering path will not meet your requirements. 

## Architecture
`ngui-vulkan-client` connects to the `ngui-vulkan-server` socket and serializes drawing commands. It acts as a safe, crash-isolated boundary between your pure Nitpick application and the untrusted GPU driver.
