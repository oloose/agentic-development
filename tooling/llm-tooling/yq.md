# yq (mikefarah)

- **Purpose:** YAML/TOML/XML/JSON querying and editing
- **Tier:** A
- **Use for:** CI configs, Kubernetes manifests, TOML/XML extraction, in-place edits
- **Prefer over:** `sed` on YAML

## Details
- jq-like syntax: `yq '.spec.containers[].image' f.yaml`, in-place `yq -i '.a.b = 1' f.yaml`
- Format conversion: `yq -p toml -o json f.toml`
- Two incompatible tools share the name; this entry is the Go version by mikefarah. Debian/Ubuntu `apt install yq` is the Python wrapper (jq-based) with different flags. Check `yq --version`

## Install
- `brew install yq`
- `sudo snap install yq`
- `go install github.com/mikefarah/yq/v4@latest`

## Instruction snippet
```md
- Query/edit YAML/TOML/XML with `yq` (mikefarah, jq-like syntax); use `yq -i` for in-place edits.
```
