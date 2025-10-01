### 1. USB IN (Device → App) - Buttons

```
Packet format (1024 bytes):
7c 7c | 01 | 01 | f6 03 | 00 00 | 01 | [KEY] | [STATE] | 01 | ...
 │ │    │    │     │ │     │  │    │     │       │        │
 │ │    │    │     │ │     │  │    │     │       │        └─ Always 01
 │ │    │    │     │ │     │  │    │     │       └─ 01=pressed, 00=released
 │ │    │    │     │ │     │  │    │     └─ Key number (00-0b, 0d=энкодер?)
 │ │    │    │     │ │     │  │    └─ Type: 01=Button
 │ │    │    │     │ │     └──┴─ Unknown
 │ │    │    │     └─┴─ Protocol ID (константа)
 │ │    │    └─ Subcommand: 01=event, 03=other
 │ │    └─ Command: 01=input
 └─┴─ Header || (ASCII 0x7c7c)
```

**Buttons:**
- `0x00 - 0x0b` (0-11) = 12 main buttons
- `0x0d` (13) = extra button/encoder?

**Состояния:**
- `0x01` = pressed
- `0x00` = released

**CRC:** Bytes 1022-1023 = checksum
