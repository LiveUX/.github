<div align="center">

# LiveUX

**Modern, Zero-Dependency Symfony UX Bundles & Interactive Components**

*High-performance, security-hardened, framework-agnostic UI bundles for Symfony 6.4 LTS, 7.x & 8.x*

<p>
  <a href="https://packagist.org/packages/liveux/"><img src="https://img.shields.io/badge/Packagist-LiveUX-F28D1A?style=for-the-badge&logo=packagist&logoColor=white" alt="LiveUX on Packagist"></a>
  <a href="https://symfony.com/"><img src="https://img.shields.io/badge/Symfony-6.4%20LTS%20%7C%207.x%20%7C%208.x-000000?style=for-the-badge&logo=symfony&logoColor=white" alt="Symfony 6.4 LTS, 7.x & 8.x"></a>
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 8.3+"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="MIT License"></a>
</p>

</div>

---

## Philosophy

**LiveUX** builds production-ready open-source packages for the **Symfony UX** ecosystem (**TwigComponent**, **LiveComponent**, **Stimulus**, **AssetMapper** & **Webpack Encore**) with five core engineering principles:

| Principle | What It Means for Your App |
| :--- | :--- |
| **Zero CSS Framework Lock-In** | Works out of the box with **Bootstrap 5, Tailwind CSS, shadcn/ui, Flowbite, DaisyUI, Tabler, Preline, Material**, or completely **unstyled** — no forced CDN or theme overrides. |
| **Hybrid 0ms Performance** | Server-side rendered Twig HTML paired with lightweight, compiled Stimulus controllers and smart client/server caching for instant desktop & mobile UX. |
| **Security by Default** | Built-in CSRF protection, Symfony Voter RBAC, strict input/path/SVG/URL sanitization, and automated PHPStan Level 8 + DOM XSS test suites. |
| **AssetMapper & Encore Native** | Zero-build AssetMapper support alongside full Webpack Encore compatibility across **Symfony 6.4 LTS, 7.x, and 8.x**. |
| **AI-Native Documentation & Skills** | Clean multi-language docs plus bundled `SKILL.md` / `AGENTS.md` AI Agent Skills compatible with Antigravity, Claude Code, Cursor, GitHub Copilot, Codex & Symfony AI Mate. |

---

## Open-Source Packages

| Package | Description | Status |
| :--- | :--- | :---: |
| [**`liveux/file-manager-bundle`**](https://github.com/LiveUX/file-manager-bundle) | Modern, zero-dependency Symfony UX File Manager & Digital Asset Manager (DAM) with 9 themes, 6 SVG icon sets, 12 languages (incl. RTL), 5 FormType variants, 9 WYSIWYG/page-builder editors, EasyAdmin 4/5 field, Flysystem Local/S3/R2/GCS/SFTP, built-in Image Editor, Trash, ZIP & AI enrichment. | [![Packagist Version](https://img.shields.io/packagist/v/liveux/file-manager-bundle?style=flat-square&color=0EA5E9)](https://packagist.org/packages/liveux/file-manager-bundle) |
| [**`LiveUX/file-manager-demo`**](https://github.com/LiveUX/file-manager-demo) | 4 complete showcase applications running **Symfony 6.4 LTS**, **Symfony 7.4 LTS**, **Symfony 8.1 AssetMapper**, and **Symfony 8.1 Webpack Encore** with EasyAdmin 4/5, LiveCollectionType & all 9 editors. | ![Ready](https://img.shields.io/badge/Demos-4%20Apps-10B981?style=flat-square) |

> **More packages are on the way** — we are actively building additional zero-dependency Symfony UX components and developer bundles under the `liveux/*` namespace. Follow this organization to stay updated!

---

## Featured Showcase

<div align="center">

[![Watch Full 14-Chapter 1080p Showcase on YouTube](https://img.shields.io/badge/YouTube-Watch_LiveUX_FileManagerBundle_1080p_Showcase_(03:52)-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=H2CAf0RiDd8)

<a href="https://www.youtube.com/watch?v=H2CAf0RiDd8" target="_blank">
  <img src="https://img.youtube.com/vi/H2CAf0RiDd8/maxresdefault.jpg" alt="LiveUX FileManagerBundle — Full 14-Chapter 1080p YouTube Showcase" width="85%">
</a>

</div>

---

## Quick Start

```bash
composer require liveux/file-manager-bundle
```

---

## Contributing & Community

All LiveUX packages are open-source under the **MIT License**.

- **Bug Reports & Feature Requests:** Open an issue in the relevant package repository.
- **Pull Requests:** Contributions, translations, themes, and adapters are always welcome.
- **Documentation:** Every package ships with comprehensive guides and ready-to-run Symfony demo apps.
