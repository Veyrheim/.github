# Contributing to Veyrheim

Thank you for contributing to Veyrheim. This guide covers where changes belong and how to verify them before opening a pull request.

## Where to open changes

- Open framework, macro, HTTP, ORM, caching, test utility, CLI, Bookstore example, and ADR changes in [Veyrheim/veyrheim](https://github.com/Veyrheim/veyrheim).
- Open website and guide changes in [Veyrheim/docs](https://github.com/Veyrheim/docs).
- Open logo, PNG export, design token, and design system changes in [Veyrheim/brand](https://github.com/Veyrheim/brand).

## Working in `Veyrheim/veyrheim`

Requires Rust 1.94 or newer.

1. Fork and clone [Veyrheim/veyrheim](https://github.com/Veyrheim/veyrheim).
2. Create a feature or fix branch from `main`.
3. Make your changes and add unit, integration, or `trybuild` UI tests for new behavior.
4. Run the full local CI suite before pushing:

```bash
make ci
```

`make ci` runs formatting checks, Clippy with `-D warnings`, workspace tests with `--all-features` and `--no-default-features`, and strict rustdoc checks.

To add or change a foundational architectural rule, update or add an Architecture Decision Record under `docs/adr/` in the same pull request.

## Working in `Veyrheim/docs`

Requires Node.js 22 or newer and pnpm 11.

1. Fork and clone [Veyrheim/docs](https://github.com/Veyrheim/docs).
2. Install dependencies and run the local dev server:

```bash
pnpm install
pnpm dev
```

3. Verify type generation and the static production build before opening a pull request:

```bash
pnpm run types:check
pnpm run build
```

## Pull request guidelines

- Keep pull requests focused on one change.
- Follow the existing code style (`cargo fmt --all` for Rust).
- Do not introduce `unsafe` code in Rust crates (`unsafe_code = "forbid"` is enforced at the workspace level).
- Document breaking API changes clearly in the pull request description.

## License

Contributions to Veyrheim repositories are licensed under the MIT License.
