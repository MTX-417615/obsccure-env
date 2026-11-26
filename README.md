# obscure-env 🛡️

> **Encryption and camouflaged loading for environment variables, built to defend against AI agents and automated scanners**
>
> A plaintext `.env` is trivially picked up by automated agents, file scanners, or accidental uploads. `obscure-env` encrypts `.env` on disk and disguises it as a harmless file (a PNG image, a system log, or a binary blob), then decrypts it in memory at Node.js startup and injects it into `process.env` — zero plaintext on disk, zero changes to your application code.

> English | [中文](README_zh.md)

---

## 🌟 Highlights

- 🔒 **Strong AES-256-GCM encryption** — 100,000-round PBKDF2 key derivation plus a GCM authentication tag, so the data can neither be tampered with nor read in plaintext.
- 🎭 **Static file camouflage** — wrap ciphertext in a spec-compliant PNG image, a log file, or a binary blob, and slip past keyword scanners.
- ⚡ **Zero-code preload** — works through Node.js's `-r` flag; you never write a single line of loading logic in your business code.
- 💻 **Device binding** — optionally derive a unique key from the MAC address and hostname, so a vault leaves the machine only as ciphertext.
- 🛡️ **Careful memory hygiene** — the key is wiped from the environment after decryption and buffers are zeroed once used, limiting the window for a second leak.
- 📦 **Zero third-party dependencies** — 100% built on Node.js core modules (`crypto`, `zlib`, `fs`, `os`, `path`, `http`).

---

## 🚀 Quick start

### 1. Install

```bash
npm install obscure-env
```

### 2. Encrypt and disguise your plaintext `.env`

```bash
# Encrypt and disguise as a PNG image (verify.png) by default
npx obscure-env

# Choose your own key and camouflage format (png / log / bin / plain)
npx obscure-env --secret "my-custom-key" --format png
```

| Format (`--format`) | Output file | Appearance |
| :--- | :--- | :--- |
| **`png`** (default) | `verify.png` | A real PNG image — image viewers open it normally; the payload is appended after the `IEND` chunk |
| **`log`** | `verify.txt` | A few dozen `#`-prefixed lines of hexadecimal system-log noise |
| **`bin`** | `vault.bin` | Random binary data |
| **`plain`** | `verify.txt` | Raw JSON, byte-compatible with the original CLI output (no wrapper) |

> **The format is always detected by content, never by file extension.** The same filename can hold different formats in different situations — the legacy `log` format lives in `verify.txt`, yet `verify.txt` can also be plain JSON. The loader and every tool go by content, so renaming or mixing formats never breaks anything.
>
> When scanning a directory for a vault, the candidate filenames are tried in this order: `verify.png`, `verify.log`, `vault.bin`, `verify.txt`, `.env.vault`.
>
> *Filename note:* the CLI keeps the historical name `verify.txt` for the `log` format, while the library API (`sealEnv()`) and the VS Code extension write `verify.log`. Both are recognised by content, so either name loads correctly.

**Full CLI options:**

| Option | Description | Default |
| :--- | :--- | :--- |
| `--in <path>` | Input plaintext `.env` file | `.env` in the current directory |
| `--out <path>` | Output vault path | Depends on the format (see the table above) |
| `--format <format>` | Camouflage format: `png` / `log` / `bin` / `plain` | `png` |
| `--secret <key>` | Encryption key | `OBSCURE_KEY` env var, then `local-device-secret` |

> Once encryption succeeds the original `.env` is deleted automatically, so no plaintext secret file is left behind. It is not deleted if the output path is the same as the input path.

---

### 2-1. Restore and convert formats

```bash
# Restore a vault to .env (without --in, the vault in the current directory is auto-detected by content)
npx obscure-env decrypt --in verify.png --secret "my-custom-key"

# Restore to a specific .env path
npx obscure-env decrypt --in verify.png --env-out .env --secret "my-custom-key"

# Swap the wrapper: the same ciphertext is repackaged without re-encrypting, so the original key still works
npx obscure-env convert --in verify.png --format bin
```

Three subcommands:

| Command | Description |
| :--- | :--- |
| `encrypt` | Encrypt `.env` into a disguised vault and delete the plaintext |
| `decrypt` | Restore a disguised vault to `.env` (all four formats supported) |
| `convert` | Swap the wrapper of the same ciphertext (**no re-encryption — the old key still works**) |

`decrypt` options:

