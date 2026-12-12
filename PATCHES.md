# GPUI 0.2.2 X11 patch

This branch starts with the published `gpui` 0.2.2 crate archive, whose SHA-256 is `979b45cfa6ec723b6f42330915a1b3769b930d02b2d505f9697f8ca602bee707`. The normalized `Cargo.toml` from the archive and `LICENSE-APACHE` are retained. Cargo's generated `.cargo_vcs_info.json` registry metadata is omitted.

The patch presents the initial draw immediately only for the Linux X11 backend. It adds a backend predicate (false by default, true for X11), flushes the X11 connection after `MapWindow`, and exposes `Window::present` within the crate. Wayland keeps its existing lifecycle because presenting before `xdg_surface` is configured can fail. See [zed-industries/gpui#441](https://github.com/zed-industries/gpui/issues/441).
