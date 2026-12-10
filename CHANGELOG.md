# Changelog

Changes made in this fork since it was hard-forked from [loft-sh/devpod](https://github.com/loft-sh/devpod)
at `5a0efcbf` (`v0.7.0-alpha.34` plus 2 commits, November 2025).

Add new entries to the top of the "Unreleased" section.

## Unreleased

## v0.12.0 (2026-12-10)

### Added

- Links to the [documentation](https://devpod.curityio.net/) show a preview image when shared in Slack or on social
  media: every page sets `og:image` and `twitter:image` to an image with the DevPod and Curity logos.

### Changed

- `devpod up --recreate` of a workspace created from a git repository brings the workspace's checkout up to date
  first, so that a `devcontainer.json` or `Dockerfile` change that was pushed is applied. It fetches the checked out
  branch and fast-forwards to it when nothing can be lost: no changes to tracked files that are not committed, no
  commits that the remote branch lacks while it has new ones, and no file git doesn't track where the remote branch
  adds one. Otherwise it keeps the checkout and warns why, pointing to `git pull` in the workspace or `--reset`.
  Until now it never fetched, and built from the commit the workspace was created with. A workspace created from
  a commit or a tag stays at it. The submodules of the checkout follow, each unless it holds work.
- On Kubernetes (and other drivers that copy folders into the container instead of mounting them),
  `devpod up --recreate` copies the `bind` mounts of `devcontainer.json` again, so that a file that changed on the
  host, such as a credentials file after a new login, reaches the container. A file the container changed after
  the host's is kept, as are files only the container has, and a git repository in a mounted folder is not copied
  again. Until now a mount was only copied when it was created, or with `--reset`. The workspace folder is
  still only replaced by `--reset`.
- The desktop app handles `devpod://` links with Tauri 2's deep-link plugin instead of a Tauri 1 plugin, and builds
  with the latest Rust again (Rust 1.100 couldn't compile the old plugin, or the Wayland clipboard library an older
  `arboard` used). The Linux packages and the Windows installer now register the `devpod://` scheme, and on Windows
  and Linux a link that starts DevPod Desktop is no longer ignored.

### Fixed

- On Kubernetes, `devpod up --recreate` builds the image with the `Dockerfile` and features of the
  `devcontainer.json` it read. It built with those of the workspace's first build, which the pod's volume keeps, or
  of a build that failed, so a `Dockerfile` change was only applied by `--reset`. For a git repository, DevPod
  warns when the workspace folder in the pod is at another commit than the checkout `devcontainer.json` was read
  from, since the files a `Dockerfile` copies come from the pod's copy.
- `devpod up --reset` of a Kubernetes workspace no longer fails with `file exists` when the workspace folder or a
  mounted folder has a symlink: a link that is already in the pod is replaced.
- Without the `ARCHITECTURE` option, the kubernetes provider works out the architecture to build for from the nodes
  the workspace pod can be scheduled on, instead of every node in the cluster. It skips nodes that are cordoned, not
  ready, don't match the pod's node selector (`NODE_SELECTOR` and the pod template's) or required node affinity, or
  have a `NoSchedule` or `NoExecute` taint the pod doesn't tolerate, such as a tainted system node pool, and uses the
  node a pod template names with `spec.nodeName`. A cluster with
  arm64 system nodes and amd64 workspace nodes no longer fails with "mixed architectures in the Kubernetes cluster".
- The kubernetes provider keeps a workspace on nodes of one architecture, so that its pod isn't scheduled on a node
  its image doesn't run on. The pod gets a `kubernetes.io/arch` node selector for the architecture of the prebuilt
  image DevPod found for it, or else for the `ARCHITECTURE` option. Without either, the workspace keeps the
  architecture of the node its pod first runs on. DevPod keeps the architecture with the workspace, on its persistent
  volume claim, so a restart doesn't depend on the nodes or options at that time. A `kubernetes.io/arch` node selector
  you set is kept, and is also the architecture DevPod builds for; it's an error if it differs from the `ARCHITECTURE`
  option or from the workspace's architecture. A value of either that no node can have, such as `x86_64` instead of
  `amd64`, is an error too, instead of a pod that is never scheduled.
- `devpod up --recreate` of a kubernetes workspace replaces the image and run options kept on its persistent volume
  claim. Stopping and starting the workspace afterwards used to bring back the container from before the recreate.
  DevPod now needs the permission to patch persistent volume claims in the workspace's namespace.

## v0.11.0 (2026-11-16)

### Added

- `devpod cp` copies files and directories to or from a workspace, such as `devpod cp ./temp/ my-workspace:/opt/`
  or `devpod cp my-workspace:out.log .`. A relative path in the workspace is relative to the workspace folder. It
  copies as the workspace's user (`--user` to change), over SFTP through the same connection as `devpod ssh`.
- The documentation has a new [Everyday Commands](https://devpod.curityio.net/daily-usage/everyday-commands) page
  with the commands used in daily usage and an example that runs a Claude agent in a dev container unattended, and
  every page about the CLI shows example commands for the actions it describes. The features added since the fork that
  weren't documented yet are now: `devpod status --all`, the kubernetes provider's namespace, dead pod and dockerless
  options, `--use=false` for `devpod provider add` and `update`, and the embedded agent.

### Fixed

- Installing the agent works with an agent path that contains a space, quotes, `$` or a backtick, and no longer
  lets the shell expand them: the install script shell-quotes the path, including in the commands it runs with
  `sudo` or `su`. The same goes for the workspace folder given to Jupyter Notebook, the extensions installed into
  VS Code Server and OpenVSCode Server, and OpenVSCode Server's host and port, which DevPod put in single quotes.
- `ssh <workspace>.devpod` works when the workspace folder (or the path of the devpod executable, the DevPod home
  directory or the context name) contains `$`, backticks, `\`, `"`, `'` or `%`. `devpod up` wrapped these values
  in double quotes in the `ProxyCommand` it writes into `~/.ssh/config`, so the local shell OpenSSH runs it with
  expanded `$x` and command substitutions in them (e.g. `ssh` landed in the home directory instead of
  `/work/o'brien $x proj`), OpenSSH expanded `%h` and failed on other `%` signs, and a folder ending in `\` made
  OpenSSH reject the whole config file. DevPod now quotes each value for the shell on Linux and macOS, and for the
  Windows command line on Windows, where OpenSSH starts the `ProxyCommand` without a shell. `devpod up` also
  refuses to write a value that contains a line break, which would have added its own lines to the config file.
- `devpod ssh --workdir` works with a directory whose name contains an apostrophe, and no longer lets the
  container's shell expand `$`, backticks and `\` in it when connecting as a user other than root. The same
  goes for the user name, the gpg-agent forwarding's socket path and git signing key, `--reuse-ssh-auth-sock`,
  the user the credentials server runs for, and the context name in `devpod logs`: DevPod shell-quotes them
  instead of wrapping them in single or double quotes.
- A relative symlink created over SFTP in a workspace, such as with `sftp WORKSPACE.devpod` or an IDE's SFTP sync,
  keeps its relative target. The SSH server in workspaces made it absolute (relative to the user's home
  directory), because it served SFTP with a working directory, which also applied to symlink targets. It now runs
  each SFTP session in a `devpod helper sftp-server` process started in the home directory, like OpenSSH's
  `sftp-server`.

## v0.10.0 (2026-11-09)

### Fixed

- The kubernetes provider can create a workspace in a namespace that doesn't exist yet on clusters that only
  give users access to a namespace once it exists (e.g. to whoever creates it). `devpod up` failed with
  `find dev container: persistentvolumeclaims "devpod-..." is forbidden`, because it looked for the workspace's
  persistent volume claim before creating the namespace (`CREATE_NAMESPACE`). Now a forbidden lookup in a
  namespace that doesn't exist finds no workspace, and after creating the namespace DevPod waits up to a minute
  for access to it.

### Changed

- The desktop app uses Curity's colors and font (Google Sans): Curity purple for buttons and the selected
  sidebar item, purple (lilac in dark mode) for links and keyboard focus, and grays tinted towards Curity's
  navy. In dark mode the
  background is Curity's navy with a purple glow, and cards are translucent purple panels. The Curity logo is
  white in dark mode.
- The Go module path is `github.com/curityio/devpod` instead of `github.com/loft-sh/devpod` (and
  `github.com/curityio/devpod/dockerless` for `dockerless/`), so stack traces and `-ldflags -X` settings, such as
  `github.com/curityio/devpod/pkg/version.version`, use the new path.
- The desktop app's identifier is `io.curity.devpod` instead of `sh.loft.devpod` (and the Flatpak id), and its
  Windows publisher is Curity. On first start, it copies its settings, providers, logs, CLI shims and webview
  storage from the old `sh.loft.devpod` directories, which are kept so that a `PATH` pointing at the old CLI
  shims on Windows still works. The Windows installer finds an installation made with the old identifier.
- A provider given by its name alone (`devpod provider add <name>`) is downloaded from GitHub's
  `curityio/devpod-provider-<name>` instead of `loft-sh/devpod-provider-<name>`, except for the providers that
  only exist under `loft-sh` so far: `aws`, `azure`, `civo`, `digitalocean`, `dockerless`, `ecs`, `gcloud`,
  `kubernetes`, `ssh` and `terraform`. `devpod provider list-available` lists those and the `devpod-provider-*`
  repositories of `curityio` (it used to list only the first 30 repositories of `loft-sh`).

## v0.9.0 (2026-10-23)

### Added

- `devpod up --git-user-name` and `--git-user-email` set the git identity that the workspace's dev container
  gets, and save it with the workspace. An empty value removes the saved one.
- `devpod status --all` shows the status of all workspaces of the context in a table (or, with `--output json`,
  a list). The statuses are retrieved concurrently, each within `--timeout`, and the status of a machine that
  several workspaces share is only retrieved once. A workspace whose status can't be
  retrieved, including one whose config can't be loaded, is shown as `Error`, and the command exits with an
  error after the others are shown. With `--output json` it has an `error` field instead, and the command
  succeeds so that the other statuses can be used.

### Changed

- Kubernetes workspaces build their dev container with `ghcr.io/curityio/dockerless:0.3.0` instead of
  `ghcr.io/loft-sh/dockerless:0.2.0`. Its source is now in this repository (`dockerless/`), built on the maintained
  [osscontainertools/kaniko](https://github.com/osscontainertools/kaniko) v1.28 instead of loft-sh's patched copy
  of Google's archived kaniko 1.9.2. The `DOCKERLESS_IMAGE` option of the kubernetes provider still overrides it.
  It also fixes these dockerless problems:
  - It checks registries' TLS certificates. It used to accept any certificate, and plain HTTP, for base images
    and the registry cache; the kubernetes provider's new `DOCKERLESS_INSECURE` option allows that again.
  - Workspace users can no longer run commands as root: `/.dockerless` was writable by everyone and on `PATH`,
    where DevPod's commands, which run as root, looked for `sh` and `su`.
  - A Dockerfile's `USER` can be a uid without a passwd entry, or have a group (`1000:1000`); the pod used to stop.
  - The container's processes get the variables the pod was started with, such as `containerEnv`, as with docker.
  - The build no longer leaves a copy of the files it changed on the pod's disk, no longer looks for cached
    layers on Docker Hub when no registry cache is set, and writes the image config so that the pod can't
    read it half-written.
- `devpod upgrade` only upgrades to a newer stable release: it compares versions instead of installing the latest
  release whenever it differs from the running one, which could downgrade the CLI, and it never picks a
  pre-release or a tag that isn't a plain `major.minor.patch` version. It checks that it can replace the binary
  before downloading anything, without touching it (directory permissions, sticky directories, immutable and
  append-only flags, and on Windows access control lists and other processes holding the file), accepts
  `--version` with or without the leading `v` (and for any release, not just recent ones), and has a new
  `--dry-run` flag that only reports whether a newer version is available, and fails if the upgrade would fail.
  The new binary keeps the mode and owner of the one it replaces, and the upgrade warns if the current user
  can't give it the same owner or group. When the CLI runs through a symlink, the upgrade downloads the new
  release next to the file the link points to and points the link to it, leaving the previous release alone.
  DevPod no longer depends on `rhysd/go-github-selfupdate` and the five modules it brought in.
- `devpod up` of a local folder in a git repository only uploads the files git doesn't ignore, instead of the
  whole folder, when the workspace runs on another machine or in Kubernetes. Ignored files (build output,
  `node_modules`, ...) and nested repositories and git worktrees stay behind. Instead of the repository's
  `.git`, the workspace gets a shallow one with the checked out commit, the branch, its upstream branch and the
  remotes, which is enough to commit and push; so does each checked out submodule. `.devpodignore` takes
  precedence: its patterns leave out more files, and its negation (`!`) patterns upload files git ignores
  (`!.git` uploads the whole `.git`). See
  [Which files are uploaded](https://devpod.curityio.net/developing-in-workspaces/create-a-workspace#which-files-are-uploaded).

### Fixed

- The git identity that DevPod gives a dev container is the one git uses in the repository the workspace comes
  from (its local folder, or the directory `devpod up` runs in), including the repository's config and matching
  `include` and `includeIf` directives. DevPod used to read only `~/.gitconfig` without its includes, an issue
  inherited from upstream, so a work identity kept in an `includeIf` block was ignored and workspaces committed
  with the global (often personal) email. `devpod up` saves the repository's identity with the workspace, so
  later connections from anywhere use the same one; outside a repository it saves nothing, and the container
  gets the global identity (now with its includes) when it connects. A dev container that already has an
  identity keeps it, including those of existing workspaces: use `devpod up --recreate` to give it the new one.
- `devpod up` of a Kubernetes workspace recreates the workspace's pod when it is dead (its phase is `Failed`,
  `Succeeded` or `Unknown`, its dev container has terminated, or it is being deleted), keeping the workspace's
  persistent volume claim. It used to reuse such a pod, for example after the node restarted, and then time out
  waiting for the agent, an issue inherited from upstream.
- `devpod provider add --use=false` and `devpod provider update --use=false` no longer silently discard `-o`
  options, an issue inherited from upstream. The options are saved and the provider is initialized, but the
  default provider is not changed. `devpod provider add --from-existing --use=false` likewise keeps the template
  provider's options.

## v0.8.0 (2026-10-20)

### Added

- Workspaces can keep using git while nobody is connected, e.g. for AI agents. With the new `GIT_SSH_TO_HTTPS`
  context option (on by default when `SSH_AGENT_FORWARDING` is `false`), git in the workspace uses https instead
  of ssh for the workspace's hosts, with credentials that the dev container provides. `GIT_SSH_TO_HTTPS_HOSTS`
  adds hosts and explicit rewrites. See
  [Run Workspaces Unattended](https://devpod.curityio.net/developing-in-workspaces/unattended-workspaces)
  ([#17](https://github.com/curityio/devpod/pull/17)).

### Fixed

- Security hardening of the SSH server that DevPod runs in the dev container ([#22](https://github.com/curityio/devpod/pull/22)), for issues
  inherited from upstream:
  - A reverse forward of a unix socket (as GPG agent forwarding uses) no longer deletes whatever is at the
    socket path. DevPod only replaces a socket that nothing listens on and that belongs to the server's user (or
    to anyone, when the server runs as root), and refuses the forward otherwise. Before, a second session
    forwarding the same socket took it over, and ending either session removed it for both.
  - The directory of a browser IDE's shared ssh-agent socket (`/tmp/auth-agent-<id>`) must be a real directory
    owned by the server's user with mode 0700, and the socket has mode 0600. Before, the server used whatever
    was at that path, so another user in the container could create it first. Ending a session removes the
    directory only if it is empty, so it doesn't take the socket from the next session.
  - One SSH connection can no longer cancel another connection's TCP or unix socket reverse forward: forwards
    are tracked per connection instead of by address only.
- Automatic language detection ([#22](https://github.com/curityio/devpod/pull/22)), used when `devcontainer.json` has no image, Dockerfile or Compose file, now
  recognizes C++, C# and PHP projects, and no longer ignores files whose names merely contain `env`, `dist` or
  `cache`.
- When a required provider option without a list of allowed values has no value, DevPod prompts for it in the
  terminal again ([#22](https://github.com/curityio/devpod/pull/22)). Before, the prompt failed with "please provide options to select from".
- `devpod` log files (such as the agent daemon's) are rotated at 10 MB as intended, instead of 10 TB ([#22](https://github.com/curityio/devpod/pull/22)).
- `devpod upgrade` and the CLI's newer-version check use this fork's releases on `curityio/devpod`
  ([#20](https://github.com/curityio/devpod/pull/20)). Before,
  they used upstream `loft-sh/devpod`, so `devpod upgrade` replaced the CLI with an upstream binary.
- `postStartCommand` now runs again when DevPod starts a stopped dev container, e.g. on `devpod ssh` or
  `devpod up` ([#18](https://github.com/curityio/devpod/pull/18)). It was skipped because DevPod compared the container's start time from before it was started.
- Ending a session no longer removes credential helpers that the user or the dev container added to the
  `[credential]` section of the global git config; only DevPod's own helper is removed ([#17](https://github.com/curityio/devpod/pull/17)). While a session is
  active, git asks those helpers before DevPod's.
- `SSH_AGENT_FORWARDING=false` now also stops forwarding the ssh-agent into the dev container's lifecycle
  commands and into IDE connections ([#17](https://github.com/curityio/devpod/pull/17)): the workspace's entry in `~/.ssh/config` gets `ForwardAgent no`.
  Before, it only applied to `devpod ssh` sessions.
- git in the dev container no longer refuses to use the workspace folder with "detected dubious ownership" when
  the folder isn't owned by the container user, e.g. with Docker Desktop on macOS and Windows ([#17](https://github.com/curityio/devpod/pull/17)). DevPod adds the
  workspace folder to `safe.directory` in the system git config.
- The workspace config that the agent saves on the machine no longer contains the CLI options of the last
  `devpod up`, such as `--workspace-env` values, as was intended ([#17](https://github.com/curityio/devpod/pull/17)).

### Changed

- DevPod no longer depends on any `github.com/loft-sh` Go module ([#22](https://github.com/curityio/devpod/pull/22)), as these are no longer maintained. The logger
  (`loft-sh/log`) is now part of `pkg/log`, the SSH server (`loft-sh/ssh`, a fork of `gliderlabs/ssh`) is
  `pkg/ssh/sshd`, and language detection (`loft-sh/programming-language-detection`) is in `pkg/language`. The
  unmaintained libraries they used are gone too: terminal prompts use `charmbracelet/huh` instead of the archived
  `AlecAivazis/survey`, tables are rendered by DevPod instead of an old `olekukonko/tablewriter`, and
  `mgutz/ansi`, `acarl005/stripansi`, `k0kubun/go-ansi` and `anmitsu/go-shlex` are replaced by a few lines of
  code.
- The DevPod CLI embeds the Linux agent for amd64 and arm64 ([#19](https://github.com/curityio/devpod/pull/19)),
  whatever platform it runs on, and copies it into machines and dev containers itself. It no longer downloads the
  agent from GitHub releases, so the agent always has the same version as the CLI, and workspaces can be created
  without access to GitHub. The `AGENT_URL` context option, the `DEVPOD_AGENT_URL` environment variable, the
  provider's `agent.downloadURL` and the desktop app's "Agent URL" setting are removed.
- When DevPod replaces the agent of an existing dev container that a different DevPod version set up, it warns that
  you may want to re-create the workspace with `devpod up --recreate`
  ([#19](https://github.com/curityio/devpod/pull/19)).
- The `devpod` binary is about 40% smaller ([#21](https://github.com/curityio/devpod/pull/21)): the stripped
  linux/amd64 build went from 68 MB to 41 MB (20 MB to 14 MB gzipped). The Kubernetes driver and the in-cluster
  registry keychain now use a small client for the core/v1 and rbac/v1 APIs instead of client-go's clientset,
  which linked every Kubernetes API group, and the built-in Amazon ECR keychain is gone (see Removed).
- The Windows e2e tests, which needed Loft's self-hosted Windows runner, are replaced by
  `windows-tests.yaml` ([#16](https://github.com/curityio/devpod/pull/16)). It builds the CLI and runs
  the unit tests on GitHub's `windows-latest` runners, which can't run the Linux containers the e2e
  tests use.

### Removed

- The hidden `devpod agent container ssh-server` command ([#22](https://github.com/curityio/devpod/pull/22)). Only DevPod Pro started it, and it accepted any
  SSH client without authentication and ran its shell as whichever user the client named.
- The built-in Amazon ECR registry keychain ([#21](https://github.com/curityio/devpod/pull/21)), which DevPod used when it ran inside a Kubernetes pod, together
  with the AWS SDK it needed. To use ECR, configure
  [`docker-credential-ecr-login`](https://github.com/awslabs/amazon-ecr-credential-helper) as a credential
  helper in the Docker config; see
  [Private registries](https://devpod.curityio.net/how-it-works/deploy-k8s#private-registries). The Azure
  Container Registry and Google keychains are kept.

## v0.8.0-alpha.1 (2026-10-16)

First release from `curityio/devpod`.

### Removed

- **DevPod Pro (Loft platform)**
  ([#7](https://github.com/curityio/devpod/pull/7)): every Pro feature and reference to it is gone.
  - CLI: `devpod pro`, `devpod ping`, `devpod up --reconfigure`, `devpod list --skip-pro`
    and the hidden global `--owner` flag.
  - The built-in `pro` provider, and provider types that only Pro used (`exec.proxy` and
    `exec.daemon` in `provider.yaml`).
  - Platform code:
    - The platform client, Pro instances and Pro workspace metadata.
    - Tailscale networking between the user's machine and Pro workspaces.
    - The platform git cache, remote builder and environment templates.
    - Platform credentials and kubeconfig injection into containers.
    - The `LoftConfig` and `KubeConfig` agent tunnel calls.
  - Desktop app: the Pro views, login, deep links (`devpod://import`, `devpod://pro/...`),
    tray menu, daemon and settings.
  - Go dependencies only needed for the platform, including the Loft API clients
    (`loft-sh/api`, `agentapi`, `apiserver`, `admin-apis`), Loft's Tailscale fork and parts of the
    Kubernetes server libraries. This removed 98 modules (about 1.1 million lines) from `vendor/`.
- **JetBrains Fleet support**: JetBrains discontinued Fleet. Workspaces saved with `fleet` as their
  IDE fall back to `none` with a warning, and `--ide fleet` now fails.
- **Telemetry** ([#14](https://github.com/curityio/devpod/pull/14)): the CLI no longer sends usage
  events to Loft. The `TELEMETRY` context option, the `DEVPOD_DISABLE_TELEMETRY` environment variable
  and the desktop Telemetry setting are gone, so `devpod context set-options -o TELEMETRY=false` now
  fails.
- **Windows e2e jobs** in `e2e-tests.yaml`: they needed Loft's self-hosted Windows runner.

### Changed

- The documentation is published on this repository's GitHub Pages site,
  [devpod.curityio.net](https://devpod.curityio.net/), instead of Loft's devpod.sh
  ([#9](https://github.com/curityio/devpod/pull/9), [#15](https://github.com/curityio/devpod/pull/15)).
  Links in the README, guides and desktop app point there. The Netlify config and Loft's Algolia
  search are removed, so the docs have no search for now.
- The desktop app checks for updates in `curityio/devpod` GitHub releases instead of Loft's update
  server ([#7](https://github.com/curityio/devpod/pull/7)).
- Links point to `curityio/devpod` instead of `loft-sh/devpod`, the README has a hard-fork note and
  Curity branding, and links to Loft's website, Slack, blog and X accounts are removed.
- The desktop app verifies updates with Curity's signing key instead of Loft's
  ([#14](https://github.com/curityio/devpod/pull/14)).
- The IDE and built-in provider icons are served from
  [devpod.curityio.net/icons](https://devpod.curityio.net/icons/) instead of devpod.sh
  ([#14](https://github.com/curityio/devpod/pull/14)).
- Release installers and binaries are not code-signed, because the fork has no Apple or Windows signing
  certificates yet. macOS and Windows show a warning the first time the desktop app is opened or installed.
- Kubernetes image pull secrets use `noreply@curity.io` as their email.

### Fixed

- `.devpodignore` is applied when the workspace folder is streamed into the container as a mount
  (e.g. with the Kubernetes provider).
- `devpod up` no longer hangs when the container dies after setup.
- `devpod ssh` no longer logs a spurious error when the container tunnel is closed.
- The CLI no longer panics when the container requests git credentials during setup (e.g. a
  `postStartCommand` that clones over HTTPS).
- Config files are written atomically, so concurrent devpod commands no longer fail with
  "unexpected end of JSON input".
- CI:
  - e2e tests accept `CAP_`-prefixed capabilities.
  - e2e test images are built on Debian bookworm.
  - The `go-licenses` workflows work with the toolchain selected by `go.mod`.