| Option | Description | Default |
| :--- | :--- | :--- |
| `--in <path>` | Vault to restore | Auto-detected by content |
| `--out <path>` | Where to write the restored `.env` (treated as the source if that path is itself a vault) | `.env` in the current directory |
| `--env-out <path>` | Explicit path for the restored `.env` | `.env` in the current directory |
| `--secret <key>` | Decryption key | The whole candidate chain is tried in turn |

> **Safety guard:** `decrypt` never writes plaintext on top of a vault. If the output path equals the source path, the command aborts and the original ciphertext is preserved.

---

### 3. Start your Node.js application

Add `-r obscure-env/register` when launching your application:

```bash
# 1. Launch with a custom key
OBSCURE_KEY="my-custom-key" node -r obscure-env/register app.js

# 2. Or just launch (the default key / device fingerprint is applied automatically)
node -r obscure-env/register app.js
```

**Your application code (`app.js`):**

```javascript
// No require('obscure-env') needed
console.log(process.env.DATABASE_URL); // Already injected — decrypted in memory
console.log(process.env.API_KEY);
```

---

## ⚙️ Advanced configuration

Instead of relying on the `-r` preload, you can require and configure the module directly:

```javascript
const { config } = require('obscure-env');

const result = config({
  file: './my-custom-vault.png', // Path to the vault
  secret: 'my-custom-key',       // Explicit key
  overwrite: false,              // Overwrite variables that already exist?
  strict: false,                 // Throw on failure and abort the process?
  silent: false,                 // Hide the "loaded successfully" log line?
});

console.log(result);
// Output: { ok: true, file: '...', format: 'png', loaded: { ... }, skipped: 0 }
```

---

## 🏗️ Architecture and how the defence works

```text
  [ Disguised file on disk (.png / .txt / .bin) ]
                    │
                    ▼  (1) Read the file and identify the wrapper (src/camouflage/)
       Strip the PNG/LOG/BIN wrapper and validate the Frame (magic header & SHA-256)
                    │
                    ▼  (2) Restore the Base64 encrypted JSON { s, i, t, d }
                    │
                    ▼  (3) Multi-key candidate chain (src/index.js)
        OBSCURE_KEY ➔ device fingerprint (MAC+hostname) ➔ default key
                    │
                    ▼  (4) In-memory AES-256-GCM decryption (src/crypto.js)
        Pass the GCM authentication tag (authTag) check and restore the plaintext
                    │
                    ▼  (5) .env semantics parsing and injection (src/parse-env.js)
        Parse key/value pairs, handle quotes and escapes ➔ inject into process.env ➔ wipe the key from memory
```

### The three camouflage formats

1. **PNG image camouflage (`png`)**:
   Per the PNG spec, a decoder stops parsing once it reaches the `IEND` chunk. `obscure-env` builds a genuine 128×128 truecolor image with valid chunks and appends the encrypted frame after `IEND`. Ordinary image viewers open the file without complaint, and `file(1)` reports a valid PNG.
2. **System log camouflage (`log`)**:
   Mimics a standard scheduler log: many `#`-prefixed lines of hexadecimal noise, with the encrypted marker line and its Base64 payload buried at a random line offset.
3. **Binary noise camouflage (`bin`)**:
   Pads random bytes before and after the encrypted frame (entropy padding), giving the whole file an irregular, high-entropy profile.

---

## 🧩 VS Code extension

The extension lives in `vscode-extension/` and wires the camouflage route into the VS Code lifecycle: **seal on close, restore on open**.

### Two routes, one core

| Route | File | Trigger | Encryption core |
| :--- | :--- | :--- | :--- |
| **Plain** | `verify.txt` (raw JSON) | Manual command | `src/crypto.js` |
| **Camouflaged** | `verify.png` / `verify.log` / `vault.bin` | Lifecycle automation + manual commands | `src/crypto.js` + `src/camouflage/` |

Both routes share the same AES-256-GCM key and the same ciphertext; they differ only in whether the camouflage wrapper is applied. That is why **converting a format never requires re-encrypting — the old key still works**.

### Commands

| Command | Description |
| :--- | :--- |
| `Obsccure Env: Encrypt .env (純密文 verify.txt)` | Plain route (existing behaviour) |
| `Obsccure Env: Restore .env (純密文 verify.txt)` | Plain route (existing behaviour) |
| `Obsccure Env: 封存為偽裝格式 (png / log / bin)` | Seal `.env` or a plain `verify.txt` into a disguised vault |
| `Obsccure Env: 從偽裝保管檔還原 .env (還原後刪除保管檔)` | Restore `.env` from a disguised vault and **delete that vault afterwards** |
| `Obsccure Env: 轉換偽裝格式 (換外殼不換金鑰)` | Switch between png / log / bin |
| `Obsccure Env: Show Status Hint` | Show a summary of the current protection state |

