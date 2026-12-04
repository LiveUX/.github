<div align="center">

# LiveUX

**Modern, Zero-Dependency UI Components & Multi-Stack Open-Source Libraries**

*Framework-agnostic, security-hardened interactive components and backend engines for **TypeScript / React / Next.js / Vite**, **Pure PHP 8.3+**, **Symfony UX**, **Go**, **Rust**, and **Pure HTML**.*

<p>
  <a href="https://github.com/LiveUX?tab=repositories"><img src="https://img.shields.io/badge/Open_Source-LiveUX_Ecosystem-0EA5E9?style=for-the-badge&logo=github&logoColor=white" alt="LiveUX Open-Source Ecosystem"></a>
  <img src="https://img.shields.io/badge/TypeScript-React%20%7C%20Next%20%7C%20Vite-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript, React, Next.js & Vite">
  <img src="https://img.shields.io/badge/PHP-8.3%2B%20%7C%20Symfony-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="Pure PHP 8.3+ & Symfony UX">
  <img src="https://img.shields.io/badge/Go-1.23%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go 1.23+">
  <img src="https://img.shields.io/badge/Rust-Zero--Dep-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Rust Zero-Dependency">
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="MIT License"></a>
</p>

</div>

---

## Philosophy

**LiveUX** builds production-ready open-source UI components, developer tools, and companion backend packages engineered to work cleanly across modern web stacks — without tying your project to a single framework or CSS library:

| Principle | What It Means for Your App |
| :--- | :--- |
| **Zero Framework & CSS Lock-In** | Built for **Vanilla HTML, TypeScript, React, Next.js, Vite, Vue, Svelte, Web Components, Pure PHP, Symfony UX, Laravel, Go, and Rust**. Multi-theme design (*Tailwind, Bootstrap 5, shadcn/ui, Material, macOS, Windows 11, VS Code, Notion, Minimal*) with Dark/Light mode and RTL out of the box. |
| **Protocol-First Architecture** | Clean OpenAPI specifications and executable conformance suites let the same UI components pair seamlessly with any supported backend language. |
| **Zero-Dependency Performance** | Lightweight native runtimes, minimal footprint, hybrid SSR/CSR ergonomics, and zero-backend interactive browser playgrounds. |
| **Security by Default** | Defense-in-depth across every implementation: constant-time CSRF verification, fail-closed authorization hooks, strict input & XSS sanitization, and hardened HTTP headers. |
| **Global & AI-Native** | Multi-language UI catalogs and documentation (12 languages including RTL) paired with bundled `SKILL.md` / `AGENTS.md` AI agent guidance. |

---

## Products & Packages

### LiveUX FileManager
*Multi-stack File Manager & Digital Asset Manager (DAM) suite — 9 themes, 6 SVG icon sets, 12 languages (RTL), 5 form picker variants, 9 WYSIWYG editors, built-in Canvas image editor, cloud storage adapters, and zero-backend browser playground.*

<p>
  <a href="https://liveux.github.io/file-manager-playground/"><img src="https://img.shields.io/badge/Live_Demo-Interactive_Playground-0EA5E9?style=flat-square&logo=githubpages&logoColor=white" alt="Live Playground"></a>
  <a href="https://www.youtube.com/watch?v=H2CAf0RiDd8"><img src="https://img.shields.io/badge/YouTube-14--Chapter_1080p_Showcase-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube Showcase"></a>
</p>

| Repository | Stack | Highlights | Status |
| :--- | :--- | :--- | :---: |
| [**`file-manager-playground`**](https://github.com/LiveUX/file-manager-playground) | Pure HTML · IndexedDB | Zero-backend live interactive playground on GitHub Pages | [![Live](https://img.shields.io/badge/Live-Demo-0EA5E9?style=flat-square)](https://liveux.github.io/file-manager-playground/) |
| [**`file-manager-js`**](https://github.com/LiveUX/file-manager-js) | TypeScript · React · Next · Vite · Web Components | Zero-dep UI core, form pickers, 9 editors & Node.js server | [![CI](https://github.com/LiveUX/file-manager-js/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-js/actions/workflows/ci.yml) |
| [**`file-manager-php`**](https://github.com/LiveUX/file-manager-php) | Pure PHP 8.3+ | Framework-agnostic PHP engine, optional PSR-7/14/15/16 & Flysystem | [![CI](https://github.com/LiveUX/file-manager-php/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-php/actions/workflows/ci.yml) |
| [**`file-manager-bundle`**](https://github.com/LiveUX/file-manager-bundle) | Symfony 6.4 / 7.x / 8.x | Native Symfony UX bundle, EasyAdmin 4/5, AssetMapper & Encore | [![Packagist](https://img.shields.io/packagist/v/liveux/file-manager-bundle?style=flat-square&color=0EA5E9)](https://packagist.org/packages/liveux/file-manager-bundle) |
| [**`file-manager-go`**](https://github.com/LiveUX/file-manager-go) | Go 1.23+ (`net/http`) | Zero-dep `http.Handler` (Gin/Echo/Chi/Fiber) + embedded demo UI | [![CI](https://github.com/LiveUX/file-manager-go/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-go/actions/workflows/ci.yml) |
| [**`file-manager-rs`**](https://github.com/LiveUX/file-manager-rs) | Rust (Zero-Dep) | Zero-dep core (Axum/Actix/Tower/Rocket/OpenDAL) + demo UI | [![CI](https://github.com/LiveUX/file-manager-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-rs/actions/workflows/ci.yml) |
| [**`file-manager-spec`**](https://github.com/LiveUX/file-manager-spec) | OpenAPI 3.1 · i18n · Icons | Canonical HTTP spec, 12×499 i18n JSON, 6 icon sets & conformance suite | [![CI](https://github.com/LiveUX/file-manager-spec/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-spec/actions/workflows/ci.yml) |
| [**`file-manager-demo`**](https://github.com/LiveUX/file-manager-demo) | Symfony Showcase | 4 full showcase apps (Symfony 6.4 LTS, 7.4 LTS, 8.1 AssetMapper & Encore) | ![Demos](https://img.shields.io/badge/Demos-4%20Apps-10B981?style=flat-square) |

### More Packages Coming Soon

> **LiveUX** is an actively growing open-source suite. Beyond FileManager, additional zero-dependency UI components, interactive form tools, and cross-stack libraries are on the roadmap under the `LiveUX` organization. Follow us to stay updated!

---

## Contributing & Community

All LiveUX repositories are open-source under the **MIT License**.

- **Contributing:** Issues, pull requests, translations, themes, and framework/storage adapters are always welcome — see `CONTRIBUTING.md` in each repository.
- **Security:** Report security vulnerabilities responsibly via GitHub Security Advisories — see `SECURITY.md` in each repository.
- **Documentation:** Every project ships with multi-language documentation and runnable examples.
