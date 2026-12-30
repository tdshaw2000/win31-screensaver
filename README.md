# Win31SS

A Windows 3.1 screensaver, written in C89 against the Win16 API and
cross-compiled with OpenWatcom 2.0. Currently just the skeleton: command-line
handling, window/preview/config modes, a placeholder bouncing-circle
animation, and `CONTROL.INI` settings persistence. The real visual and a
proper settings dialog come later.

## What's a `.SCR` file?

A Windows screensaver is an ordinary Win16 executable (same MZ/NE format as
a `.EXE`) that Windows invokes with a specific set of command-line switches
instead of running normally. It's just renamed to `.SCR` and dropped into
the Windows directory so Control Panel's Desktop applet can find it.
`WIN31SS.SCR` in this repo *is* `win31ss.exe`, byte-for-byte, renamed.

## Command-line contract

Windows (and the Desktop control panel) invokes the `.SCR` with one of:

| Invocation      | Behavior                                                        |
|------------------|------------------------------------------------------------------|
| (no args), `/s`  | Run fullscreen. Any mouse move (after the first) or key press exits. |
| `/c`             | Show the configuration dialog.        |
| `/p <hwnd>`      | Embed a live preview into the given child window handle. This is the Windows 95+ convention - Windows 3.1's Desktop applet has no preview box (confirmed on real hardware) and never sends `/p`, so this mode is unused on 3.1. |
| `/a <hwnd>`      | Password-change entry point. Not supported; this is a no-op.    |

`ParseCmdLine` in `src/win31ss.c` implements this, accepting both `/` and
`-` switch prefixes case-insensitively.

Settings persist to `CONTROL.INI` (Windows 3.1 predates the registry) under
the `[ScreenSaver.Win31SS]` section, via `GetPrivateProfileInt` /
`WritePrivateProfileString`.

## Building locally

Requires an OpenWatcom 2.0 install with `WATCOM` pointing at it (e.g.
`/opt/watcom`, with `$WATCOM/binl` the directory holding the Linux-hosted
16-bit tools):

```sh
export WATCOM=/opt/watcom
make
```

This produces `WIN31SS.SCR` in the repo root. `make clean` removes build
artifacts.

Under the hood, the Makefile mirrors the build recipe OpenWatcom ships in
its own Win16 samples (`samples/win/generic/win16`): compile with `wcc`
using `-zW` (which generates the callback thunks Windows 3.x needs, so no
module-definition `EXPORTS` section is required), link with `wlink` via a
generated directive file, then bind the compiled `.res` resources into the
linked `.exe` with `wrc`.

If you don't have OpenWatcom installed locally, build inside the Docker
image instead (see below) - it's the same environment CI uses.

## Docker / CI

`Dockerfile` installs OpenWatcom 2.0 on `debian:12-slim` by downloading and
extracting the `ow-snapshot.tar.xz` release asset (a ready-built copy of
the `$WATCOM` tree) rather than running OpenWatcom's interactive GUI
installer, which doesn't work headlessly:

```sh
docker build -t win31ss-build .
docker run --rm -v "$(pwd)":/work -w /work win31ss-build make
```

`.github/workflows/build.yml` runs on GitHub's hosted `ubuntu-latest`
runners on every push and pull request to `main`. It builds the same
Docker image fresh each run (no `actions/cache` or other Docker layer
cache) rather than pulling a pre-built one from a registry - the OpenWatcom
snapshot tag is pinned deliberately (see the note on `ARG OW_SNAPSHOT_TAG`
in the Dockerfile), so a cache isn't buying protection against a rolling
tag, and public repos get free unlimited hosted-runner minutes, so the
~30-60s cold download of the snapshot has no cost to offset. The job runs
the same five commands documented above - `docker build`, `docker create`,
`docker start -a`, `docker cp` to pull `WIN31SS.SCR` out of the stopped
container, then `docker rm` - then publishes the resulting binary with
`actions/upload-artifact`.

