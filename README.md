# Pairwire

Pairwire is a TypeScript WhatsApp Web API library for Node.js that connects over WebSocket with no browser, Puppeteer or Selenium, for building WhatsApp bots and automation.

## Overview

Pairwire links to a WhatsApp account as a companion device using a QR code or a pairing code. Once linked, it can send and receive messages, manage groups, communities, newsletters and business profiles, and react to typed events. It is a community fork of [Baileys](https://github.com/WhiskeySockets/Baileys) (MIT), focused on reliable device pairing and stable socket handling.

Disclaimer: this project is not affiliated with or endorsed by WhatsApp or Meta. Do not use it for spam, stalkerware or bulk messaging, or in any way that breaks WhatsApp's Terms of Service. You are responsible for how you use it.

## Features

- Direct WebSocket connection to WhatsApp Web with a Noise handshake (`Noise_XX_25519_AESGCM_SHA256`).
- Device pairing by QR code or pairing code.
- End-to-end encryption through the Signal protocol (libsignal), including group sender keys and LID mapping.
- Sending and receiving messages, media and receipts, with retry and ack handling.
- Group management, communities, newsletters (channels), and business profile and catalog APIs.
- Chat, profile, privacy and app-state sync APIs, plus history sync.
- USync queries for contacts, devices, status and LID lookups.
- Typed events on `sock.ev` (for example `messages.upsert`, `connection.update`, `groups.update`) with event batching.
- Multi-file auth state helper (`useMultiFileAuthState`) and cacheable signal key store.
- Generated protobuf bindings for the WhatsApp protocol (`WAProto`).

## Tech stack

- TypeScript (ESM), Node.js 20 or later
- ws, protobufjs, libsignal, whatsapp-rust-bridge
- pino (logging), @hapi/boom, p-queue, async-mutex, lru-cache
- Jest, ESLint, Prettier, TypeDoc, release-it
- Yarn 4 (Corepack)

## Project structure

```
src/
  index.ts            Public entry point
  core/               Socket layers (connection, chat, group, newsletter, outbound, inbound, business, community)
    transport/        WebSocket client
  signal/             Signal protocol sessions, LID mapping, group sender keys
  wire/               Binary node encoder/decoder and JID helpers
  usync/              USync queries (contact, device, status, bot profile)
  metrics/            WAM analytics event encoding
  types/              Public TypeScript types
  config/             Defaults such as the WhatsApp Web version
  utils/              Crypto, noise session, media, message building, auth state, retries, event batching
  __tests__/          Jest unit, integration and e2e tests
WAProto/              Generated protobuf bindings
proto-extract/        Tooling that refreshes the protobuf definitions
Example/              Runnable example script
scripts/              Repository automation (version updates)
docs/                 Docs index and API reference setup
Media/                Sample media used by the example
.github/workflows/    CI: build, lint, test, e2e, release, proto and version updates
```

`makeWASocket` returns one object built by stacking layers, each adding methods to the one below: connection, chat-api, group-api, newsletter-api, outbound, inbound, business-api, community-api.

## Prerequisites

- Node.js 20 or later
- Yarn 4 via Corepack (`corepack enable`)
- A WhatsApp account to link as a companion device

## Setup & installation

Use as a dependency:

```bash
yarn add @mudassirabbas444/pairwire
```

Work on the repository:

```bash
git clone https://github.com/mudassirabbas444/PairWire.git
cd PairWire
corepack enable
yarn install
```

Optional peer dependencies for media features: `sharp`, `jimp`, `audio-decode`, `link-preview-js`.

Environment variables (all optional, read by the example and the e2e test client):

| Variable | Purpose |
| --- | --- |
| `SOCKET_URL` | Overrides the WhatsApp WebSocket URL used by the example script and the e2e tests. |
| `ADV_SECRET_KEY` | Overrides the ADV secret key in the credentials, used by the example script and the e2e tests. |
| `GITHUB_OUTPUT` | Set by GitHub Actions; used by `scripts/update-version.ts` to report version updates. |

## Running locally

Minimal usage:

```ts
import makeWASocket, { useMultiFileAuthState } from '@mudassirabbas444/pairwire'

const { state, saveCreds } = await useMultiFileAuthState('pairwire_auth_info')
const sock = makeWASocket({ auth: state })

sock.ev.on('creds.update', saveCreds)
sock.ev.on('connection.update', ({ connection, qr }) => {
	if (qr) console.log('scan this QR in WhatsApp > Linked devices:', qr)
	if (connection === 'open') console.log('connected')
})
sock.ev.on('messages.upsert', ({ messages }) => console.log(messages))
```

Run the example script (supports `--do-reply` and `--use-pairing-code`):

```bash
yarn example
```

Development scripts:

```bash
yarn build       # compile to lib/
yarn test        # unit tests
yarn test:e2e    # end-to-end tests
yarn lint        # typecheck and eslint
yarn format      # prettier
yarn build:docs  # generate API docs into docs/api/
```

## Build and release

`yarn build` compiles with `tsconfig.build.json` into `lib/`, which is what the package publishes together with `WAProto`. Releases use `release-it` (`yarn release`) and the GitHub Actions workflows in `.github/workflows/`. `yarn gen:protobuf` regenerates the protobuf bindings and `yarn update:version` refreshes the bundled WhatsApp Web version.

## Security notes

- The auth folder (for example `pairwire_auth_info/`) contains long-lived Signal keys. Treat it like an SSH private key: never commit it or share it.
- See [SECURITY.md](SECURITY.md) before reporting vulnerabilities, and the [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

## License

MIT. Copyright (c) 2026 mudassirabbas444. Copyright (c) 2026 Rajeh Taher/WhiskeySockets (original Baileys). See [LICENSE](LICENSE).
