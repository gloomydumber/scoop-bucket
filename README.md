# scoop-bucket

[![Tests](https://github.com/gloomydumber/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/gloomydumber/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/gloomydumber/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/gloomydumber/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for [kaeru](https://github.com/gloomydumber/kaeru), which
reopens your terminal tabs, and the coding agent sessions in them, after the terminal closes or
the computer restarts.

```pwsh
scoop bucket add gloomydumber https://github.com/gloomydumber/scoop-bucket
scoop install gloomydumber/kaeru
kaeru install
```

The manifest follows kaeru's GitHub releases: a scheduled workflow checks for a new release
every four hours and updates it.
