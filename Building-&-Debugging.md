# Building

To build d8vk, you will need to perform a 32-bit build using the `build-win32.txt` cross file. See the README for a bit more info.

For development, use `./setup-dxvk.sh --symlink` to install symlinks to the DLLs you built to your `WINEPREFIX`.

If using Steam, you should instead create symlinks to `d3d9.dll` and `d3d8.dll` in `<proton install>/files/lib/wine/dxvk`.

HACK: You will have to edit `proton` in your Proton install and change `dxvkfiles` on line 918 to include `"d3d8"`. You will also want to make sure there is a file called `d3d8.dll` in `files/lib64/wine/dxvk` too otherwise Proton fails.

# Debugging

Debugging 32-bit programs on a 64-bit machine on Wine, often programs without debug symbols, can be quite difficult.

There are many [useful environment variables](https://github.com/AlpyneDreams/d8vk#debugging) for debugging DXVK. The [debug HUD](https://github.com/AlpyneDreams/d8vk#hud) is also essential and can tell you if you're using D3D8.

Before debugging, ensure you have set the right `WINEPREFIX` where you installed DXVK. The default is `~/.wine`.

## GDB

Run the following command:
```
gdb -x <path to WineReload.py> -ex run --args <wine executable> <target .exe> [args...]
```
- Make sure to get [`WineReload.py`](https://gist.github.com/AlpyneDreams/5f9fa9b5c4eb901a3547da13f2cf34e8)
- `<wine executable>` is the regular `wine` binary. The default is `/usr/bin/wine`
  - Proton will have its own version, e.g. `~/.local/share/Steam/steamapps/common/Proton - Experimental/files/bin/wine`
- `<target .exe>` is the Windows exe you wish to debug.
- `[args...]` is any optional arguments to pass to the exe


When you get your first `SIGUSR1`, run the GDB command `wine-reload` (or `wr`) to load debug symbols etc.
- And then execute `continue`
- After that, you shouldn't get another `SIGUSR1`
- If you don't ever get a `SIGUSR1` I suggest calling `__debugbreak();` in [`Direct3DCreate8`](https://github.com/AlpyneDreams/d8vk/blob/master/src/d3d8/d3d8_main.cpp#L27).
- You must run `wine-reload` *after* d3d8.dll is loaded.
