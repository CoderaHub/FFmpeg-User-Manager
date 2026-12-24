# Licensing and intellectual property

The original FFmpeg User Manager code and documentation are distributed under the [MIT License](../LICENSE). Personal and commercial use, modification and distribution are permitted. Retain the copyright and permission notices in copies or substantial portions. The software comes without warranty.

See [NOTICE](../NOTICE) for attribution and [third-party notices](../THIRD-PARTY-NOTICES.md) for runtime terms. The [previous Apache license](../LICENSES/Apache-2.0.txt) remains available for material distributed under those terms.

## Third-party components review

| Component | How it is used | Bundled in this repository / release package? | Its license and obligations |
|---|---|---|---|
| FFmpeg (`ffmpeg.exe`, `ffprobe.exe`, DLLs) | Started as a separate process with argument arrays; Full defaults to its verified bundled runtime | **Full: Yes. Lite: No.** Full package uses the exact Gyan `Gyan.FFmpeg.Shared` 9.0.2 x64 build. Lite relies on configured/system FFmpeg. The app may also install/update FFmpeg through the previously consented WinGet flow. | This exact build reports **GPL-3.0** (`--enable-gpl --enable-version3`) and preserves its original GPLv3 text and Gyan README in Full. The runtime has separate terms; these do not relicense the application source. Source commit and actual `-buildconf` output are recorded in generated `External-Libraries/FFmpeg/SOURCE.txt`. See <https://ffmpeg.org/legal.html> and [`THIRD-PARTY-NOTICES.md`](../THIRD-PARTY-NOTICES.md). |
| Windows Package Manager (`winget`) | Optional installer helper, started as a separate program | No (part of Windows) | Microsoft's terms |
| PowerShell 5.1 / 7.x | Runtime | No | Microsoft's terms (Windows PowerShell) / MIT (PowerShell 7) |
| Icons | Unicode characters drawn by the terminal's own font; no image files | No assets exist | Nothing to attribute |
| Screenshots in `docs/images/` | Captured from the running application | Part of the documentation (MIT) | The terminal fonts used for the capture (DejaVu Sans Mono, Noto Color Emoji) are not included in the repository |
| Assimp 6.0.5 and runtime dependencies (LLVM libc++/libunwind, minizip, bzip2, zlib-ng-compat) | Bundled CLI and required runtime DLLs for OBJ-to-GLB | **Full: Yes. Lite: No.** Versions, package checksums and runtime inventory are in [`External-Libraries/manifest.json`](../External-Libraries/manifest.json); full original license texts ship in Full under `External-Libraries/Assimp/licenses/`. | Assimp BSD-3-Clause; LLVM Apache-2.0 WITH LLVM-exception; minizip/zlib-ng zlib license; bzip2 permissive license. |

The Assimp runtime tree was reviewed package by package for license compatibility, dependency edges and original license texts. Its listed licenses are permissive and the full texts/attribution are shipped in Full. FFmpeg is copyleft GPL-3.0 in this exact build; the owner-approved Full packaging workflow includes the upstream license, Gyan attribution/readme, source revision and actual build configuration. FFmpeg retains its own license. The FFmpeg project publishes licensing guidance at <https://ffmpeg.org/legal.html>; this documentation is an inventory, not legal advice. Future updates/distribution must follow sections 8, 8.1 and 8.2 of [AGENTS.md](../AGENTS.md), and maintainers must verify that corresponding-source obligations are met before official distribution.

## Rules for contributors and AI agents

Summarized from [AGENTS.md](../AGENTS.md), sections 8-8.2:

* Never delete or weaken `LICENSE`, `NOTICE`, copyright lines or a third party's required notices.
* Before adding a dependency (library, font, icon set, image, script) or shipping a release, check **license compatibility**, add the **third-party notice** and satisfy the
  **copyright/attribution** terms of that license. Permissive licenses (MIT, BSD, Apache-2.0) fit; copyleft licenses (GPL/AGPL/LGPL) need an owner decision first.
* Full Edition is an explicit owner-approved exception to the no-unapproved-copyleft rule; it must retain the exact FFmpeg license/source/configuration information. Lite excludes runtime binaries.
* Both Full and Lite archives carry the root `LICENSE`, `NOTICE`, and `THIRD-PARTY-NOTICES.md`; Full additionally carries original runtime license texts.
* Per-file copyright headers are not required for project-authored code. Third-party files keep their own notices and license terms.
