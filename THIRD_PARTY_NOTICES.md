# Third-party notices — BatoHub ReShade 0.8.4.0

This notice accompanies BatoHub ReShade 0.8.4.0. The MIT license below applies only to original BatoHub contributions for which the maintainer holds the necessary rights. Third-party code, assets and portions of combined shaders remain subject to their respective terms.

## BatoHub original contributions

```text
MIT License

Copyright (c) 2026 Vadym Surdov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## AMD FidelityFX Contrast Adaptive Sharpening (CAS)

- Copyright (c) 2017-2019 Advanced Micro Devices, Inc.
- License: MIT; the original permission notice is present in the combined `.fx` shader variants.
- Upstream: https://github.com/GPUOpen-Effects/FidelityFX-CAS
- ReShade port: SLSNe (https://gist.github.com/SLSNe/bbaf2d77db0b2a2a0755df581b3cf00c).
- Adaptations credited in the packaged code: Marty McFly, OopyDoopy, Lord of Lunacy and CeeJay.dk.
- The BatoHub variants adapt the SweetFX implementation for Gamescope and combine it with other effects. The MIT notice does not supersede the separate licenses of those effects or their dependencies.

Original AMD notice from the supplied archive:

```text
Copyright (c) 2017-2019 Advanced Micro Devices, Inc. All rights reserved.
-------
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:
-------
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.
-------
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE
```

## SweetFX adaptations and lookup textures

- Project: https://github.com/CeeJayDK/SweetFX
- License: https://github.com/CeeJayDK/SweetFX/blob/master/LICENSE
- Vibrance: Christian Cann Schuldt Jensen (CeeJay.dk), adapted from SweetFX's `Vibrance.fx` as credited in the combined shader source.
- CAS reference: https://github.com/CeeJayDK/SweetFX/blob/master/Shaders/SweetFX/CAS.fx
- The following renamed assets match the upstream Git blob IDs exactly:

| Packaged file | SweetFX file | Git blob SHA-1 |
|---|---|---|
| `SMAAProbe_Area_v062.png` | `Textures/SweetFX/AreaTex.png` | `d0184f77e7834b5ab8a7fabb42efce57c4c9ff12` |
| `SMAAProbe_Search_v062.png` | `Textures/SweetFX/SearchTex.png` | `8d3dd964c9f0de3ea9d029c26e9be812a9b2dc62` |

The SweetFX MIT notice is reproduced below. NVIDIA FXAA is separately licensed as described below.

```text
The MIT License (MIT)

Copyright (c) 2014 CeeJayDK

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## SMAA — Enhanced Subpixel Morphological Antialiasing

- Upstream: https://github.com/iryoku/smaa
- SweetFX reference: https://github.com/CeeJayDK/SweetFX/blob/master/Shaders/SweetFX/SMAA.fxh
- Files: `SMAAProbe_v062.fxh`, and the associated AreaTex/SearchTex lookup textures listed above.
- The packaged shader header differs from the current SweetFX header; its original MIT-style notice, including the binary-distribution clarification, is retained. The lookup textures match SweetFX exactly.

Original SMAA notice from the supplied archive:

```text
/**
 * Copyright (C) 2013 Jorge Jimenez (jorge@iryoku.com)
 * Copyright (C) 2013 Jose I. Echevarria (joseignacioechevarria@gmail.com)
 * Copyright (C) 2013 Belen Masia (bmasia@unizar.es)
 * Copyright (C) 2013 Fernando Navarro (fernandn@microsoft.com)
 * Copyright (C) 2013 Diego Gutierrez (diegog@unizar.es)
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * this software and associated documentation files (the "Software"), to deal in
 * the Software without restriction, including without limitation the rights to
 * use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
 * of the Software, and to permit persons to whom the Software is furnished to
 * do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software. As clarification, there
 * is no requirement that the copyright notice and permission be included in
 * binary distributions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 */
```

## ReShade shader headers

Upstream: https://github.com/crosire/reshade-shaders/tree/slim

| File | Upstream Git blob SHA-1 | Status |
|---|---|---|
| `ReShade.fxh` | `e12b5ba6de615f74f20bc98064f7cc1a400b0121` | Exact match; SPDX: CC0-1.0 |

CC0 legal text: https://creativecommons.org/publicdomain/zero/1.0/legalcode

`ReShadeUI.fxh` is no longer distributed in this package. No packaged shader includes it.

## NVIDIA FXAA 3.11 — SDK v1.2

- Author: Timothy Lottes / NVIDIA Corporation.
- File: `BatoHub_FXAA311.fxh`, an unmodified copy of `FXAA3_11.h` from a mirror of NVIDIA GameWorks D3D Samples: https://github.com/eiketinen/D3DSamples/blob/master/samples/FXAA/src/FXAA3_11.h
- Git blob SHA-1: `5f3326f6858ecca08d18bde89daa9482966c8c7e`.
- SHA-256: `3ba17a57c263a45f6af7d6720d8cfc4e853bcc70cd15d4a7c0d39a5d1e798a5d`.
- License: BSD-3-Clause-style terms as written in the SDK header. Preserve the original notice, conditions and disclaimer. The original NVIDIA repository was not available for independent verification; the supplied file matches the mirror exactly.
- The older SweetFX FXAA header is not included in this release. Twenty combined shader variants now include the dedicated SDK header. The PC/HLSL3 preprocessed code was compared and is identical.

Original SDK notice:

```text
Copyright (c) 2014, NVIDIA CORPORATION. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
* Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.
* Neither the name of NVIDIA CORPORATION nor the names of its
contributors may be used to endorse or promote products derived
from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS ``AS IS'' AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE COPYRIGHT OWNER OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## BatoHub LUT — generator provenance verified

`ReShadeLooks_v060.png` (256 × 48, RGBA) is generated procedurally by the historical BatoHub/ReShade Manager script `install_lut_v060.py`, functions `grade()` and `png_bytes()`. The generator uses three mathematical RGB transforms (Warm, Cold, Teal & Orange), Python `struct` and `zlib`, and no input images. Running only these two functions reproduced the packaged PNG byte-for-byte.

- PNG SHA-256: `65ccef74f2e5c2e713e1e2b9bce798ceb52a4fd9352f806c825d4ab82b779721`
- Decompressed PNG scanlines SHA-256: `3b5f0506f375b385238b73b505d423d0d9e1239a149f14cdb6c41ceaab328aa1`

The procedural origin is documented above. Original BatoHub contributions are licensed under MIT as stated in this notice. Preserve the generator with the project sources.

## Release verification

- The SDK header is distributed unchanged with its original notice.
- The package excludes the legacy FXAA header and ReShadeUI.fxh. Existing installations may retain shared copies; they are not part of this distribution.
- The original AMD, SweetFX, SMAA and ReShade notices remain in place.
- The LUT is generated by the project, as documented above.
- Runtime effects, local migration and rollback were tested on the maintainer's Batocera installation. Online installation and distribution testing remain pending. The maintainer has approved MIT for original contributions subject to holding the necessary rights.
