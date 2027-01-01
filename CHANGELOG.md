# Changelog

## 0.3.4

- Dependencies updated.

## 0.3.3

- On Windows the plugin needs no Visual C++ Redistributable any more: the C runtime is built into it.
- Dependencies updated.

## 0.3.2

- Everything a room or a stranger writes is shown exactly as written, never read as markup, and a sent message keeps its own bytes.
- Needs sicompass 0.2.4.
- Intel macs are not built any more.

## 0.3.1

- Maintenance release. Nothing changes in the plugin itself.

## 0.3.0

Chat is a program of its own now, instead of a sandboxed WebAssembly component.
Sicompass starts it and talks to it, one per tab, and it runs with your rights, so
its entry in the Store says what it does before you install it, and installing it is
your approval.

- It connects to the Matrix server you name. Requests time out after 30 seconds.
- One build for each of Linux (x86_64 and arm64, static), macOS (Apple Silicon and
  Intel) and Windows.
- Needs a Sicompass that runs plugin programs. An older Sicompass keeps the 0.2
  version it has.
