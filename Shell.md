The CLI provides a command called **shell** that allows you enter an interactive shell.

This is a convenient way to test things out quickly, and to avoid prefixing your commands with `morpheus `

## Open a shell

```bash
morpheus shell
```

Now you may run all the available commands like so:

```bash
morpheus> clouds list
```

You may define an [Alias](Alias) within a shell, which will persist through subsequent shells.

```bash
morpheus shell
morpheus> alias restart-711='instances restart "My Test Instance"'
morpheus> restart-711
morpheus> exit
morpheus shell
morpheus> restart-711
```

That's all there is to it!