## Testing in 86Box

1. Build `WIN31SS.SCR` as above.
2. Get it into the guest - either:
   - **Shared folder**: if your 86Box machine config has a host directory
     mounted as a network/shared drive, drop `WIN31SS.SCR` there and copy it
     from within the guest, or
   - **Virtual floppy**: create a blank `.img` (e.g. with 86Box's Tools >
     New Floppy Image, or `mkfs.msdos` on a raw image on the host), copy
     `WIN31SS.SCR` onto it with `mcopy` (from `mtools`) or by mounting it as
     a loop device, then attach it as a floppy image in 86Box and copy the
     file from `A:\` inside the guest.
3. Copy `WIN31SS.SCR` into the Windows directory, `C:\WINDOWS`. Control
   Panel also searches `C:\WINDOWS\SYSTEM` (see `FindSavers` below), but
   the Windows directory is where the stock savers live. Don't put a copy
   in both - the list doesn't de-duplicate, so it appears twice.
4. Open **Control Panel > Desktop**. It'll appear in the Screen Saver list as
   **The Tim Saver 3000** (the `SCRNSAVE :` prefix is a hidden marker Control
   Panel requires internally to list the file at all - see the note below -
   but it isn't part of the displayed name). Use **Test** to run it
   fullscreen or **Setup** to open the config dialog.
5. There's no preview step: Windows 3.1's Desktop applet has no preview
   box, so selecting a saver in the list doesn't run it. **Test** is the
   only way to see it drawn.

Note: a `.SCR` won't run via File Manager's **File > Run** or double-click -
Windows resolves unrecognized extensions through a `WIN.INI` file
association, and `.SCR` isn't one of the built-in recognized executable
types (`.EXE`/`.COM`/`.BAT`/`.PIF`). This is normal for *any* `.SCR`,
including the ones bundled with Windows - it doesn't indicate a broken
build. Control Panel is the only intended entry point.

## How Windows 3.1 finds screensavers

Most of what follows was first worked out by trial and error (binary diffs
against stock savers, test builds on real hardware). It was later checked
against the Windows 3.1 Desktop applet's own discovery code, which is made
up of the functions `FindSavers`, `SaverDirSearch`, `GetSaverName`,
`AddSaverName` and `FreeSavers`. The excerpts below are trimmed from that
code. Anything not yet confirmed on hardware is marked as such.

### `FindSavers` - which directories are searched

Called when the Desktop applet fills its Screen Saver combobox. It searches
three places, none of them recursively:

```c
GetWindowsDirectory(szWindowsPath, sizeof(szWindowsPath));
GetSystemDirectory(szSystemPath, sizeof(szSystemPath));
LoadString(hInst, DESKTOP+15, szSaverSpec, sizeof(szSaverSpec)); /* "*.SCR" */
...
SaverDirSearch(hCombo, &DTALocal, szWindowsPath, szSaverSpec, FALSE);
SaverDirSearch(hCombo, &DTALocal, szSystemPath, szSaverSpec, FALSE);

