# Narvana Website

[![Astro](https://img.shields.io/badge/Astro-5.0+-BC52EE?style=flat&logo=astro)](https://astro.build/)
[![Bun](https://img.shields.io/badge/Bun-1.1+-f9f1e1?style=flat&logo=bun&logoColor=black)](https://bun.sh/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/narvanalabs/control-plane/blob/main/LICENSE)

The landing page for **Narvana**, a self-hosted Platform-as-a-Service (PaaS) control plane built with Go and Nix.

Narvana provides a modern, Nix-native approach to application deployment with automatic build detection, multi-tenancy support, and distributed node management.

> [!NOTE]
> This repository contains the source code for the Narvana marketing website and landing page. For the core platform, see the [Narvana Control Plane](https://github.com/narvanalabs/control-plane) repository.

## Project Structure

Inside this Astro project, you'll find:

```text
/
├── public/          # Static assets (images, icons, etc.)
├── src/
│   ├── components/  # Reusable Astro components
│   ├── layouts/     # Page layouts
│   └── pages/       # Website routes (e.g., index.astro)
├── astro.config.mjs # Astro configuration
└── package.json     # Project dependencies and scripts
```

## Commands

All commands are run from the root of the project using [Bun](https://bun.sh/):

| Command       | Action                                      |
| :------------ | :------------------------------------------ |
| `bun install` | Installs dependencies                       |
| `bun dev`     | Starts local dev server at `localhost:4321` |
| `bun build`   | Build the production site to `./dist/`      |
| `bun preview` | Preview the build locally                   |
| `bun astro`   | Run Astro CLI commands                      |

## Built With

- **[Astro](https://astro.build)** - The web framework for content-driven websites.
- **[Bun](https://bun.sh)** - Fast all-in-one JavaScript runtime.
- **Vanilla CSS** - For styling and performance.

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](https://github.com/narvanalabs/control-plane/blob/main/LICENSE) in the control-plane repository for details.

---

<p align="center">
  Built with Nix and Go by Narvana Labs
</p>
