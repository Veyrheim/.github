<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Veyrheim/brand/main/svg/veyrheim-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Veyrheim/brand/main/svg/veyrheim-logo-light.svg" />
    <img alt="Veyrheim" src="https://raw.githubusercontent.com/Veyrheim/brand/main/svg/veyrheim-logo-light.svg" width="272" />
  </picture>
</p>

<p align="center">
  A compile-time <strong>JSON-LD and Hydra</strong> REST API framework for Rust.
</p>

<p align="center">
  <a href="https://veyrheim.dev">Documentation</a> ·
  <a href="https://github.com/Veyrheim/veyrheim">Framework</a> ·
  <a href="https://github.com/Veyrheim/docs">Docs source</a> ·
  <a href="https://github.com/Veyrheim/brand">Brand kit</a>
</p>

## Repositories

| Repository | Purpose |
| --- | --- |
| [Veyrheim/veyrheim](https://github.com/Veyrheim/veyrheim) | Rust Cargo workspace with all 10 framework crates, the Bookstore reference API, and Architecture Decision Records |
| [Veyrheim/docs](https://github.com/Veyrheim/docs) | Documentation site and landing page published at [veyrheim.dev](https://veyrheim.dev) |
| [Veyrheim/brand](https://github.com/Veyrheim/brand) | Bindrune Shield logos, PNG exports, CSS and JSON design tokens, and the design system specification |
| [Veyrheim/.github](https://github.com/Veyrheim/.github) | Organization profile and shared community health files |

## Design guarantees

- JSON-LD and Hydra is the sole wire format.
- API resources are pure contracts with zero persistence attributes.
- Every operation pairs with an explicit state provider or processor.
- Missing providers, mismatched traits, invalid security rules, and unmapped filterable columns fail in `rustc`.
