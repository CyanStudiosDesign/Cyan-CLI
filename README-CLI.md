# Cyan CLI reference

Website: https://cyancli.com
Built By: Cyan Studios | https://studio.cyancli.com
Cyan is a Node.js CLI distributed as the `cyanstudios` npm package. It copies Cyan UI components into React and Next.js projects and manages self-hosted Harbour backends. Harbour's Go runtime serves the dashboard and API, runs project extensions, and starts embedded PostgreSQL or connects to an external database.

This reference covers the CLI 1.2.0 source. Use Node.js 22 or newer.

```sh
npm install -g cyanstudios@latest
cyan --version
cyan --help
```

The package exposes `cyan`, `cyanstudios`, `cyan-ui`, and `cyan-ui-library` as executable names. Use `npx cyanstudios` to invoke the package without a global installation. Add `--help` to a command to see its options.

## UI and CLI commands

| Command | What it does and how |
|---|---|
| `cyan --help` | Lists commands and options. For command-specific flags, use a command such as `cyan backend upgrade --help`. |
| `cyan --version` | Prints the CLI version from the npm package metadata. |
| `cyan init` | Writes `cyan.config.json` in the frontend project. It defines component destinations and the import alias. `--force` overwrites the config. |
| `cyan create` | With no target, runs the frontend initialization command. |
| `cyan list [category]` or `cyan ls [category]` | Reads the bundled registry and lists components. Categories include `ui`, `blocks`, `text`, `animate`, `field`, and `providers`. |
| `cyan add <name>` | Copies source into the frontend project. Accepts one component, a category, or `all` / `components`. It resolves component dependencies, copies utility or motion helpers when needed, and installs missing packages. `--force` overwrites existing files. `--no-install` copies files without installing dependencies. |
| `cyan update` | Updates the CLI package through the detected package manager. Updates globally by default. `--local` updates the dependency in the current project, and `--dry-run` prints the command. To refresh component source already copied into an app, use `cyan add <name> --force`. |

See [the UI command definitions](lib/commands/ui.js).

## Backend setup and lifecycle

Use `cyan create backend` to open the setup wizard in an interactive terminal. The wizard collects the project name, destination, database mode, and frontend origins. Setup prompts for first-admin credentials if they were omitted. A new installation uses the latest stable GitHub Release unless you pin a version. Existing installations remain pinned until upgraded.

```sh
cyan create backend shop
cyan backend start shop
cyan backend list --running
cyan backend status shop
cyan backend stop shop
```

Commands with `[project]` accept a name from the local registry. Many commands accept `--dir <path>`. When you omit the name and directory, the CLI searches from your current folder for a backend configuration.

| Command | What it does and how |
|---|---|
| `cyan create backend [name]` | Creates or resumes an installation. The CLI saves configuration and available ports, verifies and installs the platform's Go binaries, and runs `cyan-setup` to initialize PostgreSQL and the first admin. Use `--dir`, `--wizard` / `--no-wizard`, `--mode`, `--backend-version`, or `--binary-dir` to direct setup. Scripts can supply `--admin-email` and `CYAN_ADMIN_PASSWORD`. |
| `cyan backend register <name> --dir <path>` | Registers an existing project. If its folder moved, the CLI checks the saved installation ID before relinking the name. |
| `cyan backend unregister <name>` | Removes the registry entry for a missing project. |
| `cyan backend list` | Shows registered backends and their status. Missing folders are reported as `missing`. Use `--running` for active projects or `--json` for structured output. |
| `cyan backend start [project]` | Verifies the runtime and ports, compiles extensions if needed, launches `cyan-server`, and waits for the expected instance to report ready. Prints dashboard and API URLs. `--no-build` uses the existing compiled extensions. |
| `cyan backend stop [project]` | Checks that the recorded process belongs to the installation before requesting shutdown. |
| `cyan backend status [project]` | Reports process health, runtime version, database mode, and incomplete upgrades or restores. Supports `--json`. |
| `cyan backend doctor` | Checks configuration, installed runtime, process state, and database compatibility. Supports `--json`. |
| `cyan backend upgrade [project]` | Resolves the target release, verifies binaries and compatibility, backs up the project, applies migrations, and replaces the runtime. A previously running backend restarts. Use `--backend-version` to pin a target. External PostgreSQL upgrades require an existing custom-format backup passed with `--backup-file`. |
| `cyan backend backup` | Saves the database, local uploads, configuration, credentials, and installed binaries. It briefly stops a running backend. External PostgreSQL uses PostgreSQL backup tools or a supplied custom-format dump. |
| `cyan backend restore --from <path>` | Verifies the backup, snapshots the current installation for recovery, and replaces current data and runtime files with the saved versions. Use `--pg-bin` when external PostgreSQL tools need an explicit location. |

When port 80 is available and the runtime supports local routing, a named project such as `shop` gets a dashboard at `http://web.shop.localhost` and an API at `http://api.shop.localhost/api`. A shared Go proxy routes each hostname to the correct project. If routing is unavailable, the CLI prints direct URLs with the saved port. Use the API **origin** when configuring the SDK, which adds its own `/api` path.

Backend releases come from GitHub Releases. `cyan update` updates the Node CLI, while `cyan backend upgrade` updates one Harbour installation.

## Custom code and schema commands

