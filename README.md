# Claire Novotny

Software architect and hands-on engineer in Brooklyn. I turn hard software problems into working systems — drawn to performance, scale, security boundaries and the developer tools other engineers build on. When something breaks, I like finding the root cause and fixing it at the source.

[LinkedIn](https://www.linkedin.com/in/clairernovotny)

---

## Active

### Identity, security & MCP

- **[Connector for M365](https://github.com/novotnyllc/m365mcp)** — Two pieces on Cloudflare Workers for connecting Model Context Protocol (MCP) clients to Microsoft Entra-protected APIs: a reusable OAuth proxy and a Microsoft 365 connector for Outlook, Teams, OneDrive and SharePoint. Each person chooses what a client can do (for example, saving an Outlook draft without permission to send), separate Entra app registrations enforce access levels, Microsoft tokens stay encrypted on the server, and the Worker authenticates to Entra with Cloudflare OIDC federated credentials instead of a stored client secret. [Docs](https://novotnyllc.github.io/m365mcp/) · [Threat model](https://novotnyllc.github.io/m365mcp/security/threat-model/)
- **[Lightroom MCP server](https://github.com/novotnyllc/lr-mcp-cloudflare)** — Remote OAuth 2.1 MCP server for Adobe Lightroom cloud catalogs on Cloudflare Workers, isolating each user's Adobe tokens in a dedicated per-account SQLite Durable Object (`LrVault`) so credentials stay server-side.
- **[NEAR AI Private Bridge](https://github.com/novotnyllc/nearai-private-bridge)** — Local verifier running in an Apple Container Linux guest that connects OpenCodex and Codex CLI to TEE-hosted NEAR AI models. Verifies Intel TDX / AMD SEV-SNP and NVIDIA GPU hardware attestation before sending prompts, and validates a signed receipt before releasing replies.

### AI agent tooling & plugin marketplace

Published for both **Claude Code** and **Codex** via **[novotnyllc/marketplace](https://github.com/novotnyllc/marketplace)**:

| Plugin | What it does |
|---|---|
| **[Railyard](https://github.com/novotnyllc/railyard)** | Delivery workflows, multi-model independent code review, merge-policy checks and end-to-end verification where the code actually runs. [railyard.express](https://railyard.express) |
| **[Roundhouse](https://github.com/novotnyllc/roundhouse)** | Fleet readiness and machine administration for agent hosts — inventory, plugin parity, dotfiles, auth checks, SSH diagnosis and UniFi tooling. |
| **[Tart Xcode Runner](https://github.com/novotnyllc/tart-xcode-runner)** | Runs Xcode builds and XCUITests in disposable [Tart](https://tart.run) macOS VMs cloned from a golden image so UI tests never hijack your screen or touch your host keychain. |
| **[dotnet-artisan](https://github.com/novotnyllc/dotnet-artisan)** | Agent skills and specialist guidance for modern C# and .NET across Claude Code, Codex and GitHub Copilot CLI. |
| **[agent-utilities](https://github.com/novotnyllc/agent-utilities)** | Standalone craft skills for CLI design, browser automation, Instruments profiling, CAD over MCP, skill auditing and local diagnostics. |

### Open-source libraries, investigations & active work

- **[Humanizer](https://github.com/Humanizr/Humanizer)** *(Maintainer)* — Dates, numbers, enums and durations as readable text for .NET, with over 1.3 billion NuGet downloads. In 2026 I rebuilt its localization with AI coding agents working inside repository review gates: cited locale data files, Roslyn source generators and shared language engines, bringing 87 languages into one package in the upcoming Humanizer 4.
- **[NuGet Package Explorer](https://github.com/NuGetPackageExplorer/NuGetPackageExplorer)** & **[nuget.info](https://nuget.info)** *(Maintainer)* — Inspect any NuGet package on desktop or in the browser, linked from every package page on NuGet.org. Includes Source Link and deterministic-build health checks.
- **[Zeroconf](https://github.com/novotnyllc/Zeroconf)** *(Created & maintain)* — Bonjour and mDNS service discovery for .NET, with native iOS and Mac Catalyst targets. Ships inside Visual Studio.
- **[WiZ 1.39.4 Disconnect Recovery](https://github.com/novotnyllc/wiz-1394-fix)** — Root-cause diagnosis and local Python SoftAP recovery tool for WiZ bulbs dropping off Wi-Fi every hour on firmware 1.39.4 — traced to older Bluetooth Mesh pairing state (`pairInfo[1] != 0`) and fixed without a firmware downgrade.
- **[Ooh Bubbles](https://oohbubbles.com)** *(In active development · source private)* — Real-time soap-bubble physics and spectral thin-film optics in the browser: a Rust and WebAssembly engine rendered with WebGPU and a WebGL2 fallback. Also an ongoing testbed for directing AI coding agents on hard numerical systems, holding changes to conservation tests against published physics, GPU profiling and visual regression checks.

---

## Design & concepts

- **[Lexicon](https://github.com/novotnyllc/Lexicon)** — A semantic color vocabulary for code: eleven meaning-based categories across ten coordinated dark themes, with a Twilight theme for C# in Visual Studio. [Design site](https://novotnyllc.github.io/Lexicon/)

---

## Past — earlier work & former maintainership

| Project | Role & history |
|---|---|
| **[Sign CLI](https://github.com/dotnet/sign)** | Created as SignService in 2016 to automate Rx.NET releases, ran it as the .NET Foundation's signing service, then productized it into a supported Microsoft product on the NuGet team for Authenticode, NuGet, VSIX and ClickOnce signing with Azure Key Vault and Artifact Signing. |
| **[MSBuild.Sdk.Extras](https://github.com/novotnyllc/MSBuildSdkExtras)** | Created. Multi-targeting and extra platform support for SDK-style .NET projects. |
| **[Deterministic Builds](https://github.com/clairernovotny/DeterministicBuilds)** | Created. Guide and examples for reproducible .NET builds. |
| **[Rx.NET](https://github.com/dotnet/reactive)** | Former maintainer. Reactive Extensions for .NET. |
| **[Refit](https://github.com/reactiveui/refit)** | Former maintainer. Automatic type-safe REST libraries for .NET. |
| **[Bouncy Castle](https://github.com/novotnyllc/bc-csharp)** *(portable .NET)* | Former maintainer. Packaged the Bouncy Castle cryptography library as a portable .NET library. |
| **[xUnit.net device runners](https://github.com/xunit/devices.xunit)** & **[Visual Studio adapter](https://github.com/xunit/visualstudio.xunit)** | Created the xUnit.net device runners for Xamarin (now archived); earlier helped maintain the Visual Studio test adapter. |

---

First-named inventor, [U.S. Patent 12,111,957, Software Provenance Validation](https://patents.google.com/patent/US12111957B2/en) · Former Executive Director of the .NET Foundation · Microsoft MVP (2014–2020) and Regional Director (2018–2020)
