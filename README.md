# Kodel plugin catalog

This repository is the catalog of plugins that Kodel shows in its window (Plugins › Browse). Each plugin is one file,
`plugins/<id>.yaml`, that names the plugin's repository on GitHub and the commits of its versions. CI builds the
catalog's index from these files and publishes it to `https://releases.kodel.ai/plugins/v1/index.json`, which every
Kodel node reads.

The catalog runs none of a plugin's code: the build fetches each version at its commit, checks its manifest as a node
would and copies its icon, screenshots, README and changelog. A node still asks the person to trust a plugin before it
runs.

## Add a plugin

1. Your plugin's `kodel-plugin.yaml` uses `api: 2` and has `title`, `description`, `license`, `repository` and an
   `icon` (a PNG of at most 512×512 pixels and 1 MB). Screenshots are PNGs too.
2. Tag a release in your repository.
3. Open a pull request here that adds `plugins/<id>.yaml`, where `<id>` is the plugin's id:

   ```yaml
   id: my-plugin
   repository: https://github.com/<owner>/<repo>
   path: plugins/my-plugin        # only when the plugin is in a folder of the repository
   versions:
     - tag: v1.0.0
       commit: 0123456789abcdef0123456789abcdef01234567   # the full hash the tag points at
   ```

4. CI runs `kodel plugin catalog build . --check`. A reviewer checks the plugin and merges.

To publish a new version, add it to `versions` (newest anywhere; the build orders them) in a new pull request. The
commit is pinned: moving a tag later changes nothing in the catalog.

Plugins in the `kodelai` organization are marked official; every other plugin is shown as a community plugin with
its author.

## Check locally

```bash
npx -y @kodel-ai/kodel@alpha plugin catalog build . --check
```

## License

The files of this repository are under Apache-2.0. Each plugin keeps its own license.
