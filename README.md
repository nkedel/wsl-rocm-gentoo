# Gentoo WSL2 + ROCm 10.1 Setup (RX 9070 / `gfx1201`)

## Tested Baseline
- **GPU:** AMD Radeon RX 9070 (`0x7550` / `gfx1201`, 56 CUs, 16 GB VRAM)
- **Windows Host Driver:** AMD Adrenalin `32.0.32031.5009` (WDDM 3.2, KMD `26.20`)
- **WSL Environment:** Gentoo Linux on WSL2 with `/dev/dxg` and `/usr/lib/wsl/lib/libdxcore.so`
- **ROCm Stack:** 10.1 (`roct-thunk-interface`, `rocr-runtime`, `hip`)

---

## 1. Stage Windows SDK Shared Headers
Building `librocdxg.so` (the WSL/WDDM thunk library) requires the Windows SDK `shared` headers (e.g., `d3dkmthk.h`, `d3dukmdt.h`).

Copy them from the Windows host into the directory expected by your `roct-thunk-interface` ebuild:

```bash
# Example source on Windows host:
# /mnt/c/Program Files (x86)/Windows Kits/10/Include/<SDK_VER>/shared
mkdir -p <WIN_HEADERS_DIR>
cp -r "/mnt/c/Program Files (x86)/Windows Kits/10/Include/<SDK_VER>/shared/"* <WIN_HEADERS_DIR>/
```

---

## 2. Obtain and Stage `wkmi` (`libwkmi.a`)
`wkmi` is AMD's prebuilt static thunk-proxy archive required to link `librocdxg.so` against `/dev/dxg`.

### Where to Get It
Clone AMD's `ROCm/librocdxg` repository and copy its `wkmi` directory into your local staging path (`<WKMI_DIR>`):

```bash
git clone --depth 1 [https://github.com/ROCm/librocdxg.git](https://github.com/ROCm/librocdxg.git) /tmp/librocdxg
mkdir -p <WKMI_DIR>
cp -r /tmp/librocdxg/wkmi/* <WKMI_DIR>/
rm -rf /tmp/librocdxg
```
*(If `wkmi` is already bundled inside a local `rocm-systems` checkout under `projects/rocr-runtime/libhsakmt/`, you can copy it from there instead.)*

### Verify the Layout & Archive
Check that the directory structure matches what Pass 2 of the `roct-thunk-interface` ebuild expects (`-L${wkmi_dir}/lnx/lib`):

```bash
find <WKMI_DIR> -maxdepth 3
```
Expected structure:
```text
<WKMI_DIR>/
├── include/          # wkmi headers (if present)
└── lnx/
    └── lib/
        └── libwkmi.a
```

Verify that `libwkmi.a` is a valid `x86_64` static archive (not an empty file or a Git LFS pointer):

```bash
file <WKMI_DIR>/lnx/lib/libwkmi.a
ar t <WKMI_DIR>/lnx/lib/libwkmi.a | head -n 5
```
*Verification:* `file` should report `current ar archive` (not `ASCII text`), and `ar t` should list `.o` object files. If `file` reports `ASCII text`, install `git-lfs` and run `git lfs pull` inside `/tmp/librocdxg` before copying.

---

## 3. Apply the `roct-thunk-interface` Ebuild Diff
Apply your saved diff to `/usr/local/portage/dev-libs/roct-thunk-interface/roct-thunk-interface-10.1.0-r1.ebuild` and regenerate the manifest (`ebuild ... manifest`).

### Critical Build Detail (`-Wl,-Bsymbolic`)
The ebuild performs a **dual-pass build**:
1. **Pass 1:** Standard Linux KFD thunk (`libhsakmt.so`)
2. **Pass 2:** WSL DXG thunk (`librocdxg.so`), linked against `libwkmi.a`

Pass 2 **must** include `-Wl,-Bsymbolic` in `LDFLAGS`:
```bash
append-ldflags "-L${wkmi_dir}/lnx/lib -Wl,-Bsymbolic"
```
**Why:** Both `libhsakmt.so` and `librocdxg.so` export identical `hsaKmt*` symbols and are loaded simultaneously. Without `-Wl,-Bsymbolic`, internal calls inside `librocdxg.so` (such as `hsaKmtAllocMemory` -> `hsaKmtAllocMemoryAlign` and `hsaKmtRuntimeEnable` -> `hsaKmtCheckRuntimeDebugSupport`) get routed by the dynamic linker into the uninitialized `libhsakmt.so`, causing `HSAKMT_STATUS_KERNEL_IO_CHANNEL_NOT_OPENED` and `hsa_init` failures. No source patches to `src/dxg/debug.cpp` are needed once `-Wl,-Bsymbolic` is set.

---

## 4. Build & Install ROCm Packages
Emerge the stack in order:

```bash
emerge -av dev-libs/roct-thunk-interface dev-libs/rocr-runtime dev-util/hip
```
*(Ensure `dev-libs/rocm-device-libs` is also installed if not pulled in automatically.)*

---

## 5. Verify HSA / Topology (`rocminfo`)
Run `rocminfo` **without** setting `HSA_OVERRIDE_GFX_VERSION`:

```bash
rocminfo
```

Confirm:
- Output starts with `WSL environment detected.`
- `DMAbuf Support: YES` and `VMM Support: YES`
- Agent 2 lists `Name: gfx1201`, `Chip ID: 30032(0x7550)`, `Compute Unit: 56`, `~16 GB` VRAM, and `Feature: KERNEL_DISPATCH`

*(Note: Do **not** set `HSA_OVERRIDE_GFX_VERSION=12.0.1`; `librocdxg` detects `0x7550` natively, and overriding it triggers an assertion in `topology.cpp`.)*

---

## 6. Verify GPU Compute (HIP Smoke Test)
Compile and run a minimal HIP kernel targeting `gfx1201`:

```bash
cat << 'EOF' > /tmp/hip_test.cpp
#include <hip/hip_runtime.h>
#include <cstdio>

__global__ void add_one(int *data) {
    int i = threadIdx.x;
    data[i] += 1;
}

int main() {
    int h[4] = {10, 20, 30, 40}, *d = nullptr;
    if (hipMalloc(&d, sizeof(h)) != hipSuccess) return 1;
    hipMemcpy(d, h, sizeof(h), hipMemcpyHostToDevice);
    hipLaunchKernelGGL(add_one, dim3(1), dim3(4), 0, 0, d);
    hipDeviceSynchronize();
    hipMemcpy(h, d, sizeof(h), hipMemcpyDeviceToHost);
    hipFree(d);
    printf("Result: %d %d %d %d\n", h[0], h[1], h[2], h[3]);
    return 0;
}
EOF

ROCM_PATH=/usr HIP_PATH=/usr hipcc --rocm-path=/usr --offload-arch=gfx1201 /tmp/hip_test.cpp -o /tmp/hip_test && /tmp/hip_test
rm -f /tmp/hip_test /tmp/hip_test.cpp
```

Expected output:
```text
Result: 11 21 31 41
```

---

## Quick Troubleshooting
- **Check WSL DXCore / WDDM handshake:**
  ```bash
  HSAKMT_DEBUG_LEVEL=7 rocminfo
  ```
  Look for `libdxcore.so loaded successfully` and `Adapter 0: device id 0x7550 supported`.
- **If `clang++` cannot find the HIP runtime:** Explicitly pass `ROCM_PATH=/usr HIP_PATH=/usr` and `--rocm-path=/usr` to `hipcc`.
