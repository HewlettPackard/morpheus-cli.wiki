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

## morpheus

```
Usage: morpheus [command] [options]
Commands:
	accounts
	alias
	app-templates
	apps
	checks
	clouds
	containers
	deploy
	deployments
	groups
	hosts
	incidents
	instance-types
	instances
	key-pairs
	library
	license
	load-balancers
	login
	logout
	monitoring-contacts
	remote
	roles
	security-group-rules
	security-groups
	shell
	tasks
	users
	version
	virtual-images
	whoami
	workflows
Options:
    -v, --version                    Print the version.
        --noprofile                  Do not read and execute the personal initialization script .morpheus_profile
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

For more information, see https://github.com/gomorpheus/morpheus-cli/wiki
```


### morpheus accounts

```
Usage: morpheus accounts [command] [options]
Commands:
	add
	get
	list
	remove
	update
```

#### morpheus accounts add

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
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus accounts get

```
Usage: morpheus accounts get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus accounts list

```
Usage: morpheus accounts list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus accounts remove

```
Usage: morpheus accounts remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus accounts update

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
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus alias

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

#### morpheus alias add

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

#### morpheus alias export

```
Usage: morpheus alias export [alias] [alias2] [alias3]
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Export an alias, saving it to your .morpheus_profile for future use
```

#### morpheus alias list

```
Usage: morpheus alias list
    -f, --format FORMAT              The format for the output: export, json, friendly (default).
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

#### morpheus alias remove

```
Usage: morpheus alias remove [alias1] [alias2]
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This is how you remove alias definitions from your .morpheus_profile
```


### morpheus app-templates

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

#### morpheus app-templates add

```
Usage: morpheus app-templates add
        --name VALUE                 Name
    -g, --group GROUP                Group Name or ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates add-instance

```
Usage: morpheus app-templates add-instance [name] [tier] [instance-type]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates available-tiers

```
Usage: morpheus app-templates available-tiers
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates available-types

```
Usage: morpheus app-templates available-types
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates connect-tiers

```
Usage: morpheus app-templates connect-tiers [name] [tier1] [tier2]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates get

```
Usage: morpheus app-templates get [name]
    -c, --config                     Display Config Data
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates list

```
Usage: morpheus app-templates list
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

#### morpheus app-templates remove

```
Usage: morpheus app-templates remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates remove-instance

