# Device emulation

Calculators modeled on well-known devices are requirements R11 and R12; see
Requirements.

## Fidelity

**Decision** (#6): every device-modeled calculator starts at **inspired by**:
similar layout and functions, with behavior that can differ. Each device may
later move up to **behavioral**: the same keystrokes give the same results and
display, except where a multiCalc decision overrides the device (for example,
IEEE 754 binary64 arithmetic). Each behavioral device lists its overrides.
**Faithful** emulation, matching a device's precision, rounding, error
messages, edge cases, and timing, is not a target.

## Reference release

**Decision:** where a device's releases conflict, the most current release is
the reference. Which variants are in scope at all is still open (#10).

## Open questions

- Emulation approach: original firmware or clean-room reimplementation? (#7)
- Keyboard and display: faithful layout or adaptive layout? (#9)
- Which model variants are in scope for each device family? (#10)
- Program and data compatibility with real devices (#11)
- Naming and visual likeness of emulated devices (#12)

## Research

- Survey existing emulators and simulators per target device (#13)
- Reference documentation: HP Prime G2 (#14), TI-Nspire CX II CAS (#15),
  HP 42 series (#16), HP 12 series (#17)

Product names are trademarks of their respective owners.

[Home](Home.md)
