# tree

- **Purpose:** directory overview
- **Tier:** B
- **Use for:** visualizing directory structure
- **Prefer over:** recursive `ls`

## Details
- Always limit output: `tree -L 2 -I 'node_modules|.git|dist'` (add `--gitignore` in tree >= 2.0)
- Unbounded `tree` floods context
- Alternative: `fd -t d -d 2`

## Install
- `sudo apt install tree`
- `brew install tree`

## Instruction snippet
```md
- Use `tree -L 2 --gitignore` for structure; never run `tree` unbounded.
```
