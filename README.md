# Broadcast C++ Socket Server (LOCK/UNLOCK)

A simple multi-client TCP chat-style server with per-client lock control. Clients send text lines; the server broadcasts to other clients unless the sender has issued `LOCK`, in which case messages are temporarily suppressed until `UNLOCK`.

![C++](https://img.shields.io/badge/C%2B%2B-11%2B-blue) ![Sockets](https://img.shields.io/badge/Network-TCP-green) ![Platform](https://img.shields.io/badge/Platform-macOS-lightgrey)

## Overview
- **Server**: Accepts multiple clients, relays (broadcasts) text messages to all other clients.
- **Client**: Connects, reads server output, and sends raw lines from stdin.
- **Lock Control**:
  - `LOCK <label>` — pauses broadcasting from that client; messages still appear on server stdout.
  - `UNLOCK <label>` — resumes broadcasting and sends the `<label>` line to all others.
- **Commands**:
  - Client: `close` ends the connection.
  - Server (stdin): `quit` shuts down the server.

## Files
- [socket_srv.cpp](socket_srv.cpp) — multi-client server (broadcast + per-client lock)
- [socket_cl.cpp](socket_cl.cpp) — client that sends stdin to the server

## Build & Run

### Using the folder Makefile
```
cd h
make
# Start server (choose a port)
./socket_srv 12345
# In another terminal, start one or more clients
./socket_cl 127.0.0.1 12345
./socket_cl 127.0.0.1 12345
```

### Compile directly
```
# From h/
g++ -std=c++11 -pthread -o socket_srv socket_srv.cpp
g++ -std=c++11 -o socket_cl socket_cl.cpp
./socket_srv 12345
./socket_cl 127.0.0.1 12345
```

## Usage
- Type any line in a client window; other clients will see it.
- To pause your broadcasts:
  - `LOCK mysection` (any label)
  - While locked, your messages are not broadcast (but appear on the server stdout).
- To resume broadcasting:
  - `UNLOCK mysection` — the label line is broadcast; subsequent messages are again relayed.
- To close your client: `close`
- To stop the server: type `quit` in the server terminal.

## Implementation Notes
- Uses POSIX TCP sockets with `poll` for I/O multiplexing.
- Broadcast skips echoing to the sender.
- Lock state is tracked per client thread.

## Ideas to Extend
- Add server-side timestamps and usernames.
- Support `/commands` for lock/unlock, help, and list users.
- Persist message history, add rate limiting, or TLS.
# C-TCP-Broadcast-Chat-Lock-Unlock-
