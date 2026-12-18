# Attribution and source provenance

ProTest is maintained by [Wiesław Šoltés](https://github.com/wieslawsoltes).
It contains software from the AvaloniaUI project, distributed under the MIT
license in [licence.md](licence.md).

The headless platform, original xUnit adapter, shared headless tests, signing
key, and public-key declaration were imported from
[`wieslawsoltes/Avalonia` at `6b6c573a03599510b568033757f59c908f7328a7`](https://github.com/wieslawsoltes/Avalonia/tree/6b6c573a03599510b568033757f59c908f7328a7).
The renderer implementation in
`src/Headless/Avalonia.Headless/HeadlessPlatformRenderInterface.cs` was based on
[Avalonia 12.1.4](https://github.com/AvaloniaUI/Avalonia/tree/2d79ba55fae1b1e71c69f93a668080c9029e6a31).
ProTest adapts it to the geometry APIs in
[Avalonia 12.2.0](https://github.com/AvaloniaUI/Avalonia/releases/tag/12.2.0).
The headless platform and shared tests for ProTest 12.2.2 were synchronized with
[Avalonia 12.2.2](https://github.com/AvaloniaUI/Avalonia/tree/544998eebf83ef4682b3201b40118a5554f9a69d/src/Headless).

ProTest changes include standalone NuGet dependencies, package metadata,
the xUnit 4.x adapter, cancellable session shutdown and cleanup, regression
and package-consumer tests, and build and release automation. Original C#
namespaces and the `Avalonia.Headless` assembly identity are retained; adapter
projects, assemblies, and packages use `.v3` and `.v4` suffixes. Compatible
adapter source files are linked into both projects. ProTest is an independent
distribution, not an official Avalonia or xUnit package.

`build/avalonia.snk` is the signing key deliberately distributed in Avalonia's
public source repository. It preserves the assembly identity used by
Avalonia's `InternalsVisibleTo` declarations; it is not a NuGet publishing
credential. NuGet publishing uses a separate GitHub OIDC trusted-publishing
policy.

Third-party NuGet dependencies retain their own licenses and ownership.
