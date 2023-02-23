Direct3D (or "Microsoft® Direct3D®" as the docs exclusively refer to it) is the hardware accelerated graphics component of DirectX, which is a pretty large collection of low level libraries for Windows. Documentation for Direct3D 9 is still pretty common, but Direct3D 8 is hard to come by. This page aims to collect all that information in one place.

- [DirectX 8 documentation](https://alpyne.me/archive/dx8/) (unofficial mirror)
- [Direct3D 9 documentation](https://learn.microsoft.com/en-us/windows/win32/api/_direct3d9/) (official)
- [Display driver design guidelines](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/)
  - [Direct3D Shader Codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/direct3d-shader-codes) - Essential to understand compiled/assembly VS and PS shaders.

Direct3D 8 headers:
- You can get the D3D8 headers from [older versions of the DirectX 9 SDK](https://github.com/NovaRain/DXSDK_Collection).
- apitrace also maintains copies [here](https://github.com/apitrace/dxsdk)

DirectX 8 SDK (including headers and original CHM docs):
- [8.1 Full](https://archive.org/details/dx81sdk_full) - The full final DirectX 8 SDK with docs.
- [8.1b](https://archive.org/details/dx81b_sdk)
- [8.1 Extras](https://archive.org/details/dx81sdk_extras) - (Includes Japanese docs, DX7 word docs, PDBs, 3ds Max/Maya Tools)
- [8.0a](https://archive.org/details/dx8a_sdk)
- [8.0](https://archive.org/details/dx8sdk)

You can generate HTML from chm docs using [archmage](https://github.com/dottedmag/archmage) and probably other tools.