This is a list of changes in the most recent versions of the CLI.

All versions of the CLI are tested to be compatible with the matching version of the Morpheus Appliance.

Backwards compatability with older appliances should be preserved in most cases.

## 2.10.1

### Enhancements

* Renamed the subcommand `details` to `get` for all commands. Use `hosts get "myhost"` instead of `hosts details "myhost"`
* Prettier usage stats for `instances get`, `hosts get` and `apps get`
* Display more information about `groups` and `clouds`  ie. Clouds assigned to group
* Added `groups add-cloud` and `groups remove cloud` for managing which clouds are assigned to a group
* Added new `instances` commands `suspend`, `eject`, `console` and `status-check`
* Environment Variable configuration for `instances add`
* New options `--copies` and `--layout-size` for `instances add`
* Description, Environment, Tags options for `instances add`
* Added `remote setup` to [Setup New Appliance](Setup-New-Appliance)
* Support for the `-r` `--remote` option on just about every command
* Added `virtual-images` command for Virtual Image management
* Better [Morpheus Shell](Shell) performance and functionality
* Execute multiple commands at once in a shell ie. `morpheus> instances get 1; instances get 2`
* Added [Morpheus Alias](Alias)
* Improved option parsing for all commands.  e.g.  [name] argument may appear before or after option switches
* Improved help documentation for all commands
* Make `list` the default subcommand for many commands. Now `hosts` can be used in place of `hosts list`.  This is experimental, and may be removed in 2.10.2
