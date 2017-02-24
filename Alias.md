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

Your aliases are also available inside the [Morpheus Shell](Shell)

```bash
morpheus shell
morpheus> my-instances
```

You can use ```alias list``` to see which aliases you have configured.
```bash
morpheus> alias list
Found 3 aliases
aliases='alias list'
c='clouds'
g='groups'
```

It is also possible for an alias to invoke another alias, like this:

```bash
morpheus> alias foo='instances list -s test -m 100'
registered alias 'foo'
morpheus> alias bar='foo --json'
registered alias 'bar'
morpheus> foo

Morpheus Instances - Search: test
==================


No instances found.


morpheus> bar
{
  "instances": [

  ],
  "stats": {
  },
  "loadBalancers": [

  ],
  "meta": {
    "offset": 0,
    "max": "100",
    "size": 0,
    "total": 0
  }
}
morpheus> 
```

This is a brief tour of aliases.  They may become even more powerful in the future.