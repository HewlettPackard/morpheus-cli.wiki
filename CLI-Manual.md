## NAME

    morpheus - the command line interface for interacting with the Morpheus Data appliance

## SYNOPSIS

    morpheus [command] [<args>]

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
    Every morpheus command may have 0-N sub-commands that it supports. 
    Commands generally map to the functionality provided in the Morpheus UI.
       
    You can get help for any morpheus command by using the -h option.

    The available commands and their options are also documented below.


### accounts
Manage Accounts

```
Usage: morpheus accounts [command] [options]
Commands:
    add
    get
    list
    remove
    update
```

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
        --json-raw                   JSON Output that is not so pretty.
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

```
Usage: morpheus accounts list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

#### accounts remove

Delete an account.

```
Usage: morpheus accounts remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### accounts update

Update an account.

```
Usage: morpheus accounts update [name] [options]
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
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### alias

For more information, see the [Alias](Alias) guide.

```
Usage: morpheus alias [name]='[command]'
    -e, --export                     Export this alias to your .morpheus_profile for future use
    -h, --help                       Prints this help
Commands:
    add
    export
    list
    remove
This defines an alias of a command.
The [name] should be a one word .
The [command] must be quoted if it is more than one word.
The [command] may include multiple commands, semicolon delimited.
Aliases can be exported for future use with the -e option.
You can use just `alias` instead of `alias add`.
For more information, see https://github.com/gomorpheus/morpheus-cli/wiki/Alias
```

#### alias add

use [alias](#alias) instead

#### alias export

```
Usage: morpheus alias export [alias] [alias2] [alias3]
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Export an alias, saving it to your .morpheus_profile for future use
```

#### alias list

```
Usage: morpheus alias list
    -f, --format FORMAT              The format for the output: export, json, friendly (default).
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a list of your defined aliases.
```

#### alias remove

```
Usage: morpheus alias remove [alias1] [alias2]
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This is how you remove alias definitions from your .morpheus_profile
```

### app-templates

Manage app templates.

```
Usage: morpheus app-templates [command] [options]
Commands:
    add
    add-instance
    available-tiers
    available-types
    connect-tiers
    get
    list
    remove
    remove-instance
    update
```

#### app-templates add

```
Usage: morpheus app-templates add
        --name VALUE                 Name
    -g, --group GROUP                Group Name or ID
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates add-instance

```
Usage: morpheus app-templates add-instance [name] [tier] [instance-type]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates available-tiers

```
Usage: morpheus app-templates available-tiers
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates available-types

```
Usage: morpheus app-templates available-types
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates connect-tiers

```
Usage: morpheus app-templates connect-tiers [name] [tier1] [tier2]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates get

```
Usage: morpheus app-templates get [name]
    -c, --config                     Display Config Data
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates list

```
Usage: morpheus app-templates list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates remove

```
Usage: morpheus app-templates remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates remove-instance

```
Usage: morpheus app-templates remove-instance [name] [instance-id]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### app-templates update

```
Usage: morpheus app-templates update [name] [options]
        --name VALUE                 Name (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### apps

Manage apps

```
Usage: morpheus apps [command] [options]
Commands:
    add
    add-instance
    apply-security-groups
    firewall-disable
    firewall-enable
    get
    list
    logs
    remove
    remove-instance
    security-groups
    update
```

#### apps add

```
Usage: morpheus apps add [name]
        --name VALUE                 Name
                                     Enter a name for this app
        --description VALUE          Description (optional)
    -g, --group GROUP                Group Name or ID
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps add-instance

```
Usage: morpheus apps add-instance [name] [instance] [tier]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

#### apps apply-security-groups

```
Usage: morpheus apps apply-security-groups [name] [--clear] [-s]
    -c, --clear                      Clear all security groups
    -s, --secgroups SECGROUPS        Apply the specified comma separated security group ids
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps firewall-disable

```
Usage: morpheus apps firewall-disable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps firewall-enable

```
Usage: morpheus apps firewall-enable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

#### apps get

```
Usage: morpheus apps get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps list

```
Usage: morpheus apps list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps logs

