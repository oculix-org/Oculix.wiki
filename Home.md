# OculiX

![OculiX](https://img.shields.io/badge/OculiX-3.0.3-1f883d?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-4.10.0-5C3EE8?style=for-the-badge&logo=opencv)
![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-bundled-0085CA?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)
![Air-gap](https://img.shields.io/badge/air--gap-ready-555?style=for-the-badge)

> **OculiX looks at the screen the way a human does. No DOM, no accessibility API, no driver dependency.**

OculiX is the active fork of [SikuliX1](https://github.com/RaiMan/SikuliX1) (archived March 2026) — picking up 23 years of MIT-origin visual automation and bringing it to production-grade JVM tooling for regulated, legacy, and cross-platform environments where DOM-based tools cannot reach.

---

## Why OculiX

Most modern automation tools (Selenium, Appium, Playwright) need a DOM, an accessibility API, or a vendor driver. That covers maybe 60% of real software. OculiX covers the rest:

- 🏦 **ERP / CRM / PLM / GED packaged apps** — SAP, Oracle EBS, legacy banking thick clients
- 🖥️ **IBM mainframes** — 5250 / 3270 terminals
- 🏪 **Retail POS** — captured via VNC over SSH
- 📱 **Android device fleets** — 12+ via ADB, no proprietary cloud
- 🔀 **Hybrid flows** — Selenium handles the browser, OculiX handles the OS-native save dialog

Visual matching + OCR + VNC + ADB, all from the **same JVM library**. Free, MIT, no telemetry, no per-seat licence — see the [[Heritage]] page for the full MIT → MIT trajectory.

---

## 30-second example

**Maven dependency**:
```xml
<dependency>
    <groupId>com.sikulix</groupId>
    <artifactId>sikulixapi</artifactId>
    <version>3.0.3</version>
</dependency>
```

**Drive any screen from Java**:
```java
Screen s = new Screen();
s.click("login_button.png");
s.type("login_field.png", "admin");
s.wait("dashboard_logo.png", 10);
```

**Or from Jython (in the OculiX IDE)**:
```python
click("login_button.png")
type("login_field.png", "admin")
wait("dashboard_logo.png", 10)
```

Same code runs on Windows, macOS, Linux, and over VNC to remote machines.

---

## What's different from SikuliX1

| Area | SikuliX1 | OculiX |
|------|----------|--------|
| **OpenCV** | openpnp 4.5.4 (JNI) | [Apertix](https://github.com/oculix-org/Apertix) 4.10.0 (JNA) |
| **Java baseline** | 8+ | 17+ |
| **VNC** | Basic / broken | Full stack with TigerVNC + SSH tunnel |
| **SSH** | None | Embedded JSch tunnel for ADB / VNC |
| **Android** | Experimental | Production-ready (12+) |
| **OCR** | Tesseract only | PaddleOCR + Tesseract (pluggable, [bundled server](https://github.com/julienmerconsulting/paddleOCRServer-powered)) |
| **DPI / Retina** | None | 5-mode cascade matching pipeline |
| **Headless (`-r`)** | Broken in many cases | Fixed, tested, CI-enforced |
| **CI** | Travis CI, Java 11 | GitHub Actions, Java 17, multi-platform |
| **Recorder** | Legacy (NPE-prone) | Modern Recorder (beta), AI-assisted |
| **i18n** | Partial | 22 locales, native-reviewed via community |

> For SikuliX **core API documentation** (Region, Screen, Pattern, Match, OCR…), see [sikulix.github.io](https://sikulix.github.io). This wiki documents **what OculiX adds or changes**.

---

## Free, MIT, no commercial pitch

OculiX stays open-source MIT by design. The companion article [*"23 ans après le MIT, l'automatisation visuelle n'a plus besoin d'être commerciale"*](https://shiftopsolutions.com/blog-shift-op/posts-blog-sos/23-ans-aprs-le-mit-lautomatisation-visuelle-na-plus-besoin-dtre-commerciale) (in English: "23 years after MIT, visual automation no longer needs to be commercial") lays out the position. Concretely:

- **Bundled, not licensed**: OpenCV 4.10 (via Apertix), Tesseract, JSch, VNC, ADB — one jar, nothing else.
- **No agent**, no port to open, no cloud telemetry. Air-gap-ready by default.
- **MIT licence** — relevant for AI Act compliance, defense, biotech, healthcare, banking deployments.
- **No commercial fork**, no enterprise tier with paywalled features. The platform is one and the same for everyone.

---

## Ecosystem

OculiX is the JVM core. Around it:

- **[Operix](https://github.com/oculix-org/Operix)** — language wrappers (Node.js, Python, .NET) that bridge to the OculiX JVM core via a tiny JSON-RPC server. Same primitives, idiomatic API in each language.
- **[Apertix](https://github.com/oculix-org/Apertix)** — OpenCV JVM fork with Apple Silicon (`aarch64`) support, used by OculiX directly.
- **[paddleocr-server](https://github.com/julienmerconsulting/paddleOCRServer-powered)** — multi-language OCR HTTP server, bundled when PaddleOCR is preferred over Tesseract.
- **MCP server** (in this repo, `MCP/` module) — JSON-RPC over stdio / Streamable HTTP for QA frameworks (Robot Framework, pytest, Playwright) that prefer a thinner wire than legacy XML-RPC.

---

## Wiki Navigation

### Getting Started
- [[Build from Source]] — how to compile and run from source
- [[Architecture Overview]] — module layout (`API` / `IDE` / `MCP`), build flow

### What changed
- [[Differences from SikuliX]] — full feature-by-feature comparison
- [[Changelog]] — releases, PRs, contributor credits

### Features
- [[VNC Full Stack]] — remote desktop automation with embedded TigerVNC
- [[SSH Tunnel]] — ADB / VNC over SSH (JSch embedded)
- [[Android ADB]] — mobile automation (Android 12+)
- [[OCR Engines]] — PaddleOCR + Tesseract, pluggable
- [[DPI-Aware Matching Pipeline]] — 5-mode cascade for HiDPI / retina screens
- [[Headless Mode]] — running scripts via `-r` without a desktop

### Infrastructure
- [[OpenCV Migration]] — from openpnp JNI to Apertix JNA
- [[CI CD Infrastructure]] — GitHub Actions, multi-OS, Java 17
- [[IDE Modernization]] — Modern Recorder, theme foundation, monolith refactor

### About
- [[Heritage]] — MIT CSAIL 2003 → UIST 2009 → Raimund Hocke 2010–2023 → oculix-org March 2026

---

## Community

OculiX is community-driven and welcomes contributions of all sizes — bug reports, native i18n review, fork-and-fix PRs, design discussions.

**Active maintainers and contributors include**:
- [@RaiMan](https://github.com/RaiMan) — SikuliX1 creator, active on architecture discussions (issues [#291](https://github.com/oculix-org/Oculix/issues/291), [#277](https://github.com/oculix-org/Oculix/issues/277), …)
- [@julienmerconsulting](https://github.com/julienmerconsulting) — current maintainer, OculiX direction
- Native i18n reviewers: [@issaojr](https://github.com/issaojr) (pt_BR), [@tcc](https://github.com/tcc) (zh_TW), [@peixuana](https://github.com/peixuana) (zh_CN), [@yash-biswakarma](https://github.com/yash-biswakarma) (hi), [@yunosan007](https://github.com/yunosan007) (ja), [@chapterjason](https://github.com/chapterjason) (de)
- Bug hunters & fixers: [@micves](https://github.com/micves), [@adriancostin6](https://github.com/adriancostin6), [@robserm](https://github.com/robserm), [@nishantsir57](https://github.com/nishantsir57), [@roboraptor](https://github.com/roboraptor)

**Where to discuss**:
- [GitHub Issues](https://github.com/oculix-org/Oculix/issues) — bugs, feature requests, design
- [Discussions](https://github.com/oculix-org/Oculix/discussions) — questions, ideas, show & tell
- See [[Heritage]] for the full lineage and acknowledgements

---

## External resources

- 🌐 **Public docs site**: [oculix.org](https://oculix.org) (Astro Starlight, EN + FR)
- 📰 **Articles**: [shiftopsolutions.com — OculiX series](https://shiftopsolutions.com)
- 📬 **Newsletter**: [La Guilde — by Jean-François Fresi](https://laguilde.substack.com) (relays OculiX posts to the French QA community)
- 🏷️ **Releases**: [GitHub Releases](https://github.com/oculix-org/Oculix/releases)
- 🛒 **Maven Central**: `com.sikulix:sikulixapi:3.0.3`
