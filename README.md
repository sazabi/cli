# Sazabi CLI

The command-line interface for [Sazabi](https://sazabi.ai).

## Installation

```sh
npm install -g @sazabi/cli
```

Then run:

```sh
sazabi
```

### Start without an account

Coding agents and headless setups can create an account with no email or browser:

```sh
sazabi auth sign-up --anonymous
sazabi onboarding start
```

Later, hand the organization to a person with `sazabi members invite --email <email> --role owner`.

## About this repository

This is the **public release repository** for the Sazabi CLI. It serves as:

- The public-facing landing page for the CLI on GitHub
- The npm publish source for the `@sazabi/cli` package

Source development happens in a private internal monorepo. This repository receives pre-built artifacts via an automated sync workflow. If you're looking for source code, it is not available here — this repo contains only the published distribution.

## License

[Apache 2.0](./LICENSE)
