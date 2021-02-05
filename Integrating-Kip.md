Here's how to use Kip in your project:

## For Visual Studio

1. Build `kip.lib` and `kip.dll` or download them from the most recent release (make sure you match your build architecture).
1. Add `kip.lib;` to the start of Project > Properties > Linker > Input > Additional Dependencies.
1. Add the path to `kip.lib` to Project > Properties > VC++ Directories > Library Directories.
1. Set Project > Properties > Debugging > Environment to `PATH=%PATH%;` followed by the path to `kip.dll` OR place `kip.dll` into your working directory.
1. In your program's initialization, map some memory for Kip to use with either `kip::MemoryMap(...)` function from `kipMemory.h` (make sure you include `kipMemory.h` or `kip.h`).
1. After mapping some memory, set the stack pointer to a mapped address with the `kip::SetStackPointer(...)` function.
1. In your program's shutdown, unmap any memory you've mapped with `UnmapMemory(...)`.
1. Interpret any text as a Kip instruction with `InterpretLine(...)`.
1. Make sure you include `kip.dll` with your project when you share it!