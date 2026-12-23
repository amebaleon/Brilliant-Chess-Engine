# !! (Brilliant) 1.1

A UCI chess engine for Windows x64 by **amebaleon**. The executable includes the project's own trained NNUE evaluation network. You can use it offline with a UCI-compatible chess GUI.

## Installation

1. [Download Brilliant-1.1-Windows-x64-AVX2.zip](https://github.com/amebaleon/Brilliant-Chess-Engine/raw/refs/heads/release-1.1/Brilliant-1.1-Windows-x64-AVX2.zip) or read the [v1.1 release notes](https://github.com/amebaleon/Brilliant-Chess-Engine/releases/tag/v1.1). GitHub's automatic source archives contain only the repository documents.
2. Extract the ZIP. Keep the license, notices and data attribution files with the executable.
3. In your chess GUI, add a UCI engine and select `Brilliant-1.1.exe`.
4. Set **Threads** and **Hash** in the GUI. For a reproducible starting configuration, use one thread, 64 MiB of hash and Ponder off.

**Requirements** — Windows x64 and a CPU supporting AVX2 and POPCNT. No separate network file is required.

## Testing

The Windows build was tested under Wine 10 on Linux with 1, 2 and 4 threads. Native Windows compatibility has yet to be verified. Please include your GUI, CPU, engine settings and a position or game record when reporting an issue. Remove personal information from logs.

## Development and license

OpenAI Codex wrote substantial portions of the engine and experiment code under the developer's direction. The NNUE was trained by this project using Test80 data. See the release archive for attribution and the data transformation specification.

Distributed as closed-source freeware. Engine testing, tournaments and publication of results are permitted. See `LICENSE.txt` and `THIRD_PARTY_NOTICES.txt` in the release package for the full terms. Third-party components retain their respective licenses.

© 2026 amebaleon.
