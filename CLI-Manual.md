## NAME

    morpheus - the command line interface for interacting with the Morpheus Data appliance

## SYNOPSIS

    morpheus <command> [<args>]

## DESCRIPTION

    Morpheus CLI

    This is a command line interface for managing a Morpheus Appliance.
    All communication with the remote appliance is done via the Morpheus API.

    To setup a new appliance, see the `remote add` and `remote setup` commands.

    To get started, visit https://github.com/gomorpheus/morpheus-cli/wiki/Getting-Started

    To learn more about the Morpheus Appliance, visit https://www.morpheusdata.com/features

    To learn more about the Morpheus API, visit http://bertramdev.github.io/morpheus-apidoc/ 

## GLOBAL OPTIONS

    Morpheus supports a few global options.

    -v, --version                    Print the version.
        --noprofile                  Do not read and execute the personal initialization script .morpheus_profile
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

## COMMON OPTIONS

    There are some common options that many commands support. They work the same way for each command.

    -O, --option OPTION              Option value in the format -O var="value" (deprecated soon in favor of first class options)
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate       
    -y, --yes                        Auto confirm, skip any 'Are you sure?' confirmations.
    -r, --quiet                      No Output, when successful.

## MORPHEUS COMMANDS

    We divide morpheus into commands.  
    Every morpheus <command> may have 0-N sub-<commands> that it supports. 
    Commands generally map to the functionality provided in the Morpheus UI.
       
    You can get help for any morpheus command by using the -h option.

    The available commands and their options are also documented below.

### accounts

Manage Accounts

#### accounts add

Create a new account.

```
Usage: morpheus accounts add [options]
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --role VALUE                 Base Role (optional)
        --currency VALUE             Currency (optional)
        --instanceLimits.maxStorage VALUE
                                     Max Storage (bytes) (optional)
        --instanceLimits.maxMemory VALUE
                                     Max Memory (bytes) (optional)
        --instanceLimits.maxCpu VALUE
                                     CPU Count (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### accounts get

Display information about an account

#### accounts list

Display a list of the accounts

#### accounts remove
       
Delete an account.

#### accounts update

    Update an account.

#### accounts list

### alias
### app-templates
### apps
### clouds
### deploy
### deployments
### groups
### hosts
### instance-types
### instances
### key-pairs
### library
### license
### load-balancers
### login
### logout
### remote
### roles
### security-group-rules
### security-groups
### shell
### tasks
### users
### version
### virtual-images
### whoami
### workflows



## ENVIRONMENT VARIABLES

Morpheus has only one environment variable that it uses.

### MORPHEUS_CLI_HOME

The **MORPHEUS_CLI_HOME** variable is where morpheus CLI stores its configuration files.
This can be set to allow a single system user to maintain many different configurations
Only the default value will be automatically created if the directory does not yet exist.
The default value is **$HOME/.morpheus**


## CONFIGURATION

Morpheus reads and writes several configuration files within the $MORPHEUS_CLI_HOME directory.

**Note:** These files are maintained by the program. It is not recommended for you to manipulate them.

### appliances file

The `appliances` YAML file contains a list of known appliances, keyed by name.

Example:
```yaml
:qa:
  :host: https://qa.mycoolsite.com
  :active: true
:production:
  :host: https://morpheus.mycoolsite.com
  :active: false
```

### credentials file

The `.morpheus/credentials` YAML file contains access tokens for each known appliance.

### groups file

The `.morpheus/groups` YAML file contains the active group information for each known appliance.

## Startup scripts

When Morpheus starts, it executes the commands in a couple of dot files.

It looks for `.morpheus/.morpheus_profile`, and reads and executes it (if it exists). This may be inhibited by using the `--noprofile` option.

When started as an interactive shell with the `morpheus shell` command,
Morpheus reads and executes `.morpheus/.morpheusrc` (if it exists). This may be inhibited by using the `--norc` option. 

These scripts are written in morpheus commands, not bash, so they can only execute morpheus commands and aliases. 

An example startup script might look like this:
```
# my .morpheusrc

# my aliases
alias my-instances='instances list -c "My Cloud"'

# greeting
echo "Welcome back human,  have fun!"
# switch to my appliance
remote use dev
# print current user information
whoami
# show my instances
my-instances

```
