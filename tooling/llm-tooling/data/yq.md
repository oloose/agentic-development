# yq (mikefarah)

- **Purpose:** YAML/TOML/XML/JSON querying and editing
- **Tier:** A
- **Use for:** CI configs, Kubernetes manifests, TOML/XML extraction, in-place edits
- **Prefer over:** `sed` on YAML
- **Links:** [docs](https://mikefarah.gitbook.io/yq/) · [repo](https://github.com/mikefarah/yq)

## Details
- jq-like syntax: `yq '.spec.containers[].image' f.yaml`, in-place `yq -i '.a.b = 1' f.yaml`
- Format conversion: `yq -p toml -o json f.toml`
- Writing TOML (including `yq -i` on TOML files) needs 4.52.1 or later
- Two incompatible tools share the name; this entry is the Go version by mikefarah. Debian/Ubuntu `apt install yq` is the Python wrapper (jq-based) with different flags. Check `yq --version`

## Setup effort
- **Weight:** light
- **Requires:** single binary
- **Extra setup:** install via brew, snap or go: apt's `yq` is a different tool

## Install
<details><summary>Linux</summary>

- `sudo snap install yq`
- `go install github.com/mikefarah/yq/v4@latest`

</details>

<details><summary>macOS</summary>

- `brew install yq`

</details>

<details><summary>Windows</summary>

- `winget install MikeFarah.yq`

</details>

## Instruction snippet
```md
- Query/edit YAML/TOML/XML with `yq` (mikefarah, jq-like syntax); use `yq -i` for in-place edits.
```
