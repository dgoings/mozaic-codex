# Codex for Mozaic

A [Mozaic](https://github.com/autumn-air/mozaic) extension that connects OpenAI's Codex to the agent extension. When you choose Codex for a terminal, it installs the adapter that lets Mozaic talk to Codex and offers it to the agent extension as a provider. Terminals left on Automatic or on Claude are untouched: it prepares nothing for them.

It needs the [dgoings/mozaic](https://github.com/dgoings/mozaic) fork for now. See Needs.

## Install

```
mozaic ext add https://github.com/dgoings/mozaic-codex
```

Mozaic builds it, shows what it can do, and asks before adding it.

## What it adds

- Two providers for the agent extension to offer a terminal: **Codex**, signed in with your ChatGPT login, and **Codex (API key)**, which uses an OpenAI API key kept in your Keychain.
- A tool your agents can call: `current-status`, which says which adapter version and which bundled Codex it last installed. Each is nothing until one is installed.
- An `adapter-installed` fact, recorded once when the adapter is installed.
- Provider status for the agent extension: Codex shows as ready ("sets itself up the first time a terminal uses it") before anything is installed, then preparing, then ready or unavailable with the reason.

## What it can do on your Mac

It reads and writes files and runs programs. From the source:

- It runs `/bin/sh` to look up where `node` and `codex` are on your login shell's PATH.
- It runs `npm install` once, to download `@agentclientprotocol/codex-acp` at the pinned version 2.13.0 from the npm registry into its own cache folder (`adapters/2.13.0`). That package brings the Codex it bundles (`@openai/codex`). It waits up to 5 minutes for the install, and up to 30 seconds for the lookup.
- It writes `package.json` and a `.installed` marker in that folder, and reads the bundled Codex's `package.json` for its version.
- For Codex (API key) it also runs `/usr/bin/security` to check whether a Keychain item exists, and creates a `keyed-home` folder in its cache with a small `codex` launcher script and a copy of your Codex `config.toml`.

It does not run the `codex` command itself. Mozaic's agent extension starts the adapter, with `node`, when a terminal asks Codex something.

## How it signs in

- **Codex** uses the ChatGPT login that `codex login` keeps. This extension never reads that login and has no way to sign you in. If Codex refuses a session for authentication, the terminal says to run `codex login` in a terminal and ask again. If the `codex` command isn't installed, it says to run `npm install -g @openai/codex` first.
- **Codex (API key)** reads the key from your macOS Keychain, from the item with service `mozaic.openai` and account `api-key`, which `mozaic key set openai` stores. A small launcher reads it when the session starts and passes it to the adapter as `CODEX_API_KEY`. The key is never written to disk by this extension, and Codex is told to keep it out of the commands it runs and to keep its own credentials in memory only. The extension checks for the item with `security find-generic-password` and never prints it. With no key stored, the provider shows as unavailable with "API key: run mozaic key set openai in a terminal".
- Codex (API key) uses its own `CODEX_HOME` folder, readable only by you, with a copy of your `config.toml` made once. It never touches your own `~/.codex`.

## How it behaves

- It only answers a terminal whose provider is `codex` or `codex-key`.
- It prepares once and offers the same install again to every terminal that asks. A failed preparation is held back for 60 seconds before another try.
- The Keychain check for Codex (API key) is repeated at most once a minute.
- It needs `node` on your login shell's PATH. Without it, Codex is unavailable with that reason.
- Providers carry no Claude-specific metadata.

## Needs

Mozaic with the extension store (`mozaic ext add`), the `agent` and `terminal` extensions that come with it, and `node` and `npm` on your PATH.

It also needs the [dgoings/mozaic](https://github.com/dgoings/mozaic) fork for now, because it uses parts of the `agent` extension that plain Mozaic doesn't have yet. It imports `mozaic:agent@0.14.0`, and plain Mozaic ships 0.13.0. What plain Mozaic lacks:

- Query: `stream-provider`, which tells it which provider a terminal chose. It asks it on every `provider-wanted`.
- Record fields: `folder` and `place` on the `provider` record it offers, and `name` on the `session-failed` fact it listens to.
- The fork's provider choice itself (the `provider` setting and `choose-provider` for a terminal), which is how a terminal comes to choose Codex.

Codex (API key) uses the `mozaic key` command, also from the fork: `mozaic key set openai` stores the key in your Keychain. Plain Mozaic has no such command, so on it you would have to add the Keychain item yourself.

Everything else it uses (`provider-ready`, `provider-changed`, `provider-wanted`, `session-failed`, and the `providers` and `provider-statuses` queries) is in plain Mozaic too.

## Develop

Clone this into your extensions folder (`~/.config/mozaic/extensions/codex`), then:

```
mozaic build     # builds folds.wasm and reactor.wasm here
mozaic test      # builds, then runs the tests
```

Build and test with `MOZAIC_SDK` pointing at a checkout of the [dgoings/mozaic](https://github.com/dgoings/mozaic) fork. The tests also load the `agent` and `terminal` extensions from that checkout. They use made-up values and stand-in programs, and never sign in or use a real key.

## License

Apache-2.0, the same as Mozaic.
