Install the Lamda RED compiler to turn Drizzle (`.zz`) files into PNG and
editable draw.io XML on Windows, macOS, or Linux.

## Install from a release

Use the [platform-specific installation instructions](https://github.com/Asncodes-80/lamda_red#installation) for the
shell installer on Linux or macOS and the PowerShell installer on Windows. The
installers select x64 or ARM64, verify the release archive's SHA-256 checksum,
and install `lmdred` for your user account. You can also download and extract an
archive manually. [Compiler releases](https://github.com/Asncodes-80/lamda_red/releases)

Open a new terminal and verify that the command is available.

```sh
lmdred --version
lmdred --help
```

## Install from the Rust source

With Rust, Cargo, and native build tools installed, run this from the repository
root.

```sh
cargo install --path . --locked
```

Cargo places the executable in `~/.cargo/bin` or `%USERPROFILE%\.cargo\bin` on
Windows. Add that directory to PATH if needed.

## Fix common installation problems

| Symptom                                       | What to check                                                                                             |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `lmdred` is unavailable after installation    | Open a new terminal and check that the install directory is on PATH.                                      |
| Windows runs an older copy                    | Run `Get-Command lmdred -All` in PowerShell to see which copy takes precedence.                           |
| `link.exe not found` when building on Windows | Install the Visual Studio C++ build tools or follow the Windows GNU toolchain instructions in the README. |
| `no system fonts found`                       | Install a sans-serif font such as DejaVu Sans on minimal Linux systems.                                   |

Next, [compile your first diagram](https://github.com/Asncodes-80/lamda_red/wiki/Home#create-your-first-diagram).