```
Usage: morpheus app-templates remove-instance [name] [instance-id]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates update

```
Usage: morpheus app-templates update [name] [options]
        --name VALUE                 Name (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus apps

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

#### morpheus apps add

```
Usage: morpheus apps add [name]
        --name VALUE                 Name - Enter a name for this app
        --description VALUE          Description (optional)
    -g, --group GROUP                Group Name or ID
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps add-instance

```
Usage: morpheus apps add-instance [name] [instance] [tier]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps apply-security-groups

```
Usage: morpheus apps apply-security-groups [name] [--clear] [-s]
    -c, --clear                      Clear all security groups
    -s, --secgroups SECGROUPS        Apply the specified comma separated security group ids
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps firewall-disable

```
Usage: morpheus apps firewall-disable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps firewall-enable

```
Usage: morpheus apps firewall-enable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps get

```
Usage: morpheus apps get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps list

```
Usage: morpheus apps list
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

#### morpheus apps logs

```
Usage: morpheus apps logs [name]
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

#### morpheus apps remove

```
Usage: morpheus apps remove [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -y, --yes                        Auto Confirm
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps remove-instance

```
Usage: morpheus apps remove-instance [name] [instance]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps security-groups

```
Usage: morpheus apps security-groups [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus apps update

```
Usage: morpheus apps update [name]
        --name VALUE                 Name (optional) - Enter a name for this app
        --description VALUE          Description (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus checks

```
Usage: morpheus checks [command] [options]
Commands:
	get
	history
	list
	quarantine
	remove
	update
```

#### morpheus checks get

```
Usage: morpheus checks get [id list]
        --history                    Display Check History
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus checks history

```
Usage: morpheus checks history [id] [options]
        --severity LIST              Filter by severity. critical, warning, info
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --last-updated TIME          Filter by Last Updated (gte)
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus checks list

```
Usage: morpheus checks list
        --status LIST                Filter by status. open, closed
        --severity LIST              Filter by severity. critical, warning, info
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --last-updated TIME          Filter by Last Updated (gte)
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus checks quarantine

```
Usage: morpheus checks quarantine [id list]
        --disabled                   Disable Quarantine instead
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus checks remove

```
Usage: morpheus checks remove [id]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus checks update

```
Usage: morpheus checks update [id]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus clouds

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

#### morpheus clouds add

```
Usage: morpheus clouds add [name] --group GROUP --type TYPE
    -g, --group GROUP                Group Name
    -t, --type TYPE                  Cloud Type
        --description DESCRIPTION    Description (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds apply-security-groups

```
Usage: morpheus clouds apply-security-groups [name] [-s] [--clear]
    -c, --clear                      Clear all security groups
    -s, --secgroups SECGROUPS        Apply the specified comma separated security group ids
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds firewall-disable

```
Usage: morpheus clouds firewall-disable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds firewall-enable

```
Usage: morpheus clouds firewall-enable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds get

```
Usage: morpheus clouds get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds list

```
Usage: morpheus clouds list
    -g, --group GROUP                Group Name
    -t, --type TYPE                  Cloud Type
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds remove

```
Usage: morpheus clouds remove [name]
    -f, --force                      Force Remove
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds security-groups

```
Usage: morpheus clouds security-groups [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds types

```
Usage: morpheus clouds types
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus clouds update

```
Usage: morpheus clouds update [name] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus containers

```
Usage: morpheus containers [command] [options]
Commands:
	action
	actions
	eject
	get
	restart
	start
	stop
	suspend
```

#### morpheus containers action

```
Usage: morpheus containers action [id list] -a CODE
    -a, --action CODE                Container Action CODE to execute
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Execute an action for a container or containers
```

#### morpheus containers actions

```
Usage: morpheus containers actions [id list]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs the list of the actions available to specified container(s).
```

#### morpheus containers eject

```
Usage: morpheus containers eject [id list]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus containers get

```
Usage: morpheus containers get [name]
        --actions                    Display Available Actions
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus containers restart

```
Usage: morpheus containers restart [id list]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus containers start

```
Usage: morpheus containers start [id list]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus containers stop

```
Usage: morpheus containers stop [id list]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus containers suspend

```
Usage: morpheus containers suspend [id list]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus deploy

```
Usage: morpheus deploy [environment]
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Deploy to an environment using the morpheus.yml file, located in the working directory.
```


### morpheus deployments

```
Usage: morpheus deployments [command] [options]
Commands:
	add
	list
	remove
	update
	versions
```

#### morpheus deployments add

```
Usage: morpheus deployments add [name]
        --description DESCRIPTION    Description
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus deployments list

```
Usage: morpheus deployments list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus deployments remove

```
Usage: morpheus deployments remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus deployments update

```
Usage: morpheus deployments update [name] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus deployments versions

```
Usage: morpheus deployments versions [name] versions
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus groups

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

#### morpheus groups add

```
Usage: morpheus groups add [name]
        --name VALUE                 Name
        --code VALUE                 Code (optional)
        --location VALUE             Location (optional)
        --use                        Make this the current active group
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Create a new group.
```

#### morpheus groups add-cloud

```
Usage: morpheus groups add-cloud [name] CLOUD
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Add a cloud to a group.
```

#### morpheus groups current

```
Usage: morpheus groups current
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Prints the name of the current active group
```

#### morpheus groups get

```
Usage: morpheus groups get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs details about a specific group.
```

#### morpheus groups list

```
Usage: morpheus groups list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a paginated list of groups.
```

#### morpheus groups remove

```
Usage: morpheus groups remove [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -y, --yes                        Auto Confirm
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Delete a group.
```

#### morpheus groups remove-cloud

```
Usage: morpheus groups remove-cloud [name] CLOUD
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Remove a cloud from a group.
```

#### morpheus groups unuse

```
Usage: morpheus groups unuse
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will clear the current active group.
You will be prompted for a Group during provisioning.
```

#### morpheus groups update

```
Usage: morpheus groups update [name] [options]
        --name VALUE                 Name (optional)
        --code VALUE                 Code (optional)
        --location VALUE             Location (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Update an existing group.
```

#### morpheus groups use

```
Usage: morpheus groups use [name]
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This sets the active group.
The active group will be auto-selected for use during provisioning.
You can still use the --group option to override this.
```


### morpheus hosts

```
Usage: morpheus hosts [command] [options]
Commands:
	add
	get
	list
	logs
	make-managed
	remove
	resize
	run-workflow
	server-types
	start
	stats
	stop
	upgrade-agent
```

#### morpheus hosts add

```
Usage: morpheus hosts add [cloud] [name]
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -t, --type TYPE                  Server Type Code
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts get

```
Usage: morpheus hosts get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --yaml                       YAML Output
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts list

```
Usage: morpheus hosts list
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -M, --managed                    Show only Managed Servers
    -U, --unmanaged                  Show only Unmanaged Servers
    -t, --type TYPE                  Show only Certain Server Types
    -p, --power STATE                Filter by Power Status
    -i, --ip IPADDRESS               Filter by IP Address
        --vm
                                     Show only virtual machines
        --hypervisor
                                     Show only VM Hypervisors
        --container
                                     Show only Container Hypervisors
        --baremetal
                                     Show only Baremetal Servers
        --status STATUS
                                     Filter by Status
        --agent
                                     Show only Servers with the agent installed
        --noagent
                                     Show only Servers with No agent
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts logs

```
Usage: morpheus hosts logs [name]
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts make-managed

```
Usage: morpheus hosts make-managed [name]
        --sshUsername VALUE          SSH Username
        --sshPassword VALUE          SSH Password (optional)
        --serverOs VALUE             OS Type (optional)
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts remove

```
Usage: morpheus hosts remove [name] [-f] [-S]
    -f, --force                      Force Remove
    -S, --skip-remove-infrastructure Skip removal of underlying cloud infrastructure
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts resize

```
Usage: morpheus hosts resize [name]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts run-workflow

```
Usage: morpheus hosts run-workflow [name] [workflow]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts server-types

```
Usage: morpheus hosts server-types [cloud]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts start

```
Usage: morpheus hosts start [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts stats

```
Usage: morpheus hosts stats [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts stop

```
Usage: morpheus hosts stop [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus hosts upgrade-agent

```
Usage: morpheus hosts upgrade-agent [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus incidents

```
Usage: morpheus incidents [command] [options]
Commands:
	close
	get
	history
	list
	notifications
	quarantine
	reopen
	stats
	update
```

#### morpheus incidents close

```
Usage: morpheus incidents close [id list]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents get

```
Usage: morpheus incidents get [id list]
        --history                    Display Incident History
        --notifications              Display Incident Notifications
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents history

```
Usage: morpheus incidents history [id] [options]
        --severity LIST              Filter by severity. critical, warning, info
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --last-updated TIME          Filter by Last Updated (gte)
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents list

```
Usage: morpheus incidents list
        --status LIST                Filter by status. open, closed
        --severity LIST              Filter by severity. critical, warning, info
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --last-updated TIME          Filter by Last Updated (gte)
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents notifications

```
Usage: morpheus incidents notifications [id] [options]
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents quarantine

```
Usage: morpheus incidents quarantine [id list]
        --disabled                   Disable Quarantine instead
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents reopen

```
Usage: morpheus incidents reopen [id list]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents stats

```
Usage: morpheus incidents stats
    -m, --max MAX                    Max open incidents to display. Default is 25
    -o, --offset OFFSET              Offset open incidents results for pagination.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus incidents update

```
Usage: morpheus incidents update [id]
    -c, --comment STRING             Comment on this incident
        --resolution STRING          Description of the resolution to this incident
        --status STATUS              Set status (open or closed)
        --severity STATUS            Set severity (critical, warning or info)
        --name STRING                Set display name (subject)
        --startDate TIME             Set start time
        --endDate TIME               Set end time
        --inUptime BOOL              Set 'In Availability'
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus instance-types

```
Usage: morpheus instance-types [command] [options]
Commands:
	get
	list
```

#### morpheus instance-types get

```
Usage: morpheus instance-types get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instance-types list

```
Usage: morpheus instance-types list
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


### morpheus instances

```
Usage: morpheus instances [command] [options]
Commands:
	action
	actions
	add
	apply-security-groups
	backup
	backups
	clone
	console
	containers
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
	scaling
	scaling-update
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

#### morpheus instances action

```
Usage: morpheus instances action [id list] -a CODE
    -a, --action CODE                Instance Action CODE to execute
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Execute an action for a instance or instances
```

#### morpheus instances actions

```
Usage: morpheus instances actions [id or name list]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs the list of the actions available to specified instance(s).
```

#### morpheus instances add

```
Usage: morpheus instances add [type] [name]
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -t, --type CODE                  Instance Type
        --copies NUMBER              Number of copies to provision
        --layout-size NUMBER         Apply a multiply factor of containers/vms within the instance
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances apply-security-groups

```
Usage: morpheus instances apply-security-groups [name] [-S] [-c]
    -S, --secgroups SECGROUPS        Apply the specified comma separated security group ids
    -c, --clear                      Clear all security groups
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances backup

```
Usage: morpheus instances backup [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances backups

```
Usage: morpheus instances backups [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances clone

```
Usage: morpheus instances clone [name] -g GROUP
        --name VALUE                 Name - Enter a name for the new instance
    -g, --group GROUP                Group Name or ID for the new instance
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances console

```
Usage: morpheus instances console [name]
    -n, --node NODE_ID               Scope console to specific Container or VM
```

#### morpheus instances containers

```
Usage: morpheus instances containers [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances delenv

```
Usage: morpheus instances delenv [name] VAR
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances eject

```
Usage: morpheus instances eject [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances envs

```
Usage: morpheus instances envs [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances firewall-disable

```
Usage: morpheus instances firewall-disable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances firewall-enable

```
Usage: morpheus instances firewall-enable [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances get

```
Usage: morpheus instances get [name]
        --containers                 Display Instance Containers
        --nodes                      Alias for --containers
        --vms                        Alias for --containers
        --scaling                    Display Instance Scaling Settings
        --lb                         Display Load Balancer Details
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances import-snapshot

```
Usage: morpheus instances import-snapshot [name]
        --storage-provider ID        Optional storage provider
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances list

```
Usage: morpheus instances list
    -g, --group GROUP                Group Name or ID
    -c, --cloud CLOUD                Cloud Name or ID
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances logs

```
Usage: morpheus instances logs [name]
    -n, --node NODE_ID               Scope logs to specific Container or VM
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances remove

```
Usage: morpheus instances remove [name] [-fB]
    -f, --force                      Force Remove
    -B, --keep-backups               Preserve copy of backups
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances resize

```
Usage: morpheus instances resize [name]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances restart

```
Usage: morpheus instances restart [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances restart-service

```
Usage: morpheus instances restart-service [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances run-workflow

```
Usage: morpheus instances run-workflow [name] [workflow] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances scaling

```
Usage: morpheus instances scaling [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Show scaling threshold information for an instance.
```

#### morpheus instances scaling-update

```
Usage: morpheus instances scaling-update [name]
        --autoUp on|off              Auto Upscale - Enable auto upscaling
        --autoDown on|off            Auto Downscale - Enable auto downscaling
        --zoneId ID                  Cloud (optional) - Choose a cloud to scale into.
        --minCount NUMBER            Min Count (optional) - Minimum number of nodes
        --maxCount NUMBER            Max Count (optional) - Maximum number of nodes
        --memoryEnabled on|off       Enable Memory Threshold - Scale when memory thresholds are met.
        --minMemory PERCENT          Min Memory (optional) - Minimum memory percent (0-100)
        --maxMemory PERCENT          Max Memory (optional) - Maximum memory percent (0-100)
        --diskEnabled on|off         Enable Disk Threshold - Scale when disk thresholds are met.
        --minDisk PERCENT            Min Disk (optional) - Minimum storage percent (0-100)
        --maxDisk PERCENT            Max Disk (optional) - Maximum storage percent (0-100)
        --cpuEnabled on|off          Enable CPU Threshold - Scale when cpu thresholds are met.
        --minCpu PERCENT             Min CPU (optional) - Minimum CPU percent (0-100)
        --maxCpu PERCENT             Max CPU (optional) - Maximum CPU percent (0-100)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Update scaling threshold information for an instance.
```

#### morpheus instances security-groups

```
Usage: morpheus instances security-groups [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances setenv

```
Usage: morpheus instances setenv [name] VAR VALUE [-e]
    -e                               Exportable
    -M                               Masked
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances start

```
Usage: morpheus instances start [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances start-service

```
Usage: morpheus instances start-service [name]
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances stats

```
Usage: morpheus instances stats [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances status-check

```
Usage: morpheus instances status-check [name]
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances stop

```
Usage: morpheus instances stop [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances stop-service

```
Usage: morpheus instances stop-service [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances suspend

```
Usage: morpheus instances suspend [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus instances update

```
Usage: morpheus instances update [name]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus key-pairs

```
Usage: morpheus key-pairs [command] [options]
Commands:
	add
	get
	list
	remove
	update
```

#### morpheus key-pairs add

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

#### morpheus key-pairs get

```
Usage: morpheus key-pairs get [name]
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus key-pairs list

```
Usage: morpheus key-pairs list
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

#### morpheus key-pairs remove

```
Usage: morpheus key-pairs remove [name]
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

#### morpheus key-pairs update

```
Usage: morpheus key-pairs update [name] [options]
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


### morpheus library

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

#### morpheus library add

```
Usage: morpheus library add
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library add-version

```
Usage: morpheus library add-version [name]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library get

```
Usage: morpheus library get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library list

```
Usage: morpheus library list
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

#### morpheus library option-lists

```
Usage: morpheus library option-lists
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

#### morpheus library option-lists-add

```
Usage: morpheus library option-lists-add [type] [options]
    -t, --type TYPE                  Option List Type. (rest, manual)
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --sourceUrl VALUE            Source Url - A REST URL can be used to fetch list data and is cached in the appliance database.
        --ignoreSSLErrors on|off     Ignore SSL Errors (optional) Default: off
        --sourceMethod VALUE         Source Method Default: GET
        --initialDataset VALUE       Initial Dataset (optional) - Create an initial json dataset to be used as the collection for this option list. It should be a list containing objects with properties 'name', and 'value'. However, if there is a translation script, that will also be passed through.
        --translationScript VALUE    Translation Script (optional) - Create a js script to translate the result data object into an Array containing objects with properties name, and value. The input data is provided as data and the result should be put on the global variable results.
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-lists-get

```
Usage: morpheus library option-lists-get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs details about a particular Option List.
```

#### morpheus library option-lists-remove

```
Usage: morpheus library option-lists-remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-lists-update

```
Usage: morpheus library option-lists-update [name] [options]
        --name VALUE                 Name (optional)
        --description VALUE          Description (optional)
        --sourceUrl VALUE            Source Url (optional) - A REST URL can be used to fetch list data and is cached in the appliance database.
        --ignoreSSLErrors on|off     Ignore SSL Errors (optional)
        --sourceMethod VALUE         Source Method (optional)
        --initialDataset VALUE       Initial Dataset (optional) - Create an initial json dataset to be used as the collection for this option list. It should be a list containing objects with properties 'name', and 'value'. However, if there is a translation script, that will also be passed through.
        --translationScript VALUE    Translation Script (optional) - Create a js script to translate the result data object into an Array containing objects with properties name, and value. The input data is provided as data and the result should be put on the global variable results.
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-types

```
Usage: morpheus library option-types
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

#### morpheus library option-types-add

```
Usage: morpheus library option-types-add [options]
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --fieldName VALUE            Field Name - This is the input fieldName property that the value gets assigned to.
        --type VALUE                 Type Default: text
        --fieldLabel VALUE           Field Label - This is the input label that shows typically to the left of a custom option.
        --placeHolder VALUE          Placeholder (optional)
        --defaultValue VALUE         Default Value (optional)
        --required on|off            Required (optional) Default: off
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-types-get

```
Usage: morpheus library option-types-get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-types-remove

```
Usage: morpheus library option-types-remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library option-types-update

```
Usage: morpheus library option-types-update [name] [options]
        --name VALUE                 Name (optional)
        --description VALUE          Description (optional)
        --fieldName VALUE            Field Name (optional) - This is the input fieldName property that the value gets assigned to.
        --type VALUE                 Type (optional)
        --fieldLabel VALUE           Field Label (optional) - This is the input label that shows typically to the left of a custom option.
        --placeHolder VALUE          Placeholder (optional)
        --defaultValue VALUE         Default Value (optional)
        --required on|off            Required (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library remove

```
Usage: morpheus library remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus library update

```
Usage: morpheus library update [name] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus license

```
Usage: morpheus license [command] [options]
Commands:
	apply
	get
```

#### morpheus license apply

```
Usage: morpheus license apply [key]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus license get

```
Usage: morpheus license get
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus load-balancers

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

#### morpheus load-balancers add

```
Usage: morpheus load-balancers add [name] -t LB_TYPE
    -t, --type LB_TYPE               Load Balancer Type
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus load-balancers get

```
Usage: morpheus load-balancers get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus load-balancers list

```
Usage: morpheus load-balancers list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus load-balancers remove

```
Usage: morpheus load-balancers remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus load-balancers types

```
Usage: morpheus load-balancers types
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus load-balancers update

```
Usage: morpheus load-balancers update [name] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus login

```
Usage: morpheus login
    -u, --username USERNAME          Username
    -p, --password PASSWORD          Password
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus logout

```
Usage: morpheus logout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus monitoring-contacts

```
Usage: morpheus monitoring-contacts [command] [options]
Commands:
	add
	get
	list
	remove
	update
```

#### morpheus monitoring-contacts add

```
Usage: morpheus monitoring-contacts add [id]
        --name STRING                Contact name
        --email STRING               Contact email address
        --mobile STRING              Contact sms addresss
        --slackHook STRING           Contact slack hook
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus monitoring-contacts get

```
Usage: morpheus monitoring-contacts get [id list]
        --history                    Display History
        --notifications              Display Notifications
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus monitoring-contacts list

```
Usage: morpheus monitoring-contacts list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus monitoring-contacts remove

```
Usage: morpheus monitoring-contacts remove [id list]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus monitoring-contacts update

```
Usage: morpheus monitoring-contacts update [id]
        --name STRING                Contact name
        --email STRING               Contact email address
        --mobile STRING              Contact sms addresss
        --slackHook STRING           Contact slack hook
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus remote

```
Usage: morpheus remote [command] [options]
Commands:
	add
	check
	current
	get
	list
	remove
	setup
	unuse
	update
	use
```

#### morpheus remote add

```
Usage: morpheus remote add [name] [url]
    [name]                           The name for your appliance. eg. mymorph
    [url]                            The url of your appliance eg. https://morpheus.mycompany.com
        --use                        Make this the current appliance
    -d, --default                    Does the same thing as --use
        --secure                     Prevent insecure HTTPS communication.  This is enabled by default.
        --insecure                   Allow insecure HTTPS communication.  i.e. Ignore SSL errors.
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will add a new remote appliance to your morpheus client configuration.
If the new remote is your one and only, --use is automatically applied and 
it will be made the current remote appliance.
This command will prompt you to login and/or setup a fresh appliance.
Prompting can be skipped with use of the --quiet option.
```

#### morpheus remote check

```
Usage: morpheus remote check [name]
    -a, --all                        Refresh all appliances
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This can be used to refresh a remote appliance status.
It makes an api request to the configured appliance url, and stores the status 
of the server and other info, e.g. version, in the local morpheus cli configuration.
```

#### morpheus remote current

```
Usage: morpheus remote current
    -n, --name                       Print only the name.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Print details about the current remote appliance.The default behavior is the same as 'remote get current'.
```

#### morpheus remote get

```
Usage: morpheus remote get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus remote list

```
Usage: morpheus remote list
    -a, --all                        Show all the appliance activity details
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Quote values for CSV Output. Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This outputs a list of the configured remote appliances. It also indicates
the current appliance. The current appliance is where morpheus will send 
its commands by default. That is, in absence of the '--remote' option.
```

#### morpheus remote remove

```
Usage: morpheus remote remove [name]
    -y, --yes                        Auto Confirm
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This will delete an appliance from your list.
```

#### morpheus remote setup

```
Usage: morpheus remote setup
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

#### morpheus remote unuse

```
Usage: morpheus remote unuse
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This clears the current remote appliance.
You will need to use an appliance, or pass the --remote option to your commands.
```

#### morpheus remote update

```
Usage: morpheus remote update [name]
        --url URL                    Update the url of your remote appliance
        --secure                     Prevent insecure HTTPS communication.  This is enabled by default
        --insecure                   Allow insecure HTTPS communication.  i.e. Ignore SSL errors.
        --use                        Make this the current appliance
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

This can be used to update remote appliance settings.
```

#### morpheus remote use

```
Usage: morpheus remote use [name]
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Make an appliance the current remote appliance.
This allows you to switch between your different appliances.
You may override this with the --remote option in your commands.
```


### morpheus roles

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

#### morpheus roles add

```
Usage: morpheus roles add [options]
        --authority VALUE            Name
        --description VALUE          Description (optional)
        --roleType VALUE             Role Type (optional) Default: user
        --baseRole VALUE             Copy From Role (optional)
        --multitenant on|off         Multitenant (optional) Default: off - A Multitenant role is automatically copied into all existing subaccounts as well as placed into a subaccount when created. Useful for providing a set of predefined roles a Customer can use
        --instanceLimits.maxStorage VALUE
                                     Max Storage (bytes) (optional)
        --instanceLimits.maxMemory VALUE
                                     Max Memory (bytes) (optional)
        --instanceLimits.maxCpu VALUE
                                     CPU Count (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles get

```
Usage: morpheus roles get [name]
        --feature-access             Display Feature Access
        --group-access               Display Group Access
        --cloud-access               Display Cloud Access
        --instance-type-access       Display Instance Type Access
        --all-access                 Display All Access Lists
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles list

```
Usage: morpheus roles list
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

#### morpheus roles remove

```
Usage: morpheus roles remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update

```
Usage: morpheus roles update [name] [options]
        --authority VALUE            Name
        --description VALUE          Description (optional)
        --multitenant on|off         Multitenant (optional) Default: off - A Multitenant role is automatically copied into all existing subaccounts as well as placed into a subaccount when created. Useful for providing a set of predefined roles a Customer can use
        --instanceLimits.maxStorage VALUE
                                     Max Storage (bytes) (optional)
        --instanceLimits.maxMemory VALUE
                                     Max Memory (bytes) (optional)
        --instanceLimits.maxCpu VALUE
                                     CPU Count (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-cloud-access

```
Usage: morpheus roles update-cloud-access [name] [cloud] [full|none]
    -g, --group GROUP                Group to find cloud in
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-feature-access

```
Usage: morpheus roles update-feature-access [name] [code] [full|read|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-global-cloud-access

```
Usage: morpheus roles update-global-cloud-access [name] [full|custom|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-global-group-access

```
Usage: morpheus roles update-global-group-access [name] [code] [full|read|custom|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-global-instance-type-access

```
Usage: morpheus roles update-global-instance-type-access [name] [full|custom|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-group-access

```
Usage: morpheus roles update-group-access [name] [group] [full|read|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus roles update-instance-type-access

```
Usage: morpheus roles update-instance-type-access [name] [instance-type] [full|none]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus security-group-rules

```
Usage: morpheus security-group-rules [command] [options]
Commands:
	add-custom-rule
	add-instance-rule
	list
	remove
```

#### morpheus security-group-rules add-custom-rule

```
Usage: morpheus security-group-rules add-custom-rule SOURCE_CIDR PORT_RANGE PROTOCOL [options]
	SOURCE_CIDR: CIDR to white-list
	PORT_RANGE: Port value (i.e. 123) or port range (i.e. 1-65535)
	PROTOCOL: tcp, udp, icmp
    -s, --secgroup SECGROUP          Security Group ID (Use will use security as set with 'security-groups use id'
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-group-rules add-instance-rule

```
Usage: morpheus security-group-rules add_instance_rule SOURCE_CIDR INSTANCE_TYPE_ID [options]
	SOURCE_CIDR: CIDR to white-list
	INSTANCE_TYPE_ID: ID of the Instance Type to access
    -s, --secgroup secgroup          Security Group ID (Use will use security as set with 'security-groups use id'
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-group-rules list

```
Usage: morpheus security-group-rules list [id]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-group-rules remove

```
Usage: morpheus security-group-rules remove [id] [options]
    -s, --secgroup secgroup          Security Group ID (Use will use security as set with 'security-groups use id'
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus security-groups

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

#### morpheus security-groups add

```
Usage: morpheus security-groups add [name] [options]
        --description Description    Description of the security group
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-groups get

```
Usage: morpheus security-groups get [id]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-groups list

```
Usage: morpheus security-groups list
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-groups remove

```
Usage: morpheus security-groups remove [id]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-groups unuse

```
Usage: morpheus security-groups use [id] [--none]
        --none                       Do not use an active group.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus security-groups use

```
Usage: morpheus security-groups use [id] [--none]
        --none                       Do not use an active group.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus shell

```
Usage: morpheus shell
        --norc                       Do not read and execute the personal initialization script .morpheusrc
    -I, --insecure                   Allow for insecure HTTPS communication i.e. bad SSL certificate
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus tasks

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

#### morpheus tasks add

```
Usage: morpheus tasks add [name] -t TASK_TYPE
    -t, --type TASK_TYPE             Task Type
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus tasks get

```
Usage: morpheus tasks get [task]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus tasks list

```
Usage: morpheus tasks list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus tasks remove

```
Usage: morpheus tasks remove [task]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus tasks types

```
Usage: morpheus tasks types
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus tasks update

```
Usage: morpheus tasks update [task] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus users

```
Usage: morpheus users [command] [options]
Commands:
	add
	get
	list
	remove
	update
```

#### morpheus users add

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
        --role VALUE                 Role (optional) - Role names (comma separated)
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

#### morpheus users get

```
Usage: morpheus users get [username]
        --feature-access             Display Feature Access
        --all-access                 Display All Access Lists
    -a, --account ACCOUNT            Account Name
    -A, --account-id ID              Account ID
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus users list

```
Usage: morpheus users list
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

#### morpheus users remove

```
Usage: morpheus users remove [username]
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

#### morpheus users update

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
        --role VALUE                 Role (optional) - Role names (comma separated)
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


### morpheus version

```
morpheus version
    -v, --short                      Print only the client version number
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus virtual-images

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

#### morpheus virtual-images add

```
Usage: morpheus virtual-images add [name] -t TYPE
    -t, --type TYPE                  Virtual Image Type
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images add-file

```
Usage: morpheus virtual-images add-file [name] [filepath]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images get

```
Usage: morpheus virtual-images get [name]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images list

```
Usage: morpheus virtual-images list
    -t, --type IMAGE_TYPE            Image Type
        --all                        All Images
        --user                       User Images
        --system                     System Images
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images remove

```
Usage: morpheus virtual-images remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images remove-file

```
Usage: morpheus virtual-images remove-file [name] [filename]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images types

```
Usage: morpheus virtual-images types
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus virtual-images update

```
Usage: morpheus virtual-images update [name] [options]
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus whoami

```
Usage: morpheus whoami [options]
    -n, --name                       Print only your username.
    -f, --feature-access             Display Feature Access
    -t, --token-only                 Print your access token only
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


### morpheus workflows

```
Usage: morpheus workflows [command] [options]
Commands:
	add
	get
	list
	remove
	update
```

#### morpheus workflows add

```
Usage: morpheus workflows add [name] --tasks x,y,z
        --tasks x,y,z                List of tasks to run in order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus workflows get

```
Usage: morpheus workflows get [task]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus workflows list

```
Usage: morpheus workflows list
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus workflows remove

```
Usage: morpheus workflows remove [name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus workflows update

```
Usage: morpheus workflows update [name] --tasks x,y,z
        --tasks x,y,z                New list of tasks to run in order
        --name NAME                  New name for workflow
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```


## ENVIRONMENT VARIABLES

Morpheus has only one environment variable that it uses.

### MORPHEUS_CLI_HOME

The **MORPHEUS_CLI_HOME** variable is where morpheus CLI stores its configuration files.
This can be set to allow a single system user to maintain many different configurations
If the directory does not exist, morpheus will attempt to create it.

The default home directory is **$HOME/.morpheus**

To see how this works, run the following:

```shell
MORPHEUS_CLI_HOME=~/.morpheus_test morpheus shell
```

Now, in your new morpheus shell, you can see that it is a fresh environment.
There are no remote appliances configured.

```shell
morpheus> remote list

Morpheus Appliances
==================

You have no appliances configured. See the `remote add` command.

```

You can use this to create isolated environments (sandboxes), within which to execute your morpheus commands.

```shell
export MORPHEUS_CLI_HOME=~/morpheus_test
morpheus remote add myremote https://testmorpheusappliance.mycompany.com --insecure
morpheus instances list
```

Morpheus saves the remote appliance information, including api access tokens, 
to the $MORPHEUS_HOME_DIRECTORY. These files are saved with file permissions **6000**.
So, only one system user should be allowed to execute morpheus with that home directory.
See [Configuration](#Configuration) for more information on the files morpheus reads and writes.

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

