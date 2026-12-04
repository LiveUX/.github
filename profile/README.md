<div align="center">

# LiveUX

**Modern, Zero-Dependency UI Components & Digital Asset Management Ecosystem**

*One canonical HTTP/UI protocol — native, framework-agnostic packages for **TypeScript / React / Next.js / Vite**, **Pure PHP 8.3+**, **Symfony UX**, **Go**, **Rust**, and **Pure HTML**.*

<p>
  <a href="https://liveux.github.io/file-manager-playground/"><img src="https://img.shields.io/badge/Live_Demo-Interactive_Playground-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Interactive Playground"></a>
  <a href="https://github.com/LiveUX/file-manager-js"><img src="https://img.shields.io/badge/TypeScript-React%20%7C%20Next%20%7C%20Vite-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript, React, Next.js & Vite"></a>
  <a href="https://github.com/LiveUX/file-manager-php"><img src="https://img.shields.io/badge/PHP-8.3%2B%20%7C%20Symfony-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="Pure PHP 8.3+ & Symfony UX"></a>
  <a href="https://github.com/LiveUX/file-manager-go"><img src="https://img.shields.io/badge/Go-1.23%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go 1.23+"></a>
  <a href="https://github.com/LiveUX/file-manager-rs"><img src="https://img.shields.io/badge/Rust-Zero--Dep-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Rust Zero-Dependency"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="MIT License"></a>
</p>

</div>

---

## Philosophy

**LiveUX** builds high-performance, security-hardened open-source UI and Digital Asset Management (DAM) libraries that work **anywhere** — from zero-backend static HTML and modern JS frameworks to Pure PHP, Symfony UX, Go, and Rust backends — guided by five core engineering principles:

