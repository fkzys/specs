## 14. ASYNC HOOKS WITH DAEMON IPC

### Problem

Interactive tools with hooks such as `on-load`, `on-cd`, `on-init`, `on-select` that call a long-running daemon over IPC have a race between client registration and the first hook call. The first IPC call silently fails because the daemon does not know the client yet. Symptoms: works after navigation or restart, fails on initial load, no error output.

### Anti-pattern: sleep and retries

Hook scripts must not use `sleep`, polling loops, or busy waits to wait for daemon readiness. Timing waits are nondeterministic and forbidden for pipes, Unix sockets, D-Bus, and remote commands.

### Pattern

Use two phases:

1. Synchronous initialization hook, `on-init` or equivalent, runs after client registration and triggers a reload
2. Asynchronous work hook, `on-load` or equivalent, runs after the reload and performs IPC work

```
tool starts → daemon registers client → on-init fires
    → on-init triggers reload → on-load fires
    → IPC calls succeed
```

### Barrier synchronization

When the tool exposes I/O completion synchronization, use it to flush output before the next render:

```bash
cmd previewer &{{
    send_image "$1" >&3
    perl -MPOSIX -e 'POSIX::tcdrain(3)'
}}
```

Choose a descriptor that does not collide with other hooks. The descriptor must match the one used by the sender.

### Applicability

This applies to file managers with remote commands, terminal multiplexers with status updates, editors with server-mode IPC, and any hook system with async subprocesses and daemon client IDs.

### Debugging

1. Run the tool with logging
2. Compare hook invocation entries against daemon receive/dispatch entries
3. Missing dispatch after a hook entry means the client was not registered at the time of the IPC call
4. Check the daemon client registry for empty connection lists

### Example: lf

lf registers clients in `gConnList[id]`; `on-load` for the initial directory can fire before registration and `lf -remote "send $id ..."` is dropped.

```bash
cmd on-init &{{
    lf -remote "send $id reload"
}}

cmd on-load &{{
    lf -remote "send $id :$cmds"
}}
```
