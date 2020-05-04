Here's how to use Kip in your project:

## For Visual Studio

1. Build `kip.lib` and `kip.dll` or download them from the most recent release (make sure you match your build architecture).
2. Add 'kip.lib;` to the start of Project > Properties > Linker > Input > Additional Dependencies.
3. Add the path to `kip.lib` to Project > Properties > VC++ Directories > Library Directories.
4. Set Project > Properties > Debugging > Environment to `PATH=%PATH%;` followed by the path to `kip.dll` OR place `kip.dll` into your working directory.
5. In your program's initialization, map some memory for Kip to use with either `MemoryMap(...)` function from `kipMemory.h` (make sure you include `kipMemory.h` or `kip.h`).
6. In your program's shutdown, unmap any memory you've mapped with `UnmapMemory(...)`.
7. Interpret any text as a Kip instruction with `InterpretLine(...)`.
8. Make sure you include `kip.dll` with your project when you share it!