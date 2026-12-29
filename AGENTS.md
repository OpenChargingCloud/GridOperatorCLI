# AGENTS.md

Working notes for coding agents. What the program is and how it is run is in [README.md](README.md), systemd in
[docs/systemd.md](docs/systemd.md); this file says what is easy to get wrong when changing it.

## Where things are

This repository is a thin program around submodules. `GridOperatorCLI/Program.cs` is nearly all of its own code;
most changes belong in one of the libraries below `libs/`.

| | |
|---|---|
| `GridOperatorCLI/` | the program: start, banner, prompt. Assembly `cloud.charging.open.GridOperator` |
| `libs/GridOperator` | the grid operator: backend, JSON API, OpenADR 3 VTN, commands, web interface, tests |
| `libs/WWCP_Node` | what every node of the family shares: sign-in, connections, SSH, NTS, DNS, command line, web components |
| `libs/WWCP_POI` | POI 3: the grid operator, its grid connection points, change sets |
| `libs/WWCP_OpenADR` | the data structures of OpenADR 3 |
| `libs/WWCP_Core`, `Hermod`, `Styx`, `Norn`, `Urdr` | WWCP, networking (HTTP, SSH, DNS, TLS), base library, time (NTP/NTS), time stamps (RFC 3161) |
| `libs/COSE.NET`, `DCC.NET`, `MetrologicalCBOR.NET`, `TOTP.NET` | what WWCP_POI, WWCP_Core and Hermod need beside them: signatures in CBOR, digital calibration certificates, CBOR, one-time passwords |

- Most submodules have an `AGENTS.md` of their own: read it before you change one.
- The libraries reference each other as siblings (`..\..\Hermod\...`), so they build only inside a superproject.
- Everything but `libs/GridOperator` is shared with other nodes (RoamingHubCLI, LocalControllerCLI, ...). A change
  there reaches all of them: keep it general, and put what only a grid operator needs into `libs/GridOperator`.
- Commands belong in `libs/GridOperator/GridOperator/CommandLine/`, not in the program: SSH and the tests use them too.

## Build and run

Needs the .NET 11 SDK and Node.js 22 or newer (CI uses 24). On Windows, turn on `core.longpaths` before cloning.

```bash
git submodule update --init --recursive
dotnet build GridOperatorCLI.slnx --configuration Release
```

- The build runs `npm ci` and webpack for the web interface when its inputs changed, and embeds the result.
  `-p:SkipFrontendBuild=true` builds the backend alone.
- `./run.sh` starts the last **Debug** build, without building; `--help` lists the switches.
- A run writes `accounts/`, `certificates/`, `logs/`, `ssh/`, `gridOperator/`, `openADR/`, `configuration.json` and
  `known-servers.json` at the root. They hold private keys and password hashes: never commit, print or delete them.
  For a trial run, point `--accounts`, `--config`, `--certificates` and `--log-file` at a temporary directory and
  use ports of its own, as the start test in [`ci.yml`](.github/workflows/ci.yml) does.
- `updateAndBuild.sh` moves every submodule to the tip of its `master`. Do not use it just to build.

## Test

Build first, then test what you touched:

```bash
dotnet test libs/GridOperator/GridOperatorTests/GridOperatorTests.csproj --configuration Release --no-build
dotnet test libs/WWCP_Node/WWCP_Node_Tests/WWCP_Node_Tests.csproj --configuration Release --no-build
```

One test: add `--filter "FullyQualifiedName~VENTunnelTests"`.

The web interfaces, each in its own directory (`npm --prefix <dir> ...`):

```bash
npm --prefix libs/GridOperator/GridOperator/Frontend run typecheck
npm --prefix libs/GridOperator/GridOperator/Frontend run typecheck:test
npm --prefix libs/GridOperator/GridOperator/Frontend test
```

`@node/...` in the grid operator's web interface is `libs/WWCP_Node/Frontend/src`. The same three for `libs/WWCP_Node/Frontend`, after an `npm ci` there: the build does not install its packages.

Everything, as the nightly runs it:

```bash
dotnet test GridOperatorCLI.slnx --configuration Release --no-build --filter "TestCategory!=LiveDNS&TestCategory!=External&TestCategory!=LiveNetwork"
```

- `WWCP_OpenADR_Tests` is not in the solution: run its project by itself.
- `scripts/endToEnd.sh` sends a limit to three local controllers over HTTP, WebSocket and SSH. It needs Release
  builds of this repository and of `../LocalControllerCLI`.
- Many tests open real ports and wait for real time. Never run two full runs at once, and rerun a failed timing
  test alone before calling it a regression - and say that you did.
- Tests of a grid operator derive from `AGridOperatorTests`: a directory of its own for each, and signed-in clients.
- In tests, take ports from `TestPorts` of `WWCP_Node_TestKit`, and wait for a condition with a deadline rather
  than for a fixed time: connection changes, for one, are told on a thread of their own.

## Code style

Follow the file you are in. In C#:

- the AGPL header and `#region Usings` at the top, `#region` around members, and a blank line after an opening
  and before a closing brace of a type or a method;
- .NET type names (`String`, `Boolean`, `Int32`), parameters in PascalCase, locals in camelCase;
- declarations and named arguments aligned in columns;
- XML documentation on members. Comments say why, in plain English sentences;
- JSON with Newtonsoft (`JObject`, `JProperty`); nullable reference types are on.

Files are checked out with CRLF on Windows. Keep a file's line endings: Git Bash's `sed -i` turns them into LF.

## Dependencies

- TypeScript stays at 6.0.x, and `@types/node` in `libs/WWCP_Node/Frontend` at 24.x, whatever `npm outdated` says.
- `libs/Styx`, `COSE.NET`, `DCC.NET`, `MetrologicalCBOR.NET` and `TOTP.NET` keep their NuGet versions in their
  `Directory.Packages.props`, every other project in its `.csproj`.
- MetrologicalCBOR.NET is here once: `Directory.Build.props` points COSE.NET at `libs/MetrologicalCBOR.NET`, not at
  the copy it carries as a submodule of its own.

## Commits and submodules

- Commit and push only when asked to. Commits are signed: if signing fails, say so, and never use
  `--no-gpg-sign`.
- Commit and push inside the submodule first, then the new gitlink here. A gitlink must be on `master` of every
  remote the submodule has, or nobody else can clone this.
- Push to every configured remote (`git remote`), not only to `origin`, and check with `git ls-remote`.
- Advance a gitlink only after a green full run, and never past a commit whose own tests fail. The message says
  what each submodule brings: `Submodules advanced: WWCP_Node to a2f4141, whose ...`.
- Submodules are worked on elsewhere at the same time. Fast-forward only, never force-push, and leave changes
  alone that you did not make.