| Command | What it does and how |
|---|---|
| `cyan backend extensions init` | Adds extension folders, examples, TypeScript configuration, and declarations to an existing project. Existing source is preserved. |
| `cyan backend build` | Type-checks and bundles JavaScript and TypeScript entrypoints using the CLI compiler. Writes the manifest and compiled bundles to `.harbour/extensions/`. |
| `cyan backend dev` | Starts Harbour and watches extension source. It rebuilds and requests a reload when files change. A failed build or reload leaves the last working generation active. |
| `cyan backend types` | Generates collection, record, input, key, and relationship TypeScript types. Reads the live schema as admin or accepts an exported JSON schema through `--file`. Use `--out` to override `generated/database.d.ts`. |
| `cyan backend schema export` | Signs into the running backend as admin and exports its collection schema. Defaults to `cyan.schema.json`. Use `--out` to override the filename and `--force` to replace an existing export. |
| `cyan backend schema diff --file <file>` | Requests a comparison between the current schema and the target JSON. Prints the proposed changes. |
| `cyan backend schema apply --file <file>` | Sends the schema and current schema hash to the backend for transactional application. Destructive changes require `--allow-destructive`. |

Live schema and type commands accept `--admin-email` and use `CYAN_ADMIN_PASSWORD` for scripted sign-in.

## Configuration and admin recovery commands

| Command | What it does and how |
|---|---|
| `cyan backend env set <key> <value>` | Saves a project setting in `.env`. Restart Harbour to apply it. |
| `cyan backend env get <key>` | Prints the resolved value. An exported shell variable takes precedence over the project's `.env`. |
| `cyan backend env list` | Lists saved `.env` keys with values masked. |
| `cyan backend env unset <key>` | Removes the setting from `.env`. Restart to apply the change. |
| `cyan backend admin list` | Runs the installed setup binary to list admin IDs and emails without a dashboard session. |
| `cyan backend admin set-email --id <id> --email <address>` | Validates and changes the account's email and writes an audit entry. |
| `cyan backend admin reset-password --id <id>` | Reads a password from a hidden prompt, `--stdin`, or `CYAN_ADMIN_PASSWORD`. The Go setup binary hashes the password, revokes existing admin sessions, and records the change in the audit log. |
| `cyan backend secrets rotate` | Makes a recovery backup and rotates the managed JWT signing key. Existing app sessions are revoked when the backend starts. |

Admin recovery accepts `--project <name>` or `--dir <path>`. Anyone with host shell access and access to the project database can recover the admin account. In embedded mode, the recovery command reuses a running database or briefly starts it under the project's lifecycle lock.

See [the backend command definitions](lib/commands/backend.js).

## CLI repository layout

```text
Npx_Cyan_Packages/
├── bin/
│   └── index.js             CLI entrypoint that registers both command groups
├── lib/
│   ├── commands/            UI and backend command definitions and flags
│   └── backend/             Installation, project registry, lifecycle, and recovery logic
├── registry/
│   ├── components/          Copyable React and Next.js component source
│   ├── lib/                 Shared frontend utilities
│   ├── motion/              Shared motion helpers
│   └── backend/             Backend configuration and extension templates
├── scripts/                 npm install banner
├── tests/                   CLI unit tests and integration smoke scripts
├── .github/workflows/       CI checks and npm publishing
├── package.json             Package version, dependencies, scripts, and command names
└── package-lock.json        Locked npm dependencies
```

| File under `lib/backend/` | Responsibility |
|---|---|
| `wizard.js`, `projects.js` | Interactive setup, project names and IDs, saved port selection, registration, and relinking. |
| `config.js`, `env.js`, `doctor.js` | Project configuration, environment resolution, and diagnostics. |
| `install.js`, `platform.js`, `runtime-info.js` | Release downloads, platform selection, checksums, binary metadata, and minimum CLI compatibility. |
| `process.js`, `local-proxy.js` | Process ownership, readiness, start and stop, and local hostname routing. |
| `upgrade.js`, `backup.js` | Runtime upgrades, recovery snapshots, and restore. |
| `admin.js`, `secrets.js` | Host-side admin recovery and signing-key rotation. |
| `extensions.js`, `dev.js`, `types.js`, `schema.js` | Extension builds and reloads, generated types, and schema management. |

The checkout contains historical tarballs and a `backend-runtime/` directory from earlier packaging. The current npm package includes the CLI and registry templates. It downloads Harbour binaries from GitHub Releases as needed.

## Generated backend project layout

Files and folders appear as their features are used.

```text
shop/
├── cyan.backend.json         Project identity, saved ports, and database settings
├── cyan.backend.lock.json    Installed runtime version, platform, and checksums
├── .env                      Private project settings and environment overrides
├── functions/                Custom HTTP route source
├── hooks/                    Record and authentication hook source
├── jobs/                     Custom background job handlers
├── lib/                      Shared project code
├── generated/                Database types and server SDK declarations
├── docs/                     Project extension instructions
├── AGENTS.md                 Project extension conventions
├── package.json              TypeScript project package settings
├── tsconfig.json             Type checking and declaration paths
├── .harbour/
│   └── extensions/          Compiled extension bundles and manifest
├── runtime/
│   ├── bin/                  Installed cyan-server and cyan-setup executables
│   ├── logs/                 Server logs, including server.log
│   ├── postgres/             Embedded PostgreSQL runtime and download cache
│   └── process.json          Running instance metadata, when active
├── data/
│   ├── postgres/             Embedded PostgreSQL database files
│   ├── runtime/              Persistent runtime credentials
│   ├── uploads/              Local uploaded files
│   └── installation.json    Setup completion marker
└── backups/                  Backup and upgrade recovery snapshots
```

The CLI also keeps machine-local state outside the project. `~/.cyan/projects.json` maps project names and IDs to directories, and `~/.cyan/proxy/` holds the local proxy configuration and routes. Each backend keeps its own runtime, configuration, and persistent data.
