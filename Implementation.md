1. **Virtual GPU API**: using [wgpu](https://github.com/gfx-rs/wgpu) create an `abstraction layer` for `GPU` instructions
2. **vGPU (GPU driver)**: create a `GPU driver` that virtualizes the GPU, as a `vGPU`
    - [bindgen_cuda](https://crates.io/crates/bindgen_cuda)
    - [rusticl](https://docs.mesa3d.org/rusticl.html)
    - [nova](https://gitlab.freedesktop.org/drm/nova)
    - [mps](https://docs.nvidia.com/deploy/mps/)
    - [VirtIO/GL](https://www.qemu.org/docs/master/system/devices/virtio-gpu.html)
    - [NVIDIA vGPU](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/install-gpu-operator-vgpu.html)
    - [mesa](https://www.mesa3d.org/)
    - [QEMU](https://www.qemu.org/)
   - duplicating the `llvmpipe` `gallium` driver, `Mesa`'s `Gallium` architecture
2. **Local app**: decrypts the data with the key from OS's `keyring` and runs on `vGPU`
3. **Network Communication Layer**: Using [tokio-rustls](https://crates.io/crates/tokio-rustls) send the instructions to `GPU-coordinator` over TLS
4. **GPU-Coordinator**: distribute the instructions to multiple real `GPU`s and sends back the results over `TLS`.
5. **Server-Side GPU Execution**
    - using [ash](https://crates.io/crates/ash)
    - [Rust-CUDA](https://github.com/Rust-GPU/Rust-CUDA) to run the instructions on the actual `GPU`s. `GPU-Coordinator` sends back the results over `TLS`.
    - we can monitor the GPU with [nvml-wrapper](https://crates.io/crates/nvml-wrapper)
6. **Handling Results**: On the client side, deserialize the received results and make them available to the local application through the `Virtual GPU API`.