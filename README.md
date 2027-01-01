# GPAC Custom (Apple Vision Pro & Dolby Vision Profile 20 Edition)

A high-performance custom build of **GPAC / MP4Box** enhanced with native support for **Apple Vision Pro Spatial 3D Video (MV-HEVC)**, **Dolby Vision Profile 20 (`dvh1` / `dvhe`)**, and automated multi-platform compilation for **Windows, Apple macOS, and Linux**.

---

## 🚀 Key Enhancements & Custom Patches

Upstream GPAC fails when handling Apple Vision Pro stereoscopic 3D streams due to missing box definitions and incomplete serialization stubs. This fork resolves all of these issues:

### 1. Apple Vision Pro Spatial Video (`vexu`, `eyes`, `hero`, `stri`)
* **Recursive Container Serialization:** Fixed `vexu` and `eyes` serialization functions (`vexu_box_write`, `vexu_box_size`, `eyes_box_write`, `eyes_box_size`) to properly compute payload lengths and recursively write nested child boxes. This completely prevents the `Box vexu wrote 112 bytes but size is 78` and `Invalid IsoMedia File` errors.
* **Apple `eyes` Box Parsing:** Upstream GPAC strictly expected a legacy 13-byte `stri` box at the start of `eyes`. This custom build parses the modern Apple Vision Pro layout containing nested `must`, `stri`, and `hero` boxes without throwing the 38-byte extra payload error.
* **Apple Stereo Information (`stri`):** Transparently preserves stereo eye descriptions (`left_eye`, `right_eye`, `additional_views`, and `reversed_views`).
* **Hero Eye Descriptor (`hero`):** Full read and write support for identifying the primary eye view.

### 2. Apple Mandatory Transforms (`must` Box)
* Registered `GF_ISOM_BOX_TYPE_MUST` (`'must'`) as a supported full box under `vexu` and `eyes`.
* Accurately preserves byte alignment and raw payload arrays so all mandatory spatial playback flags remain intact.

### 3. Dolby Vision Profile 20 (`dvh1` & `dvhe`)
* Added `GF_ISOM_SUBTYPE_DVH1` and `GF_ISOM_SUBTYPE_DVHE` into GPAC's media import pipeline (`src/media_tools/media_import.c`).
* Full support for NALU video extraction, inband parameter set rewriting (`xps_inband`), and Dolby Vision RPU metadata mapping.

### 4. Multi-Sample Description DRef Cloning Bug Fix
* Upstream GPAC had a bug in `src/isomedia/isom_write.c` where cloning tracks with multiple sample descriptions (`stsd` count > 1) only assigned a data reference (`dataReferenceIndex`) to entry 0.
* Patched `gf_isom_clone_track` to assign valid data references to **all** sample entries, eliminating the fatal `Failure while importing media: Bad Parameter` crash.

### 5. BAMTech Metadata (`mebx`)
* Added registration for `mebx` timed metadata tracks in `stsd`, allowing HLS streams to be imported and multiplexed cleanly without dropping tracks or triggering warnings.

---

## 📦 Prebuilt Binaries

Standalone `MP4Box` binaries for **Windows**, **Apple macOS**, and **Linux** are published on the [Releases](../../releases) page.

---

## 🛠️ Usage Examples

### Inspecting Apple Vision Pro 3D / Dolby Vision Streams
```bash
MP4Box -info video_stream.mp4
```
**Example Output:**
```text
Track 1 Info - ID 1 - TimeScale 48000
Media Type: vide:dvh1
    Visual Sample Entry Info: width=3840 height=2160
    DolbyVision version 3.0 profile 20 level 8
    HEVC Info: Profile Main 10 @ Level 5.1
    LHVC Info: NAL Unit length bits: 32 (MV-HEVC Multiview 3D)
    RFC6381 Codec Parameters: dvh1.20.08
```

### Multiplexing Video and Audio
```bash
MP4Box -add "video_3d.mp4:lang=en" -add "audio_atmos.mp4:lang=en" -new "Avatar_3D_VisionPro.mp4"
```

---

## 🔨 Building Locally

### Windows (Visual Studio / MSBuild)
```powershell
cd build/msvc14
msbuild.exe gpac.sln /maxcpucount /t:Rebuild /p:Configuration="Release - MP4Box_only" /p:Platform=x64
# Output: bin/x64/Release - MP4Box_only/MP4Box.exe
```

### Linux & macOS
```bash
./configure --static-bin
make -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)
# Output: bin/gcc/MP4Box
```

---

## 📄 License
GPAC is distributed under the GNU Lesser General Public License (LGPL) v2.1 or later. See [COPYING](COPYING) for details.
