AMDGPU_TOP flatpak manifest
============================

This flatpak manifest bundles
[AMDGPU_TOP](https://github.com/Umio-Yasuno/amdgpu_top).

The manifest allows full device access.

Run `flatpak run io.github.umio_yasuno.amdgpu_top` instead of running
`amdgpu_top`. Or add to your `~/.bashrc` or `~/.zshrc`:
``` shell
alias amdgpu_top='flatpak run io.github.umio_yasuno.amdgpu_top'
```
