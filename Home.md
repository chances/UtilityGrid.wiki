Welcome to the UtilityGrid wiki!

## Helpful Links

### C#

- [.NET Core Platform Conditional Compilation](https://blog.magnusmontin.net/2018/11/05/platform-conditional-compilation-in-net-core/) for doing the platform stuffs in [GraphicsDeviceUtils.cs](https://github.com/chances/UtilityGrid/blob/5364ae35bcc1d90a4b2ab798bc2aceaeffd55675/Game/GraphicsDeviceUtils.cs)
- [Constructive Solid Geometry](https://github.com/praeclarum/Csg)
- GUIs:
  - [Avalonia SkiaSharp Renderer](https://github.com/AvaloniaUI/Avalonia)
    - [Render to Bitmap](https://github.com/AvaloniaUI/Avalonia/issues/2464): I implement [`IRenderTargetBitmapImpl`](https://github.com/AvaloniaUI/Avalonia/blob/1f16de477e4317a125e85f16430457911df7f5b6/src/Avalonia.Visuals/Platform/IRenderTargetBitmapImpl.cs) that binds to a Veldrid Texture?
    - Calculating DPI
      - [mac OS](https://stackoverflow.com/questions/12589198/how-to-read-the-physical-screen-size-of-osx/12589799#12589799)
      - [Linux](https://stackoverflow.com/questions/2621439/how-to-get-screen-dpi-linux-mac-programatically)
  - Examples shown with bgfx library
    - [cetech](https://github.com/cyberegoorg/cetech) - "flat" buttons, tabs, panes, etc.
    - [crown](https://github.com/dbartolini/crown) - better, "pretty" gradient buttons, tabs, panes
    - [vg-renderer Vector Graphics](https://github.com/jdryg/vg-renderer#readme)
  - [Ultralight](https://github.com/ultralight-ux/Ultralight)
    - https://github.com/mono/CppSharp/blob/master/docs/GeneratingBindings.md
    - https://sharpgentools.readthedocs.io/en/latest/getting-started.html
  - [Servo](https://github.com/servo/servo/issues/22681)
- Native Integration
  - mac OS:
    - [VeldridNSViewExample](https://github.com/mellinoe/VeldridNSViewExample/blob/master/VeldridNSViewExample/ViewController.cs)
    - [VeldridView](https://github.com/equinox2k/VeldridPBR/blob/master/Veldrid.Mac/VeldridView.cs) (VeldridPBR)
  - Windows
    - [vulkan-test.exe](https://github.com/skeeto/vulkan-test) - Test for presence of Vulkan
    - Run game loop off the UI thread
    - [UWP XAML SwapChainPanel](https://docs.microsoft.com/en-us/windows/uwp/gaming/directx-and-xaml-interop#swapchainpanel-and-gaming) (Works on Xbox, too! 😄)
    - [SwapchainSource:CreateUwp()](https://github.com/mellinoe/veldrid/blob/a1861fc5589e5d1188e5032496378b93fee84f57/src/Veldrid/SwapchainSource.cs#L33)
  - Xamarin.Android
- Deployment
  - [ILLinker](https://github.com/mono/linker/blob/master/src/ILLink.Tasks/README.md) - Modern ILMerge
  - [CoreRT](https://github.com/dotnet/corert/blob/master/Documentation/README.md) - Compile to Native executables

### JS

- https://gfx-rs.github.io/2019/03/06/wgpu.html - WebGPU with reference implementations
- [WebIDL -> TypeScript](https://lists.w3.org/Archives/Public/public-nextweb/2013Jan/0137.html) - To convert WebGPU IDL to TS library

### Godot

- [Trackball Camera](https://github.com/Goutte/godot-trackball-camera)
- [Godot Pannable Camera](http://michaelb.org/godot-pannable-camera/)
- [How to move forward](https://godotdevelopers.org/forum/discussion/18384/how-to-move-forward)
- [Gotdot supports CSG](https://godotengine.org/article/godot-gets-csg-support) (Union, Intersect, & Subtract shapes)