/* Search for IWLIB.DLL in current path */
LoadString(hInst, DESKTOP+16, szSaverSpec, sizeof(szSaverSpec));
if (OpenFile("IWLIB.DLL", &ofstruct, OF_EXIST) != -1) {
   ... /* strip filename, leaving IWLIB.DLL's directory */
   SaverDirSearch(hCombo, &DTALocal, szSaverPath, szSaverSpec, TRUE);
}
```

- **The Windows directory and the System directory** are both searched for
  `*.SCR`, in exactly the same way. Confirmed on real hardware: a copy in
  `C:\WINDOWS\SYSTEM` is listed.
- **IdleWild** (the Entertainment Pack's screensaver add-on) is
  special-cased. If `IWLIB.DLL` is anywhere on the path, its directory is
  searched with a second pattern (string resource `DESKTOP+16`, not shown)
  and with `bAcceptAny = TRUE`. That flag is the only way to skip the
  `SCRNSAVE` marker check below.
- "(None)" is added last. Its index is used as the default selection.

`FindSavers` then picks which entry to select by reading
`SYSTEM.INI` `[boot]` `SCRNSAVE.EXE=` and matching it against each entry's
stored path:

```c
GetPrivateProfileString(szBoot, szSCRNSAVEEXE, szNone, szSaverPath, ...);
...
if (StrStrI(szSaverPath, pszComboPath)) { wIndex = i; break; }
```

The match ignores case and only checks that the entry's path appears
*somewhere in* the INI value, so it's not an exact comparison. The first
entry that matches wins.

### `SaverDirSearch` - which files are candidates

```c
bFound = DosFindFirst(szMessage, ATTR_ALL);
while (bFound) {
   OemToAnsi(lpDTALocal->szName, pNextFile);
   if (lpDTALocal->szName[0] != '.') {
      if (GetSaverName(szMessage, szNewPath, bAcceptAny))
         AddSaverName(hCombo, szMessage, szNewPath);
   }
   bFound = DosFindNext();
}
```

This is a plain DOS find-first/find-next on the wildcard. **The filename is
never checked beyond matching `*.SCR`.** On DOS it's always 8.3, and the
path buffers (120 bytes for the directory, 128 for directory plus name)
have plenty of room. Filename length can't break discovery. Only the
description length can (see below).

### `GetSaverName` - the `SCRNSAVE` marker check

This is the only check that decides whether a `.SCR` is a screensaver:

```c
_lread(fh, (LPSTR)&oeHeader, sizeof(oeHeader));
if (oeHeader.e_magic == EMAGIC && oeHeader.e_lfanew)
   lNewHeader = oeHeader.e_lfanew;
