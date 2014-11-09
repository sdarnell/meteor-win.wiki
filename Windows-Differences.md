# Windows differences

On this page I wanted to record the differences about Windows that affected this port. 

## Filesystem
- Symlinks
    - there are a number of variants but no direct equivalent that can be used without privilege, and tools handle them badly.
    - git doesn’t handle symlinks in repos (version-parser.js)
    - node support for symlinks (dir junctions) was/is broken

- Path limit (260) mainly tools issue as node/libuv handles then reasonably well
- Has more invalid chars in filenames (e.g. colon)
    See <http://msdn.microsoft.com/en-gb/library/windows/desktop/aa365247(v=vs.85).aspx>
- Has some reserved file names (NUL, CON, PRN, AUX etc.)
- Uses a different path separator (path.sep)
- Uses a different separator between paths (path.delimiter)
- Unable to remove file in use
- Unable to remove directory if non-empty, or in use
- Unable to rename filed/directory if in use
- File permissions don’t map well to the unix chmod values

## Process
- No exec(2), only spawn (kexec npm package isn’t supported on Windows) 
- No signals (e.g. SIGHUP2) (see <http://nodejs.org/api/process.html#process_signal_events>)
- No easy/reliable way of getting process command line (managing mongod)

## Tools
- No curl, unzip, or sh/ksh/bash
- Scripting alternatives:
    - CMD (esoteric to say the least)
    - PowerShell is good and installed on Win7+. Scripts are disabled by default though (execution policy - user can override).
    - .js and vb scripts are possible, but often disabled by security policy.

- In unix shells, mktemp is often missing
- No built in tool that will unpack an archive from the command line (zip) other than CAB files (yuk!).
    Explorer will do it from the GUI but very hard to drive via command line rundll.

## Misc
- There is no straight mapping for `$HOME`
- Due to roaming profiles don’t put much in `%HOMEDRIVE%%HOMEPATH%` or `%APPDATA%`
- Better to use `%LOCALAPPDATA%` (not present on XP, so use `%APPDATA%` as it didn't have roaming profiles anyway)
- Windows is IPv6 enabled by default and will try v6 first (localhost).
- Text files conventionally have \r\n line separators rather than just \n
- Console colours: Console background is by default black and dark blue log messages are very hard to to see.
- Console support for ANSI sequences seems to be less consistent than unixes (\r doesn’t stay on same line)

## Node.js specific
- Fibers is less stable on Windows due to the way V8 isolate is identified from thread locals. (Future V8 versions provide access to the isolates) 
- Console output is non-blocking on windows (unlike on unix)
