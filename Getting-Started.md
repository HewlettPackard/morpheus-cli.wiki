After you have successfully installed the `morpheus-cli` the first thing we must do is configure it to point to your Morpheus controller. To do this we can use all commands within `morpheus remote`

## Managing Remotes

To add a remote appliance simply use the following command:

```bash
morpheus remote add my-appliance https://applianceUrl --default
```

The `--default` argument will automatically switch this to your active remote appliance.

One can list the available remote appliances that have been configured on your machine via the `morpheus remote list` command. It is also very easy to switch between active appliances using `morpheus remote use`. Simply call:

```bash
morpheus remote use my-appliance
```

Now that we have setup our appliance configuration we need to login to acquire the necessary tokens to authenticate with the public developer API. To do this simply call `morpheus login` If a command is executed before this call is made, the CLI will automatically detect you have not yet logged in and attempt a login.

Now our CLI is configured to execute commands with our appliance. There are several different command sets including `instances`, `servers`, `groups`, `zones` (soon to rename to clouds), and even `deploy`. Check out the relevant sections to find out more.