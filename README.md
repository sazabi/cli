# Sazabi CLI

The command-line interface for [Sazabi](https://sazabi.ai).

## Getting started

```sh
npx @sazabi/cli@latest start
```

### Try it now without signing up

To start without an account, run `sazabi start` and choose to try it without signing up. No email or browser needed. Logs only, no AI. Add your email later to keep it. Setup creates a default organization and project so you can connect logs.

Later, hand the organization to a person with `sazabi members invite --email <email> --role owner`.

## Installation

```sh
npm install -g @sazabi/cli
```

`npm install -g @sazabi/cli` can fail when your npm prefix is owned by root. Use `npx @sazabi/cli@latest` instead, or install to your home folder: `npm install -g --prefix ~/.local @sazabi/cli`.

## About this repository

This is the **public release repository** for the Sazabi CLI. It serves as:

- The public-facing landing page for the CLI on GitHub
- The npm publish source for the `@sazabi/cli` package

Source development happens in a private internal monorepo. This repository receives pre-built artifacts via an automated sync workflow. If you're looking for source code, it is not available here — this repo contains only the published distribution.

## License

[Apache 2.0](./LICENSE)
