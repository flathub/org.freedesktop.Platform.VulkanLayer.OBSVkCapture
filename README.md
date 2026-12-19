Vulkan Capture for OBS
======================

Tools to capture Vulkan/OpenGL applications with OBS. For instructions on how to use, see [this page](https://github.com/nowrep/obs-vkcapture#usage).

For this to work you also need the corresponding OBS VkCapture plugin for OBS Studio. This plugin is available as [`com.obsproject.Studio.Plugin.OBSVkCapture` on Flathub](https://github.com/flathub/com.obsproject.Studio.Plugin.OBSVkCapture).

Installation
-----------

This flatpak is an extension for the Freedesktop platform and is therefore not listed on the Flathub website.

To install this plugin you need to run this command in a terminal:

```
flatpak install org.freedesktop.Platform.VulkanLayer.OBSVkCapture
```

Permissions
-----------

The capture tools communicate with OBS through a unix socket. Recent obs-vkcapture versions use a filesystem pathname socket in `$XDG_RUNTIME_DIR/obs-vkcapture/` (with a fallback to the older abstract socket). The pathname socket works across flatpak's network-namespace isolation, so the captured application does NOT need networking permissions - it only needs read access to that directory:

```
flatpak override --filesystem=xdg-run/obs-vkcapture <APP ID>
```

To check if the application you're trying to capture has it, use the following command:
```
flatpak info --show-permissions <APP ID>
```
where `<APP ID>` is the ID of the application that you want to capture.
If your output contains a line looking like `filesystems=xdg-run/obs-vkcapture`, then
access is already enabled for that application.

OBS Studio itself needs the same grant (it is added to the flathub manifest). Note that this requires an obs-vkcapture build with the pathname-socket fallback; older builds used the abstract socket and needed `flatpak override --share=network <APP ID>` on the captured application instead.