```
Usage: morpheus apps logs [name]
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps remove

```
Usage: morpheus apps remove [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -y, --yes                        Auto Confirm
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

#### apps remove-instance

```
Usage: morpheus apps remove-instance [name] [instance]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

#### apps security-groups

```
Usage: morpheus apps security-groups [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### apps update

```
Usage: morpheus apps update [name]
        --name VALUE                 Name (optional)
                                     Enter a name for this app
        --description VALUE          Description (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### clouds

Manage clouds

```
Usage: morpheus clouds [command] [options]
Commands:
    add
    apply-security-groups
    firewall-disable
    firewall-enable
    get
    list
    remove
    security-groups
    types
    update
```

#### clouds add

```
Usage: morpheus clouds add [name] --group GROUP --type TYPE
    -g, --group GROUP                Group Name
    -t, --type TYPE                  Cloud Type
        --description DESCRIPTION    Description (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds apply-security-groups

```
Usage: morpheus clouds apply-security-groups [name] [-s] [--clear]
    -c, --clear                      Clear all security groups
    -s, --secgroups SECGROUPS        Apply the specified comma separated security group ids
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds firewall-disable

```
Usage: morpheus clouds firewall-disable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds firewall-enable

```
Usage: morpheus clouds firewall-enable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds get

```
Usage: morpheus clouds get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds list

```
Usage: morpheus clouds list
    -g, --group GROUP                Group Name
    -t, --type TYPE                  Cloud Type
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds remove

```
Usage: morpheus clouds remove [name]
    -f, --force                      Force Remove
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds security-groups

```
Usage: morpheus clouds security-groups [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds types

```
Usage: morpheus clouds types
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### clouds update

```
Usage: morpheus clouds update [name] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```
### deploy

Deploy needs further documentation.

```
Usage: morpheus deploy [environment]
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Deploy to an environment using the morpheus.yml file, located in the working directory.
```

### deployments

```
Usage: morpheus deployments [command] [options]
Commands:
    add
    list
    remove
    update
    versions
```

#### deployments add

```
Usage: morpheus deployments add [name]
        --description DESCRIPTION    Description
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### deployments list

```
Usage: morpheus deployments list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### deployments remove

```
Usage: morpheus deployments remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### deployments update

```
Usage: morpheus deployments update [name] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### deployments versions

```
Usage: morpheus deployments versions [name] versions
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### groups

Manage groups

```
Usage: morpheus groups [command] [options]
Commands:
    add
    add-cloud
    current
    get
    list
    remove
    remove-cloud
    unuse
    update
    use
```

#### groups add

```
Usage: morpheus groups add [name]
        --name VALUE                 Name
        --code VALUE                 Code (optional)
        --location VALUE             Location (optional)
        --use                        Make this the current active group
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Create a new group.
```

#### groups add-cloud

```
Usage: morpheus groups add-cloud [name] CLOUD
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Add a cloud to a group.
```

#### groups current

```
Usage: morpheus groups current
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Prints the name of the current active group
```

#### groups get

```
Usage: morpheus groups get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs details about a specific group.
```

#### groups list

```
Usage: morpheus groups list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a paginated list of groups.
```

#### groups remove

```
Usage: morpheus groups remove [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -y, --yes                        Auto Confirm
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Delete a group.
```

#### groups remove-cloud

```
Usage: morpheus groups remove-cloud [name] CLOUD
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Remove a cloud from a group.
```

#### groups unuse

```
Usage: morpheus groups unuse
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will clear the current active group.
You will be prompted for a Group during provisioning.
```

#### groups update

```
Usage: morpheus groups update [name] [options]
        --name VALUE                 Name (optional)
        --code VALUE                 Code (optional)
        --location VALUE             Location (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Update an existing group.
```

#### groups use

```
Usage: morpheus groups use [name]
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This sets the active group.
The active group will be auto-selected for use during provisioning.
You can still use the --group option to override this.
```

#### hosts add

```
Usage: morpheus hosts add [cloud] [name]
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -t, --type TYPE                  Server Type Code
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts get

```
Usage: morpheus hosts get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output values. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts list

```
Usage: morpheus hosts list
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output values. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts logs

```
Usage: morpheus hosts logs [name]
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts make-managed

```
Usage: morpheus hosts make-managed [name]
        --sshUsername VALUE          SSH Username
        --sshPassword VALUE          SSH Password (optional)
        --serverOs VALUE             OS Type (optional)
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts remove

```
Usage: morpheus hosts remove [name] [-f] [-S]
    -f, --force                      Force Remove
    -S, --skip-remove-infrastructure Skip removal of underlying cloud infrastructure
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts resize

```
Usage: morpheus hosts resize [name]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts run-workflow

```
Usage: morpheus hosts run-workflow [name] [workflow]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts server-types

```
Usage: morpheus hosts server-types [cloud]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts start

```
Usage: morpheus hosts start [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts stats

```
Usage: morpheus hosts stats [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts stop

```
Usage: morpheus hosts stop [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### hosts upgrade-agent

```
Usage: morpheus hosts upgrade-agent [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### instance-types

```
Usage: morpheus echo [<message>]
    -n, --nonewline                  do not append a newline to your words
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instance-types list

```
Usage: morpheus instance-types list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instance-types get

```
Usage: morpheus instance-types get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### instances

Manage instances
For more information, see [Managing Instances](Managing Instances)

```
Usage: morpheus instances [command] [options]
Commands:
    add
    apply-security-groups
    backup
    backups
    clone
    console
    delenv
    eject
    envs
    firewall-disable
    firewall-enable
    get
    import-snapshot
    list
    logs
    remove
    resize
    restart
    restart-service
    run-workflow
    security-groups
    setenv
    start
    start-service
    stats
    status-check
    stop
    stop-service
    suspend
    update
```

#### instances add

```
Usage: morpheus instances add [type] [name]
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -t, --type CODE                  Instance Type
        --copies NUMBER              Number of copies to provision
        --layout-size NUMBER         Apply a multiply factor of containers/vms within the instance
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances apply-security-groups

```
Usage: morpheus instances apply-security-groups [name] [-S] [-c]
    -S, --secgroups SECGROUPS        Apply the specified comma separated security group ids
    -c, --clear                      Clear all security groups
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances backup

```
Usage: morpheus instances backup [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances backups

```
Usage: morpheus instances backups [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances clone

```
Usage: morpheus instances clone [name] -g GROUP
        --name VALUE                 Name
                                     Enter a name for the new instance
    -g, --group GROUP                Group Name or ID for the new instance
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances delenv

```
Usage: morpheus instances delenv [name] VAR
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances eject

```
Usage: morpheus instances eject restart [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances envs

```
Usage: morpheus instances envs [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances firewall-disable

```
Usage: morpheus instances firewall-disable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances firewall-enable

```
Usage: morpheus instances firewall-enable [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances get

```
Usage: morpheus instances get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output values. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances import-snapshot

```
Usage: morpheus instances import-snapshot [name]
        --storage-provider ID        Optional storage provider
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances list

```
Usage: morpheus instances list
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output values. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances remove

```
Usage: morpheus instances remove [name] [-fB]
    -f, --force                      Force Remove
    -B, --keep-backups               Preserve copy of backups
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances resize

```
Usage: morpheus instances resize [name]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances restart

```
Usage: morpheus instances restart [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances restart-service

```
Usage: morpheus instances restart-service [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances run-workflow

```
Usage: morpheus instances run-workflow [name] [workflow] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances security-groups

```
Usage: morpheus instances security-groups [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances setenv

```
Usage: morpheus instances setenv [name] VAR VALUE [-e]
    -e                               Exportable
    -M                               Masked
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -q, --quiet                      No Output, when successful
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances start

```
Usage: morpheus instances start [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances start-service

```
Usage: morpheus instances start-service [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances stats

```
Usage: morpheus instances stats [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances stop

```
Usage: morpheus instances stop [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances stop-service

```
Usage: morpheus instances stop-service [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances suspend

```
Usage: morpheus instances suspend [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### instances update

```
Usage: morpheus instances update [name]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### key-pairs

```
Usage: morpheus key-pairs [command] [options]
Commands:
    add
    get
    list
    remove
    update
```

#### key-pairs add

```
Usage: morpheus key-pairs add [name] [options]
        --public-key-file FILENAME
                                     Public Key File
        --public-key TEXT
                                     Public Key Text
        --private-key-file FILENAME
                                     Private Key File
        --private-key TEXT
                                     Private Key Text
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### key-pairs get

```
Usage: morpheus key-pairs get [name]
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### key-pairs list

```
Usage: morpheus key-pairs list
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### key-pairs remove

```
Usage: morpheus key-pairs remove [name]
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### key-pairs update

```
Usage: morpheus key-pairs update [name] [options]
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### library

```
Usage: morpheus library [command] [options]
Commands:
    add
    add-version
    get
    list
    option-lists
    option-lists-add
    option-lists-get
    option-lists-remove
    option-lists-update
    option-types
    option-types-add
    option-types-get
    option-types-remove
    option-types-update
    remove
    update
```

#### library add

```
Usage: morpheus library add
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library add-version

```
Usage: morpheus library add-version [name]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library get

```
Usage: morpheus library get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library list

```
Usage: morpheus library list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-lists

```
Usage: morpheus library option-lists
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a list of custom Option List records.
```

#### library option-lists-add

```
Usage: morpheus library option-lists-add [type] [options]
    -t, --type TYPE                  Option List Type. (rest, manual)
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --sourceUrl VALUE            Source Url
                                     A REST URL can be used to fetch list data and is cached in the appliance database.
        --ignoreSSLErrors VALUE      Ignore SSL Errors (optional) Default: off
        --sourceMethod VALUE         Source Method Default: GET
        --initialDataset VALUE       Initial Dataset (optional)
                                     Create an initial json dataset to be used as the collection for this option list. It should be a list containing objects with properties 'name', and 'value'. However, if there is a translation script, that will also be passed through.
        --translationScript VALUE    Translation Script (optional)
                                     Create a js script to translate the result data object into an Array containing objects with properties name, and value. The input data is provided as data and the result should be put on the global variable results.
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-lists-get

```
Usage: morpheus library option-lists-get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs details about a particular Option List.
```

#### library option-lists-remove

```
Usage: morpheus library option-lists-remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-lists-update

```
Usage: morpheus library option-lists-update [name] [options]
        --name VALUE                 Name (optional)
        --description VALUE          Description (optional)
        --sourceUrl VALUE            Source Url (optional)
                                     A REST URL can be used to fetch list data and is cached in the appliance database.
        --ignoreSSLErrors VALUE      Ignore SSL Errors (optional)
        --sourceMethod VALUE         Source Method (optional)
        --initialDataset VALUE       Initial Dataset (optional)
                                     Create an initial json dataset to be used as the collection for this option list. It should be a list containing objects with properties 'name', and 'value'. However, if there is a translation script, that will also be passed through.
        --translationScript VALUE    Translation Script (optional)
                                     Create a js script to translate the result data object into an Array containing objects with properties name, and value. The input data is provided as data and the result should be put on the global variable results.
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-types

```
Usage: morpheus library option-types
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-types-add

```
Usage: morpheus library option-types-add [options]
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --fieldName VALUE            Field Name
                                     This is the input fieldName property that the value gets assigned to.
        --type VALUE                 Type Default: text
        --fieldLabel VALUE           Field Label
                                     This is the input label that shows typically to the left of a custom option.
        --placeHolder VALUE          Placeholder (optional)
        --defaultValue VALUE         Default Value (optional)
        --required VALUE             Required (optional) Default: off
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-types-get

```
Usage: morpheus library option-types-get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-types-remove

```
Usage: morpheus library option-types-remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library option-types-update

```
Usage: morpheus library option-types-update [name] [options]
        --name VALUE                 Name (optional)
        --description VALUE          Description (optional)
        --fieldName VALUE            Field Name (optional)
                                     This is the input fieldName property that the value gets assigned to.
        --type VALUE                 Type (optional)
        --fieldLabel VALUE           Field Label (optional)
                                     This is the input label that shows typically to the left of a custom option.
        --placeHolder VALUE          Placeholder (optional)
        --defaultValue VALUE         Default Value (optional)
        --required VALUE             Required (optional)
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library remove

```
Usage: morpheus library remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### library update

```
Usage: morpheus library update [name] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### license

```
Usage: morpheus license [command] [options]
Commands:
    apply
    get
```

#### license apply

```
Usage: morpheus license apply [key]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### license get

```
Usage: morpheus license get
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### load-balancers

```
Usage: morpheus load-balancers [command] [options]
Commands:
    add
    get
    list
    remove
    types
    update
```

#### load-balancers add

```
Usage: morpheus load-balancers add [name] -t LB_TYPE
    -t, --type LB_TYPE               Load Balancer Type
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### load-balancers get

```
Usage: morpheus load-balancers get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### load-balancers list

```
Usage: morpheus load-balancers list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### load-balancers remove

```
Usage: morpheus load-balancers remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### load-balancers types

```
Usage: morpheus load-balancers types
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### load-balancers update

```
Usage: morpheus load-balancers update [name] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### login

```
Usage: morpheus login
    -u, --username USERNAME          Username
    -p, --password PASSWORD          Password
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -q, --quiet                      No Output, when successful
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### logout

```
Usage: morpheus logout
Common options:
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### remote

```
Usage: morpheus remote [command] [options]
Commands:
    add
    current
    list
    remove
    setup
    unuse
    use
```

#### remote add

```
Usage: morpheus remote add [name] [url]
        --use                        Make this the current remote appliance
    -d, --default                    Does the same thing as --use
Common options:
    -q, --quiet                      No Output, when successful
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will add a new appliance to your list.
If it's first one, it will be made the current active appliance.
```

#### remote current

```
Usage: morpheus remote current
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Prints the name of the current remote appliance
```

#### remote list

```
Usage: morpheus remote list
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a list of the remote appliances.
It also displays the current active appliance.
The shortcut `remote` can be used instead of `remote list`.
```

#### remote remove

```
Usage: morpheus remote remove [name]
    -d, --default                    Make this the default remote appliance
Common options:
    -y, --yes                        Auto Confirm
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will delete an appliance from your list.
```

#### remote setup

```
Usage: morpheus remote setup
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This can be used to initialize a new appliance.
You will be prompted to create the master account.
This is only available on a new, freshly installed, remote appliance.
```

#### remote unuse

```
Usage: morpheus remote unuse
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This clears the current active appliance.
You will need to use an appliance, or pass the --remote option to your commands.
```

#### remote use

```
Usage: morpheus remote use [name]
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This sets the current active appliance.
This allows you to switch between your different appliances.
You may override this with the --remote option in your commands.
```

### roles

```
Usage: morpheus roles [command] [options]
Commands:
    add
    get
    list
    remove
    update
    update-cloud-access
    update-feature-access
    update-global-cloud-access
    update-global-group-access
    update-global-instance-type-access
    update-group-access
    update-instance-type-access
```

#### roles add

```
Usage: morpheus roles add [options]
        --authority VALUE            Name
        --description VALUE          Description (optional)
        --roleType VALUE             Role Type (optional) Default: user
        --baseRole VALUE             Copy From Role (optional)
        --multitenant VALUE          Multitenant (optional) Default: off
                                     A Multitenant role is automatically copied into all existing subaccounts as well as placed into a subaccount when created. Useful for providing a set of predefined roles a Customer can use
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
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles get

```
Usage: morpheus roles get [name]
        --feature-access             Display Feature Access
        --group-access               Display Group Access
        --cloud-access               Display Cloud Access
        --instance-type-access       Display Instance Type Access
        --all-access                 Display All Access Lists
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles list

```
Usage: morpheus roles list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles remove

```
Usage: morpheus roles remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update

```
Usage: morpheus roles update [name] [options]
        --authority VALUE            Name
        --description VALUE          Description (optional)
        --multitenant VALUE          Multitenant (optional) Default: off
                                     A Multitenant role is automatically copied into all existing subaccounts as well as placed into a subaccount when created. Useful for providing a set of predefined roles a Customer can use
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
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-cloud-access

```
Usage: morpheus roles update-cloud-access [name] [cloud] [full|none]
    -g, --group GROUP                Group to find cloud in
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-feature-access

```
Usage: morpheus roles update-feature-access [name] [code] [full|read|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-global-cloud-access

```
Usage: morpheus roles update-global-cloud-access [name] [full|custom|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-global-group-access

```
Usage: morpheus roles update-global-group-access [name] [code] [full|read|custom|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-global-instance-type-access

```
Usage: morpheus roles update-global-instance-type-access [name] [full|custom|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-group-access

```
Usage: morpheus roles update-group-access [name] [group] [full|read|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### roles update-instance-type-access

```
Usage: morpheus roles update-instance-type-access [name] [instance-type] [full|none]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### security-group-rules

```
Usage: morpheus security-group-rules [command] [options]
Commands:
    add-custom-rule
    add-instance-rule
    list
    remove
```

#### security-group-rules add-custom-rule

```
Usage: morpheus security-group-rules add-custom-rule SOURCE_CIDR PORT_RANGE PROTOCOL [options]
    SOURCE_CIDR: CIDR to white-list
    PORT_RANGE: Port value (i.e. 123) or port range (i.e. 1-65535)
    PROTOCOL: tcp, udp, icmp
    -s, --secgroup SECGROUP          Security Group ID (Use will use security as set with 'security-groups use id'
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-group-rules add-instance-rule

```
Usage: morpheus security-group-rules add_instance_rule SOURCE_CIDR INSTANCE_TYPE_ID [options]
    SOURCE_CIDR: CIDR to white-list
    INSTANCE_TYPE_ID: ID of the Instance Type to access
    -s, --secgroup secgroup          Security Group ID (Use will use security as set with 'security-groups use id'
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-group-rules list

```
Usage: morpheus security-group-rules list [id]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-group-rules remove

```
Usage: morpheus security-group-rules remove [id] [options]
    -s, --secgroup secgroup          Security Group ID (Use will use security as set with 'security-groups use id'
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### security-groups

Manage security groups

```
Usage: morpheus security-groups [command] [options]
Commands:
    add
    get
    list
    remove
    unuse
    use
```

#### security-groups add

```
Usage: morpheus security-groups add [name] [options]
        --description Description    Description of the security group
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-groups get

```
Usage: morpheus security-groups get [id]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-groups list

```
Usage: morpheus security-groups list
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-groups remove

```
Usage: morpheus security-groups remove [id]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-groups unuse

```
Usage: morpheus security-groups use [id] [--none]
        --none                       Do not use an active group.
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### security-groups use

```
Usage: morpheus security-groups use [id] [--none]
        --none                       Do not use an active group.
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### shell

The interactive morpheus shell.

For more information, see the [Shell](Shell) guide.

```
Usage: morpheus shell
        --norc                       Do not read and execute the personal initialization script .morpheusrc
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### tasks

Manage tasks

```
Usage: morpheus tasks [command] [options]
Commands:
    add
    get
    list
    remove
    types
    update
```

#### tasks add

```
Usage: morpheus tasks add [name] -t TASK_TYPE
    -t, --type TASK_TYPE             Task Type
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### tasks get

```
Usage: morpheus tasks get [task]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### tasks list

```
Usage: morpheus tasks list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### tasks remove

```
Usage: morpheus tasks remove [task]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### tasks types

```
Usage: morpheus tasks types
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### tasks update


```
Usage: morpheus tasks update [task] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### users

Manage users

```
Usage: morpheus users [command] [options]
Commands:
    add
    get
    list
    remove
    update
```

#### users add

```
Usage: morpheus users add [options]
        --firstName VALUE            First Name (optional)
        --lastName VALUE             Last Name (optional)
        --username VALUE             Username
        --email VALUE                Email
        --password VALUE             Password
        --passwordConfirmation VALUE Confirm Password
        --instanceLimits.maxStorage VALUE
                                     Max Storage (bytes) (optional)
        --instanceLimits.maxMemory VALUE
                                     Max Memory (bytes) (optional)
        --instanceLimits.maxCpu VALUE
                                     CPU Count (optional)
        --role VALUE                 Role (optional)
                                     Role names (comma separated)
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### users get

```
Usage: morpheus users get [username]
        --feature-access             Display Feature Access
        --all-access                 Display All Access Lists
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### users list

```
Usage: morpheus users list
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### users remove

```
Usage: morpheus users remove [username]
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### users update

```
Usage: morpheus users update [username] [options]
        --firstName VALUE            First Name (optional)
        --lastName VALUE             Last Name (optional)
        --username VALUE             Username (optional)
        --email VALUE                Email (optional)
        --password VALUE             Password (optional)
        --passwordConfirmation VALUE Confirm Password (optional)
        --instanceLimits.maxStorage VALUE
                                     Max Storage (bytes) (optional)
        --instanceLimits.maxMemory VALUE
                                     Max Memory (bytes) (optional)
        --instanceLimits.maxCpu VALUE
                                     CPU Count (optional)
        --role VALUE                 Role (optional)
                                     Role names (comma separated)
Common options:
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### version

Print the morpheus CLI version that you are using. `morpheus version --short` is the same as `morpheus -v`

```
morpheus version
    -v, --short                      Print only the client version number
Common options:
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### virtual-images

Manage virtual images

```
Usage: morpheus virtual-images [command] [options]
Commands:
    add
    add-file
    get
    list
    remove
    remove-file
    types
    update
```

#### virtual-images add

```
Usage: morpheus virtual-images add [name] -t TYPE
    -t, --type TYPE                  Virtual Image Type
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images add-file

```
Usage: morpheus virtual-images add-file [name] [filepath]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images get

```
Usage: morpheus virtual-images get [name]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images list

```
Usage: morpheus virtual-images list
    -t, --type IMAGE_TYPE            Image Type
        --all                        All Images
        --user                       User Images
        --system                     System Images
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images remove

```
Usage: morpheus virtual-images remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images remove-file

```
Usage: morpheus virtual-images remove-file [name] [filename]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images types

```
Usage: morpheus virtual-images types
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### virtual-images update

```
Usage: morpheus virtual-images update [name] [options]
Common options:
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### whoami

Get information about your current session

```
Usage: morpheus whoami [options]
        --feature-access             Display Feature Access
        --all-access                 Display All Access Lists
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

### workflows

Manage workflows

```
Usage: morpheus workflows [command] [options]
Commands:
    add
    get
    list
    remove
    update
```

#### workflows add

```
Usage: morpheus workflows add [name] --tasks x,y,z
        --tasks x,y,z                List of tasks to run in order
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### workflows get

```
Usage: morpheus workflows get [task]
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### workflows list

```
Usage: morpheus workflows list
Common options:
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### workflows remove

```
Usage: morpheus workflows remove [name]
Common options:
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### workflows update

```
Usage: morpheus workflows update [name] --tasks x,y,z
        --tasks x,y,z                New list of tasks to run in order
        --name NAME                  New name for workflow
Common options:
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, when successful
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```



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

These scripts are written in morpheus commands, not bash, so they can only execute morpheus commands and aliases. 

### .morpheus_profile file

It looks for `$MORPHEUS_CLI_HOME/.morpheus_profile`, and reads and executes it (if it exists). 

This may be inhibited by using the `--noprofile` option.

### .morpheusrc file

When started as an interactive shell with the `morpheus shell` command,
Morpheus reads and executes `$MORPHEUS_CLI_HOME/.morpheusrc` (if it exists). This may be inhibited by using the `--norc` option. 

An example startup script might look like this:

```
# .morpheusrc

# aliases
alias our-instances='instances list -c "Our Cloud"'

# switch to our appliance that we created with `remote add morphapp1`
remote use morphapp1

# greeting
echo "Welcome back human,  have fun!"

# print current user information
whoami

# print the list of instances in our cloud
our-instances

```
