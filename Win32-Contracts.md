# Win32 contracts

A *contract* is a DLL's exported API that cork implements as built-ins in
the loader (`src/loader`). Scope comes from data: a function exists because a
measured game imports it (`data/census`), not because Windows has it.

| Status | Meaning |
|---|---|
| Done | Every function the measured games import is implemented |
| In progress | Partly implemented; more is added as games are measured |
| Not done | Wanted, nothing yet |
| Won't do | Out of scope; the link gives the reason |

"Done" is relative to the measured games (2 so far), not to Windows 98.
Function counts are entries in the loader's tables, as of 2026-12-04.

## Implemented

| Contract | Status | Functions | Notes |
|---|---|---|---|
| KERNEL32 | In progress | ~170 | memory (VirtualAlloc/Protect/Lock), files, modules, threads, sync, time (incl. DOS date/time conversion), strings, console stubs |
| USER32 | In progress | ~140 | windows, messages, timers, dialogs, input, button check state, cursors from PE resources, GetCursor |
| GDI32 | In progress | ~68 | solid brushes, pens, DIB sections, basic shapes |
| WINMM | In progress | ~39+ | timers, waveOut, MIDI/mixer subset; no-device stubs for joystick, aux, MIDI out, mixer, waveIn |
| DDRAW | In progress | 2 exports | `DirectDrawCreate` plus the COM objects behind it; IDirectDrawClipper (clip list) |
| DSOUND | In progress | 2 exports | `DirectSoundCreate` plus the COM objects behind it; software mixer |
| DINPUT | In progress | 1 export | `DirectInputCreateA`, IDirectInputA, system keyboard and mouse devices (DirectX 5 layout); state from the loader's key table and accumulated mouse delta; buffered data always empty; joysticks fail to create |
| SHELL32 | In progress | 3 | |
| ADVAPI32 | Done | 14 | |
| CRTDLL | Done | 20 | |
| VERSION | Done | 3 | |
| COMDLG32 | Done | 2 | |
| WSOCK32 | Done | stubs | every call fails by design; see [Won't do](Wont-Do#networking) |

## Not done

| Contract | Notes |
|---|---|
| DINPUT (deeper) | joysticks and other devices, buffered data, IDirectInput2 and later |
| DDRAW (deeper) | overlays, attached surfaces, EnumSurfaces, Duplicate beyond what games call |
| MSVCRT | only CRTDLL so far |
| COMCTL32 | common controls |
| OLE32 / OLEAUT32 | COM runtime |
| D3D / DPLAY / DMUSIC | no measured game needs them yet |

## Won't do

| Contract | Reason |
|---|---|
| Win16 (KERNEL/USER/GDI, NE executables) | [deferred](Wont-Do#win16) |
| Real networking (WS2_32, working WSOCK32) | [no network](Wont-Do#networking) |