> **Restoring a camouflaged vault takes a single click**: when there is only one vault, "Restore" decrypts it directly with no picker. On success the camouflaged vault is deleted as well (symmetric with sealing, which removes `.env`). The plain route's `verify.txt` is instead **kept** as the protected copy.

### Lifecycle behaviour

VS Code has **no** public "the window is about to close" API — `vscode.env.onWillShutdown` exists at runtime, but the main thread binds it to `powerService`, so it only fires on system shutdown / logout, and it receives no argument and offers no `waitUntil`. The extension therefore uses a two-phase approach:

| Moment | Behaviour |
| :--- | :--- |
| **Window loses focus** | Ask "Convert `.env` into a disguised file?" — the window is still alive, so the prompt is visible and can be answered. Choices: convert / cancel / always (stop asking) |
| **Window closes** | `deactivate()` guarantees the seal — there is no UI at that point, so it seals directly, according to the `sealOnClose` policy |
| **Project opens** | When an undecrypted camouflaged file is detected, ask "Decrypt and restore it to `.env`?" |

### Settings

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `obsccureEnv.camouflageFormat` | `png` / `log` / `bin` | `png` | Wrapper format used by the camouflage route |
| `obsccureEnv.autoDecrypt` | boolean | `false` | Decrypt camouflaged files automatically when a project opens |
| `obsccureEnv.autoEncrypt` | boolean | `false` | Fully automatic mode: seal without asking when the window loses focus |
| `obsccureEnv.sealOnClose` | `prompt` / `always` / `never` | `prompt` | Policy for sealing when the window really closes (see the table below) |
| `obsccureEnv.corePath` | string | `""` | Local path to the obscure-env core folder. **Usually not needed** — the extension bundles the core |

The three `sealOnClose` modes:

| Value | Behaviour |
| :--- | :--- |
| `prompt` (default) | Seal `.env` directly on window close if one is detected; but if you explicitly chose "Cancel" when asked, leave `.env` untouched |
| `always` | Always seal `.env` on window close, even if you previously chose "Cancel" |
| `never` | Never touch `.env` on window close — only the manual "seal" command converts it |

> The "always (stop asking)" and "always decrypt from now on" buttons in the prompt write the matching setting for you — no need to open the settings panel.

---

## 🧪 Testing and verification

### Unit and integration tests (131 assertions)

```bash
npm test
```

| Test file | Assertions | Coverage |
| :--- | :--- | :--- |
| `test/integration.js` | 32 | Loader semantics, injection behaviour, tamper protection, wrong keys, decoy files, search order, strict mode |
| `test/formats-check.js` | 38 | Appearance of all four camouflage formats, permissions, plaintext-leak checks, full round-trip consistency |
| `test/extension-lifecycle.js` | 61 | Extension lifecycle: blur prompt, the three `sealOnClose` modes, sealing on close, overwrite protection |

Run just the format checks: `npm run test:formats`
Run just the extension tests: `npm run test:extension`

### End-to-end tests for the camouflage route

Full verification of the camouflage route (png / log / bin) and the lifecycle features lives in `test-project/`:

```bash
cd ../test-project
npm install
npm test
```

| Test block | Coverage |
| :--- | :--- |
| Round-trip in four formats | CLI encrypt/decrypt for png / log / bin / plain, 0600 permissions, plaintext-leak checks |
| Format conversion | The same ciphertext swapped png → bin → log, byte-identical, old key still valid |
| Wrong key and corrupted file | Non-zero exit code, existing `.env` untouched, vault intact |
| The two routes do not interfere | Plain `verify.txt` is still detected as `plain`, camouflaged files are still detected as `png` |
| Detection by content | A vault renamed to `.dat` still decrypts; the CLI's log file is detected as `log` even though it is named `verify.txt` |
| decrypt data protection | The vault is never overwritten with plaintext, and the command aborts when output and source are the same path |
| Auto-loading | The extension's `verify.log` is found by the loader when no filename is given |

> The tests operate entirely in a system temp directory; `test-project`'s own `.env` is only ever read as test material and is never deleted or overwritten.

### Demo service and further documentation

```bash
npm run demo
```

*Visit `http://127.0.0.1:8787` after it starts to see how the web side can show only a masked preview of values that were decrypted and injected in-process.*

- [docs/TESTING.md](docs/TESTING.md) — a 5-step hands-on walkthrough, wrong-key and strict-mode verification, a troubleshooting table
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — how `src/crypto.js` connects to the loader and the camouflage layer

---

## 📄 License

[MIT License](LICENSE)