| Principle | What It Means for Your App |
| :--- | :--- |
| **Zero Framework & CSS Lock-In** | Drop into **Vanilla HTML, React, Next.js, Vite, Vue, Svelte, Web Components, Pure PHP, Symfony, Laravel, Go, or Rust**. Ships with **9 built-in themes** (*Tailwind, Bootstrap 5, shadcn/ui, Material, macOS, Windows 11, VS Code, Notion, Minimal*), Dark/Light mode, and full RTL — no forced CSS framework. |
| **One Canonical OpenAPI 3.1 Protocol** | Every frontend and backend speaks the same HTTP/JSON/Media contract verified by our executable conformance suite ([`file-manager-spec`](https://github.com/LiveUX/file-manager-spec)). Mix and match any frontend with any backend seamlessly. |
| **Zero-Dependency Performance** | Lightweight native DOM runtime, instant client/server hybrid caching, chunked resumable uploads, Canvas image editing, and zero-backend IndexedDB playground support. |
| **Security by Default** | Path & symlink confinement, constant-time CSRF verification, fail-closed authorization hooks, SVG XSS sanitization, `CSP: sandbox` inline previews, and HMAC-SHA256 expiring share links across every language. |
| **12 Languages & AI-Native Docs** | Full **12-language UI** (`ar`, `de`, `en`, `es`, `fr`, `it`, `ja`, `nl`, `pl`, `pt`, `tr`, `zh_CN` — 499-key parity + Arabic RTL), **12-language documentation** across all repositories, and bundled `SKILL.md` / `AGENTS.md` AI skills. |

---

## Ecosystem Repositories

### Frontend, Live Playground & Protocol Specification

| Repository | Stack / Package | Description | Status |
| :--- | :--- | :--- | :---: |
| [**`LiveUX/file-manager-playground`**](https://github.com/LiveUX/file-manager-playground) | Pure HTML · IndexedDB · GitHub Pages | **Zero-backend interactive demo** — test all 9 themes, 6 SVG icon sets, 12 languages (RTL), all 5 Form Picker variants + reorderable gallery, Canvas Image Editor, and SEO/Focal Point modal live in your browser. | [![Live Demo](https://img.shields.io/badge/Live-Playground-0EA5E9?style=flat-square)](https://liveux.github.io/file-manager-playground/) |
| [**`LiveUX/file-manager-js`**](https://github.com/LiveUX/file-manager-js) | `@liveux/file-manager` · TS / React / Next / Vite / Web Components | Zero-dependency TypeScript UI core, React & Next.js App Router integrations, Custom Elements, 9 WYSIWYG editor adapters, IndexedDB transport, and built-in Node.js Web-Standard server handler. | [![CI](https://github.com/LiveUX/file-manager-js/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-js/actions/workflows/ci.yml) |
| [**`LiveUX/file-manager-spec`**](https://github.com/LiveUX/file-manager-spec) | `@liveux/file-manager-spec` · OpenAPI 3.1 | Canonical HTTP/JSON/Media protocol specification, 12×499 i18n JSON catalogs, 6 SVG icon sets, and executable HTTP & Security conformance test suite. | [![CI](https://github.com/LiveUX/file-manager-spec/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-spec/actions/workflows/ci.yml) |

### Framework-Agnostic Backends (PHP, Go, Rust)

| Repository | Stack / Package | Description | Status |
| :--- | :--- | :--- | :---: |
| [**`LiveUX/file-manager-php`**](https://github.com/LiveUX/file-manager-php) | `liveux/file-manager-php` · Pure PHP 8.3+ | Zero-dependency framework-agnostic PHP backend for standalone PHP, Laravel, Slim, Mezzio, CodeIgniter 4, or WordPress. Optional PSR-7/14/15/16 & Flysystem (S3, R2, GCS, Supabase, MinIO, SFTP) bridges, plus `renderHtml()` / `renderPickerHtml()` helpers. | [![CI](https://github.com/LiveUX/file-manager-php/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-php/actions/workflows/ci.yml) |
| [**`LiveUX/file-manager-go`**](https://github.com/LiveUX/file-manager-go) | `github.com/LiveUX/file-manager-go` · Go 1.23+ | Zero-dependency `net/http` `http.Handler` (Gin, Echo, Chi, Fiber compatible) with full 20-action protocol parity, streaming ZIP, HMAC share links, embedded 12-lang i18n (`//go:embed`), and built-in interactive demo UI. | [![CI](https://github.com/LiveUX/file-manager-go/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-go/actions/workflows/ci.yml) |
| [**`LiveUX/file-manager-rs`**](https://github.com/LiveUX/file-manager-rs) | `liveux-file-manager` · Rust (Zero-Dep) | Zero-dependency Rust core compatible with Axum, Actix-web, Tower, Rocket, and OpenDAL — pure-Rust SHA-256/HMAC share links, CRC-32 ZIP, full 20-action parity, 12 embedded languages (`include_str!`), and built-in demo UI. | [![CI](https://github.com/LiveUX/file-manager-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/LiveUX/file-manager-rs/actions/workflows/ci.yml) |

### Symfony UX Ecosystem

| Repository | Stack / Package | Description | Status |
| :--- | :--- | :--- | :---: |
| [**`LiveUX/file-manager-bundle`**](https://github.com/LiveUX/file-manager-bundle) | `liveux/file-manager-bundle` · Symfony 6.4 / 7.x / 8.x | Full-featured native **Symfony UX** bundle with TwigComponent, LiveComponent, Stimulus, AssetMapper & Webpack Encore, EasyAdmin 4/5 field, Symfony Voter RBAC, Flysystem cloud adapters, and AI enrichment. | [![Packagist Version](https://img.shields.io/packagist/v/liveux/file-manager-bundle?style=flat-square&color=0EA5E9)](https://packagist.org/packages/liveux/file-manager-bundle) |
| [**`LiveUX/file-manager-demo`**](https://github.com/LiveUX/file-manager-demo) | Symfony 6.4 / 7.4 / 8.1 Demos | 4 complete showcase applications (**Symfony 6.4 LTS**, **7.4 LTS**, **8.1 AssetMapper**, **8.1 Webpack Encore**) with EasyAdmin 4/5, LiveCollectionType & all 9 WYSIWYG editors. | ![Demos](https://img.shields.io/badge/Demos-4%20Apps-10B981?style=flat-square) |

---

## Live Interactive Demo & Video Showcase

<div align="center">

[![Try Live Interactive Playground](https://img.shields.io/badge/Try_Now-Live_Interactive_Playground_(Zero_Backend)-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white)](https://liveux.github.io/file-manager-playground/)
[![Watch Full 14-Chapter 1080p Showcase on YouTube](https://img.shields.io/badge/YouTube-Watch_14--Chapter_1080p_Showcase_(03:52)-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=H2CAf0RiDd8)

<a href="https://www.youtube.com/watch?v=H2CAf0RiDd8" target="_blank">
  <img src="https://img.youtube.com/vi/H2CAf0RiDd8/maxresdefault.jpg" alt="LiveUX FileManager — Full 14-Chapter 1080p YouTube Showcase" width="85%">
</a>

</div>

---

## Quick Start (Pick Your Stack)

**TypeScript / React / Next.js / Vite:**
```bash
npm install @liveux/file-manager
```

**Pure PHP 8.3+ (Zero Framework):**
```bash
git clone https://github.com/LiveUX/file-manager-php.git
cd file-manager-php && php -S 127.0.0.1:8090 -t public public/index.php
```

**Symfony UX (6.4 LTS / 7.x / 8.x):**
```bash
composer require liveux/file-manager-bundle
```

**Go (`net/http`, Gin, Echo, Chi, Fiber):**
```bash
go get github.com/LiveUX/file-manager-go@v1.0.0
```

**Rust (Axum, Actix-web, Tower, Rocket):**
```bash
git clone https://github.com/LiveUX/file-manager-rs.git
cd file-manager-rs && cargo run --example http_server
```

---

## Contributing & Security

All LiveUX projects are open-source under the **MIT License**.

- **Contributing:** See `CONTRIBUTING.md` in any repository — translations (12 languages), themes, cloud storage adapters, and framework bridges are always welcome.
- **Security:** See `SECURITY.md` in any repository to report vulnerabilities responsibly via GitHub Security Advisories.
- **Follow LiveUX:** More zero-dependency, multi-stack UI & developer packages are actively being built under the `LiveUX` organization.
