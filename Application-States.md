## State Diagram
```mermaid
stateDiagram-v2
    [*] --> init
    init --> record: press once
    record --> playback: press once
    playback --> pause: press twice
    pause --> playback: press once
    playback --> record: press once
    pause --> init: hold
```

## State descriptions
**init**
- `memory = empty`
- `output = input`

**record**
- `output = input + memory`
- `memory = input + memory`
- is overdubbing

**playback**
- `output = input + memory`

**pause**
- `output = input`
