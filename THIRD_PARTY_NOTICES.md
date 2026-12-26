# Third-party notices / 第三方声明

Use the notices for the components included in your platform build. Each component retains its own license. The Code2AE binary terms do not limit the rights granted by those licenses.

请按实际平台随附的组件查阅下列声明。第三方组件各自适用原许可证。Code2AE 的二进制许可不限制第三方许可证授予的权利。

## CLI and renderer / 命令行工具与渲染器

| Component | License or notice |
| --- | --- |
| Go runtime and standard library | [Go](references/LICENSE-Go.txt) |
| threepp | [threepp](references/licenses/threepp.txt) and [dependency notices](references/licenses/threepp-dependencies.txt) |
| GLFW | [GLFW](references/licenses/glfw.txt) |
| nlohmann/json | [JSON for Modern C++](references/licenses/nlohmann-json.txt) |
| QuickJS-NG | [QuickJS-NG](references/licenses/quickjs-ng.txt) |
| OpenSSL | [OpenSSL](references/licenses/openssl.txt) |
| Noto Sans SC, embedded on Windows and shipped as a font file on other platforms | [SIL Open Font License 1.1 and copyright notice](references/licenses/NotoSansSC-OFL.txt) |
| LLVM-MinGW runtime components | [LLVM-MinGW](references/licenses/llvm-mingw.txt) |

## Linux runtime libraries / Linux 运行库

| Library | Debian copyright and license notices |
| --- | --- |
| libgcc_s, libstdc++ | [libgcc-s1](references/licenses/linux-libgcc-s1.txt), [libstdc++6](references/licenses/linux-libstdc++6.txt), including the GCC Runtime Library Exception |
| libbsd, libmd | [libbsd0](references/licenses/linux-libbsd0.txt), [libmd0](references/licenses/linux-libmd0.txt) |
| X11 and XCB | [libX11](references/licenses/linux-libx11-6.txt), [libXau](references/licenses/linux-libxau6.txt), [libxcb](references/licenses/linux-libxcb1.txt), [libXdmcp](references/licenses/linux-libxdmcp6.txt) |
| X11 extensions | [libXcursor](references/licenses/linux-libxcursor1.txt), [libXext](references/licenses/linux-libxext6.txt), [libXfixes](references/licenses/linux-libxfixes3.txt), [libXi](references/licenses/linux-libxi6.txt), [libXinerama](references/licenses/linux-libxinerama1.txt), [libXrandr](references/licenses/linux-libxrandr2.txt), [libXrender](references/licenses/linux-libxrender1.txt) |

The [GPL v3](references/licenses/GPL-3.txt) and [LGPL v2.1](references/licenses/LGPL-2.1.txt) texts accompany the relevant component notices. See each notice for its applicable version and exceptions.

The Linux amd64 and arm64 builds ship the GCC runtime libraries from Debian 12, source package gcc-12 version 12.2.0-14+deb12u1. Obtain the corresponding source and build instructions from Debian's [source manifest](https://deb.debian.org/debian/pool/main/g/gcc-12/gcc-12_12.2.0-14+deb12u1.dsc), [upstream archive](https://deb.debian.org/debian/pool/main/g/gcc-12/gcc-12_12.2.0.orig.tar.gz) and [Debian patches and build rules](https://deb.debian.org/debian/pool/main/g/gcc-12/gcc-12_12.2.0-14+deb12u1.debian.tar.xz). An [archive of this source version](https://snapshot.debian.org/package/gcc-12/12.2.0-14%2Bdeb12u1/) is also available.

Code2AE packages the Linux shared libraries with a relative search path. The packaging step copies the resolved library file under its runtime name in the platform's `lib/` directory and runs `patchelf --force-rpath --set-rpath '$ORIGIN' FILE` on each copy.

上述链接提供 Linux 版随附的 GCC 运行库对应的源码、Debian 补丁和构建规则。打包时会将共享库复制到相应平台的 `lib/` 目录，并用上面的命令将库搜索路径设为相对路径。各组件适用的许可版本与例外条款以对应声明为准。
