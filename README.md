# clang-format-static

Static builds of `clang-format` and `clang-tidy` for LLVM 21.1.8, 22.1.8, and 23.1.2.

## Downloads

Download an archive from the [latest release](../../releases/tag/latest):

- Ubuntu: x86_64 `.tar.gz`
- Windows: x86_64 and x86 `.zip`
- macOS: universal x86_64 + arm64 `.tar.gz` (macOS 12 or newer)

Each archive is named for its tool, platform, architecture, and LLVM version. `clang-tidy` archives contain the executable in `bin/` and Clang's built-in headers in `lib/clang/`. Preserve this directory layout after extracting the archive so `clang-tidy` can locate its resource headers. Add the extracted `bin/` directory to your `PATH`.

For useful project diagnostics, run `clang-tidy` from a directory containing `compile_commands.json`, or provide a compilation database with `-p <build-directory>`.
