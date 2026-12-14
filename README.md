# FreeBV plugins

The official list of community plugins for [FreeBV](https://github.com/MMorokk/FreeBV),
shown in FreeBV's **Plugins** window. The list only points at packages: each
publisher builds, signs and hosts their own, and every plugin asks for its
permissions on an install screen before it can do anything.

## Publish a plugin

1. Make a plugin (`freebv plugin new`, see
   [docs/PLUGINS.md](https://github.com/MMorokk/FreeBV/blob/main/docs/PLUGINS.md)),
   keep its source in a public repository, and sign a package with
   `freebv plugin pack`. Keep `plugin.key` to yourself; never commit it.
2. Upload the `.fbvp` somewhere that serves it over HTTPS, such as a release
   in your plugin's repository.
3. Open a pull request that adds your entry to `index.json`:

```json
{ "id": "hello", "name": "Hello board", "publisher": "You",
  "key": "<contents of plugin.pub>", "source": "https://github.com/you/hello",
  "description": "One line on what it does.", "kind": "viewer",
  "versions": [ { "version": "0.1.0", "api": "0.1",
    "url": "https://github.com/you/hello/releases/download/v0.1.0/hello-0.1.0.fbvp",
    "sha256": "<printed by freebv plugin pack>",
    "permissions": ["board.read", "ui.panel"], "revoked": null } ] }
```

A check downloads every listed package and runs `freebv-registry-check`: the
hash, the signature by the listed key, id, version, kind, API and permissions
must all match, the plugin must load, and `source` must be set. Its summary
lists what each plugin may do, so reviewers can read it at a glance. Once it
passes and a maintainer merges it, the plugin shows up in FreeBV on the next
refresh.

To ship a new version, add it to your entry's `versions`. A version that asks
for no new permissions can update with one click (or on its own, for users
who allow that); one that asks for more shows the install screen again.

## Rules

- Source must be public, under any licence (FreeBV's GPL has a
  [plugin exception](https://github.com/MMorokk/FreeBV/blob/main/LICENSE-PLUGIN-EXCEPTION)).
- Ask only for the permissions the plugin needs, and say why in the
  description or the source's README.
- One publisher key per plugin. A new key needs a pull request from the
  same GitHub account that added the entry, or an issue explaining why.
- No malware, tracking, or pretending to be someone else. Maintainers may
  remove or revoke any plugin.

## Revoking a version

Set its `revoked` to a short reason. FreeBV turns that version off for
everyone on their next refresh. Report a bad plugin by opening an issue.

## How it works

FreeBV reads `index.json` from
`https://raw.githubusercontent.com/MMorokk/FreeBV-plugins/main/index.json`.
The index pins each publisher's key and each version's SHA-256, so a changed
or swapped package is refused; the key is also pinned in the app on first
install. Plugins run as WebAssembly with no file, network or process access
beyond the FreeBV calls their granted permissions allow.

## Run your own list

Any git repository with an `index.json` in this format works. Users add it in
FreeBV's Plugins window by its link. Copy `.github/workflows/check.yml` to get
the same checks.
