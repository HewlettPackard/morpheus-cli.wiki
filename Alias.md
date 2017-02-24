The CLI provides a command called **alias** that allows you to save morpheus commands and re-run them later by a familiar, easy to remember, name.


## Creating an alias

```bash
morpheus alias my-instances='instances list -c "My Cloud"'
```

Then you can run the following

```bash
morpheus my-instances
```

You may also append arguments to your alias.

```bash
morpheus my-instances --json
```

When you are done using an alias, you may remove it with the **alias remove** command.

```bash
morpheus alias remove my-instances
```

Your aliases are also available inside the [Morpheus Shell](#Shell)

```bash
morpheus shell
morpheus> my-instances
```

This is a brief tour of aliases.  They may become even more powerful in the future.