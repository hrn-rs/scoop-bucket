# hrn-rs/scoop-bucket

[Scoop](https://scoop.sh) bucket for [hrn](https://github.com/hrn-rs/hrn) and [hrn-desk](https://github.com/hrn-rs/hrn-desk).

```powershell
scoop bucket add hrn-rs https://github.com/hrn-rs/scoop-bucket
scoop install hrn hrn-desk
```

| App | Installs | Notes |
| --- | --- | --- |
| `hrn` | `hrn.exe`, `hrn-ast.exe` | |
| `hrn-desk` | `hrn-desk.exe` | adds a Start Menu shortcut `hrn desk` |

Windows x64 only. Manifests pin the release archive SHA-256 from each release's `SHA256SUMS.txt`, and `checkver`/`autoupdate` track new GitHub releases.

Update with `scoop update hrn hrn-desk`.
