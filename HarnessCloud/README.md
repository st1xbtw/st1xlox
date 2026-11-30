# Harness Cloud

Desktop AI video clipper with a liquid-glass interface.

## Windows installer

Open **Actions → Build Harness Cloud installer → Run workflow** to build the Windows installer.

The workflow restores the packaged project, installs Node dependencies, runs Electron Builder and uploads the generated `.exe` as an artifact.

For a public release, create a tag such as `v1.0.0`; the workflow will build the installer and attach the `.exe` to a GitHub Release.

## Project

The packaged application includes:
- liquid-glass desktop UI;
- local video import and URL source input;
- clip queue and project state;
- subtitle and safe-zone controls;
- smart crop modes;
- clip scoring/categories;
- transcript search;
- manual clip editor;
- export settings;
- Quality Check with automatic-fix action;
- banner library;
- screen border control;
- FFmpeg-based local rendering.

Note: the current packaged build contains the prototype AI pipeline; the external AI provider can be integrated separately without exposing its secret key in the repository.
