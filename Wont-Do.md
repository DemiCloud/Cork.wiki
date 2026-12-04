# Won't do

## Win16

cork loads PE only. Win3.1 programs are NE: segmented 16-bit code, far
pointers, Pascal calls and a different API. Supporting them needs a second
loader, LDT selector handling and 16-to-32 thunks. Most notable games shipped
a DOS or Win32 version. Deferred, not promised; revisit if the census's
`ne_only` count shows it matters. Full text: `docs/decisions.md`
("2026-12-04: Win16 (Windows 3.1) is deferred").

## Networking

There is no network under DOSBox Pure. WSOCK32 calls fail with
`SOCKET_ERROR` and `WSAStartup` reports `WSASYSNOTREADY`, so network
providers load but find no adapter (`src/loader/wsock.c`).
