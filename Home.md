Welcome to the pyinstaller fork wiki!

The goal here is to implement animated GIF splash screens and then submit a PR upstream.

# Notes

## Relevant files

### Bootloader files

The pyinstaller bootloader has some C code that manages starting up the tcl interpreter in its own thread and executing a script.
The relevant files are [bootloader/src/pyi_splashlib.h](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splashlib.h), [bootloader/src/pyi_splashlib.c](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splashlib.c), [bootloader/src/pyi_splash.h](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.h), and [bootloader/src/pyi_splash.c](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.c). These files are unlikely to require any changes.

In [bootloader/src/pyi_splash.h, line 100](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.h#L100), we can see that `struct SPLASH_CONTEXT` contains a `char* script`, which is the entire tcl script (as a string) that gets assembled.

[bootloader/src/pyi_splash.c, line 74](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.c#74) houses the `pyi_splash_setup()` function. This copies the script bytes from the bootloader header into the `SPLASH_CONTEXT`. Then, [on line 950](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.c#L950), inside the thread that executes the tcl interpreter (`_splash_init()`), it actually executes the script by calling `PI_Tcl_EvalEx()`.

I think PyInstaller calls some wrappers of [the tcl C API](https://www.tcl-lang.org/man/tcl/TclLib/contents.htm) that are named more or less the same as the normal C API calls.

In [bootloader/src/pyi_splash.c, line 943](https://github.com/maldata/pyinstaller/blob/gif-implementation/bootloader/src/pyi_splash.c#L943), you can see how the bootloader accesses the bytes of the image and then sets the tcl variable `_image_data` using the C API. All that splash screen data (including the image) gets archived in a binary blob when running the PyInstaller build. The bootloader then takes that data out of the archive and puts it in `_image_data` as described above.

### Python files

[PyInstaller/building/splash_templates.py, line L204, `build_script()`](https://github.com/pyinstaller/pyinstaller/blob/develop/PyInstaller/building/splash_templates.py#L204)

- Assembles the whole script string by concatenating string constants
- Options can be provided to customize the script

[PyInstaller/building/splash.py, line 415, `generate_script()`](https://github.com/maldata/pyinstaller/blob/gif-implementation/PyInstaller/building/splash.py#L415):

- Calls `build_script()`, which returns a tcl script as a string
- Optionally removes unnecessary whitespace from the script
- Writes the script to a file (file name can be provided as a kwarg in the `Splash` object's constructor)
- `Splash.__init__()` calls `generate_script()`

[PyInstaller/building/splash.py, line 330, in `Splash.assemble()`](https://github.com/maldata/pyinstaller/blob/gif-implementation/PyInstaller/building/splash.py#L330):

- Checks if it's a png or PILImage
- Does some resizing of the image if needed
- Puts a bunch of stuff, including the script itself, in a `SplashWriter` object
- `Splash` is a child of [`Target`](https://github.com/maldata/pyinstaller/blob/gif-implementation/PyInstaller/building/datastruct.py#L149), which calls `self.assemble()` in `__postinit__()` 

[PyInstaller/archive/writers.py, line L304](https://github.com/maldata/pyinstaller/blob/gif-implementation/PyInstaller/archive/writers.py#L304):

- Defines the `SplashWriter` object, which defines the header of the archive (and therefore, how you find the stuff in it, including the tcl script)
- The `SplashWriter` only seems to do things in its constructor

## Plan

1. Edit [PyInstaller/building/splash.py near line 330](https://github.com/maldata/pyinstaller/blob/gif-implementation/PyInstaller/building/splash.py#L330) to accommodate gif images. It may be easiest to do this by using `PIL`. Once the image is opened, [you can use the `GifImagePlugin`](https://pillow.readthedocs.io/en/stable/reference/plugins.html#module-PIL.GifImagePlugin) to see if there's an `n_frames` property.
1. The image data will get fed to a `SplashWriter` as usual, but we'll need to give it more info, like the type of image file, the number of frames, and the delay time of each frame
1. Pack that data in the `SplashWriter`, archive it as usual
1. Archive gets read by the bootloader, which now needs to recognize a different splash data context object
1. Data on frames gets passed to tcl

### Sample code for reading gif in python

Here's how we can read the duration of each frame / get the number of frames in python:

```python
from PIL import Image

img = Image.open("input.gif")
while True:
    try:
        frame_duration = img.info['duration']
        duration += frame_duration
        img.seek(img.tell() + 1)
    except EOFError:
        break
```

### Additional data to pass to tcl

The image data is already in the archive, we just need to add:

1. The number of frames. If it's one, we assume it's not a gif
1. An array of integers, one for each frame, representing the number of milliseconds for each frame
