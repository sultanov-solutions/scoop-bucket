# Sultanov Solutions Scoop bucket

[![Tests](https://github.com/sultanov-solutions/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/sultanov-solutions/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/sultanov-solutions/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/sultanov-solutions/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifests for our tools.

```pwsh
scoop bucket add sultanov https://github.com/sultanov-solutions/scoop-bucket
scoop install sultanov/tray-remote-control
```

| App | What it is |
|-----|------------|
| [tray-remote-control](https://github.com/sultanov-solutions/tray-remote-control) | Tray icon for your Linux machines and Kubernetes clusters over plain SSH |

New versions are picked up automatically from the projects' GitHub releases (the Excavator
workflow checks every few hours).