...
if (neHeader.ne_magic == NEMAGIC) {
   _llseek(fh, neHeader.ne_nrestab, 0);     /* non-resident name table */
   _lread(fh, (LPSTR)&cBytes, 1);           /* first entry: description */
   cBytes = ((int)cBytes < 119) ? cBytes : (char)119;
   _lread(fh, szSaverName, cBytes);
   szSaverName[cBytes] = 0;

   if (!lstrncmp(szSaverName, "SCRNSAVE", 8)) {
      nPos = lstrpos((LPSTR)&szSaverName[8], ':');
      OemToAnsi(&szSaverName[9 + nPos], pSaverName);
      nPos = lstrpos(pSaverName, ':');
      if (nPos)
         pSaverName[nPos] = 0;
      StripBlanks(pSaverName);
      bResult = TRUE;
   }
}
```

The file must start with an `MZ` header pointing to an `NE` header. (If
`e_lfanew` is zero, it looks for `NE` at offset 0 instead.) After that,
nothing about the executable itself is checked: no flags, target OS,
resources or exports. Only the first entry of the non-resident name table
(the module description) is read. It must contain:

- **`SCRNSAVE`, then a colon somewhere after it.** Only the 8 characters
  `SCRNSAVE` are compared. The space in our `SCRNSAVE : ...` is a stock
  convention, not a requirement. `SCRNSAVE:Foo` would list as "Foo" too.
- **The displayed name is the text after that colon.** `StripBlanks`
  trims spaces around it, and it ends at the next colon. So a name must
  not contain a colon: `SCRNSAVE : The Tim Saver: 3000` would show as
  "The Tim Saver".
- **It's read as the DOS (OEM) code page and converted with `OemToAnsi`.**
  That only matters for characters above 127.

**The description length byte is a signed `char`, which explains the
255-character crash.** Microsoft C's `char` is signed by default, so a
length byte of 128-255 reads as -128 to -1. That gets past the `< 119`
clamp, and `_lread` then treats it as an unsigned count of about 64K. It
copies the rest of the file into the 120-byte `szSaverName` buffer on the
stack and wrecks the stack. That's why a 255-byte description crashed
Windows straight back to DOS with no GPF dialog, the moment the Desktop
applet opened (which is when `FindSavers` runs). For the whole description,
including the `SCRNSAVE :` prefix:

| Length (bytes) | Behaviour |
|---|---|
| 1-118   | Read in full |
| 119-127 | Silently truncated to 119 |
| 128-255 | Stack overflow, crash (GPF or straight to DOS) |

Tests on Windows 3.1 agree: 29, 32 (stock), 50 and 127 bytes
all list without crashing, while 128 and 255 crash. The cut at 119 comes
from the source only, since the combobox clips the name before that point.
Control Panel's own `MAKEFILE` builds with
`cl -c -AMw -G2 -Gs -Os -W3 ...` and no `-J`, so `char` really is signed in
the shipped build.

The symptom varies because different file bytes land on the saved pointers
and return addresses. 255 bytes dropped straight to DOS, but 128 gave
"CONTROL caused a General Protection Fault in module KEYBOARD.DRV at
000A:08A1". The likely reason (inferred from the source, not traced) is that
`OemToAnsi` is exported by `KEYBOARD.DRV`, and `GetSaverName` calls it right
after the overflow, writing through its `pSaverName` argument, which the
overflow has just overwritten.

Long names are also clipped visually in the combobox, which has no
horizontal scroll, well before 118 bytes.

Two more quirks come from the helper functions in Control Panel's
`UTIL.C`:

- **`lstrpos` returns -1 when the character isn't found.** So for any
  description *without* a second colon (ours, and every stock saver's),
  `if (nPos) pSaverName[nPos] = 0;` writes a zero byte to
  `pSaverName[-1]`. That's one byte below `SaverDirSearch`'s `szMessage`
  buffer on the stack. It's harmless in practice, since every saver
  triggers it, but it is an out-of-bounds write.
- **`lstrncmp` is case-sensitive, and stops at the end of either string.**
  So a description that is only a *prefix* of `SCRNSAVE` (such as
  `SCRN`) also passes the check, and the code then reads past the end of
  the string. It's a curiosity, not something to rely on.

### `AddSaverName` / `FreeSavers` - the combobox entries

Each passing file is added to a **sorted** combobox. The display name is
the item text, and a `LocalAlloc`'d copy of the full uppercased path is
the item data. `FreeSavers` releases those copies. Consequences:

- The list is alphabetical by description, so directory order doesn't
  matter.
- **There's no de-duplication.** The same saver in both the Windows and
  System directories is listed twice (confirmed on real hardware).
- "(None)" sits at the top only because `(` sorts before letters. A
  description starting with `!`, `&` or `'` would sort above it.

None of this code launches a saver. That's covered next.

## How Windows 3.1 runs a screensaver

This comes from USER (`WINLOOP.C`, `MSSYSCMD.C`, `INLOADW.C`), Control
Panel (`CPOTHER.C`), and the shared framework Microsoft's own savers are
built on (`scrnsave/common/SKELETON.C`, the 3.1 equivalent of
`SCRNSAVE.LIB`).

### Settings

| Setting | Where | Read/written by |
|---|---|---|
| Which saver | `SYSTEM.INI` `[boot]` `SCRNSAVE.EXE=` | Control Panel writes the full uppercased path on **OK**. USER reads it each time it launches a saver. |
| Timeout (seconds) | `WIN.INI` `[windows]` `ScreenSaveTimeOut=` | Read once by USER at startup (`LW_LoadTaskmanAndScreenSaver`), changed with `SPI_SETSCREENSAVETIMEOUT`. |
| On/off | `WIN.INI` `[windows]` `ScreenSaveActive=` | Read at startup. When it's off, USER stores the timeout as a negative number. |
| Per-saver options and password | `CONTROL.INI`, in the saver's own section | The saver itself. |

If `SCRNSAVE.EXE=` is missing, the default USER uses is the string
`scrnsave.exe` itself.

### The idle timer (`WINLOOP.C`)

```c
if (!hwndSysModal && (iScreenSaveTimeOut > 0) && timeLastInputMessage)
{
    delta = (GetCurrentTime() - timeLastInputMessage);
    if ((DWORD)((WORD)iScreenSaveTimeOut * 1000L) < delta)
    {
        if (hwndActive && !(enhanced-mode windowed DOS box is active))
        {
            PostMessage(hwndActive, WM_SYSCOMMAND, (WPARAM)SC_SCREENSAVE, 0L);
            timeLastInputMessage = 0;
        }
    }
}
```

USER doesn't start the saver directly. It **posts `SC_SCREENSAVE` to
whichever window is active**, then disarms itself until the next input
message resets `timeLastInputMessage`. It doesn't fire if a system-modal
dialog is up, or if the active window is a windowed DOS box in 386
enhanced mode.

### The launch (`MSSYSCMD.C`, inside `DefWindowProc`)

```c
case SC_SCREENSAVE:
    if (fMessageBox || fMenu || hwndSysModal)
        break;
    GetPrivateProfileString(szBoot, szScreenSave, szScreenSave,
                            szBuff, sizeof(szBuff)-3, szSystemINI);
    lstrcat(szBuff, " /s");
    WinExec((LPSTR)szBuff, SW_SHOWNORMAL);
```

The actual launch happens in the active window's **default** handling of
`SC_SCREENSAVE`. A window that passes it through to `DefWindowProc` starts
the saver, and **that includes a screensaver's own window.** If the saver
is running, gets some input that it ignores (such as a small mouse twitch),
and stays idle for another timeout, USER posts `SC_SCREENSAVE` to the saver
itself. Passing that on to `DefWindowProc` `WinExec`s a second copy.
Microsoft's framework swallows it to prevent this (see below).

### Control Panel's Test and Setup buttons (`CreateSaverExecString`)

```c
if (wParam == OTHER_TEST)
    lstrcat(szTemp, " /s");   /* save (run the thing) */
else if (wParam == OTHER_SETUP)
    lstrcat(szTemp, " /c");   /* configure with CP as parent */
```

**Test** runs `<path> /s`, **Setup** runs `<path> /c`, and **OK** saves the
bare path (USER adds `/s` later). IdleWild `.IW` modules get a launcher
prefix from string resource `DESKTOP+17`. **Nothing in Windows 3.1 sends
`/p` or `/a`.** There's no preview, and passwords are handled inside each
saver.

### Microsoft's saver framework (`SKELETON.C`)

The conventions the stock savers follow:

```c
if (!(!lstrcmpi(szCmdLine,"/s") || !lstrcmpi(szCmdLine,"-s") ||
      !lstrcmpi(szCmdLine,"s")))
{
    if (!(!lstrcmpi(szCmdLine,"/c") || ... "-c" ... "c"))
        nRetVal = DoConfigureDialog(hInst, FALSE);  /* no parent */
    else
        nRetVal = DoConfigureDialog(hInst, TRUE);   /* parent = active window */
    goto GetOut;
}
if (!AppInit(hInst, hPrev, sw, szCmdLine))   /* returns FALSE if hPrev != NULL */
    ...
```

- **The whole command line is compared exactly** (any case). Only `/s`,
  `-s` or `s` runs the saver. `/c`, `-c` or `c` opens Setup, owned by the
  active window (Control Panel). **Anything else, including no arguments,
  opens Setup with no owner.**
- **A second instance won't run.** `AppInit` returns `FALSE` if `hPrev`
  is set.
- **The window** is a fullscreen `WS_EX_TOPMOST` `WS_POPUP` with a black
  background brush and no cursor.
- **`DefScreenSaverProc`** handles the standard behaviour:

  ```c
  case WM_SYSCOMMAND:
      if ((wParam == SC_SCREENSAVE) || (wParam == SC_CLOSE))
          return FALSE;
  ```

  It swallows `SC_SCREENSAVE`, which stops the re-launch problem described
  above, and `SC_CLOSE`. It exits when the mouse moves more than
  `THRESHOLD` (3) pixels in total from where it was first seen, on any
  mouse button or key press, or when the window loses activation
  (`WM_ACTIVATE`/`WM_ACTIVATEAPP` with `wParam == FALSE`). If a password is
  set, it shows the password dialog first.

### How this saver compares

`src/win31ss.c` differs from the framework in a few ways:

- **It doesn't handle `WM_SYSCOMMAND`,** so a re-fired `SC_SCREENSAVE`
  reaches `DefWindowProc` and starts a second instance. The
  `hPrevInstance` guard in `WinMain` then catches that second instance.
  This is the likely root cause of the duplicate fullscreen instance seen
  earlier. Swallowing `SC_SCREENSAVE` as the framework does is the proper
  fix.
- **With no arguments it runs fullscreen,** where the framework opens
  Setup. Windows itself never launches a saver without arguments, so this
  only matters if it's run by hand.
- **It supports `/p` and `/a`,** which Windows 3.1 never sends (see the
  [command-line contract](#command-line-contract)).

## Notes on Win16 / Windows 3.1 quirks

A few non-obvious things this project ran into, worth knowing before
debugging build or discovery issues again:

- **Control Panel's screensaver list is gated on a hidden marker, not the
  filename or a resource.** It only lists a `.SCR` whose NE
  non-resident-name-table entry (the module "description") starts with
  `SCRNSAVE`, followed by a colon. This isn't documented anywhere beyond
  vague old Microsoft KB articles ("Control Panel checks the header of each
  `.SCR` file for a specific code"). We first found it by pulling a stock
  Windows screensaver off the test VM and diffing its binary structure
  against ours with Wine's `winedump` tool. The exact rule, and the
  description length limit, are covered under `GetSaverName` in
  [How Windows 3.1 finds screensavers](#how-windows-31-finds-screensavers).
  The Makefile sets this via a
  `wlink` `option description 'SCRNSAVE : The Tim Saver 3000'` directive - it must
  come *after* the `system windows` and `name` directives in the `.lnk`
  file, or OpenWatcom's linker silently ignores it. A `STRINGTABLE`
  friendly-name resource (the modern Win95+/Win32 mechanism) was tried
  first and did *not* fix this - it's the wrong mechanism for Windows 3.1
  specifically.
- **OpenWatcom's `wlink` force-uppercases the NE name-table strings, with no
  option to disable it.** Both the module name (`name` directive) and the
  `option description` text get run through an unconditional `toupper()` -
  confirmed by reading `wlink`'s own source
  (`ResNonResNameTable()`/`WriteLoadU8Name()` in `bld/wl/c/loados2.c`,
  called with `ucase` hardcoded to `true`), not by trial and error. The
  original Microsoft `LINK.EXE` preserved case here, which is why stock
  screensavers show mixed-case names in Control Panel. Rebuilding `wlink`
  from a patched source tree isn't worth it for a cosmetic string, so the
  `Makefile` instead patches the linked `.exe` in place after `wlink`/`wrc`
  run: it locates the (same-length) uppercased text by byte search and
  rewrites it back to mixed case with `dd`, verified byte-for-byte to touch
  only those bytes and nothing else in the file.
- **`wcl` can't be used for linking in this OpenWatcom 2.0 build.** Passing
  a `.def` module-definition file to `wcl` makes it invoke the C compiler
  on the `.def` file itself (a real bug, not user error). That's why this
  project links with `wcc` (compile) + `wlink` (link) directly instead,
  mirroring OpenWatcom's own `samples/win/generic/win16` sample rather than
  using a `.def` file at all.
- **Some Win32-only APIs compile against the 16-bit headers with just a
  warning, then fail at link time.** `SetForegroundWindow` is one - it's
  Win32-only and doesn't exist in Win16, but the compiler only warns about a
  missing prototype rather than erroring; the actual failure only shows up
  as an `undefined reference` from the linker. Don't trust "it compiled" as
  proof an API is valid for Win16.
