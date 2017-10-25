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
	archives
	checks
	clouds
	containers
	deploy
	deployments
	groups
	hosts
	image-builder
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
	recent-activity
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
	add-instance-config
	add-tier
	available-tiers
	connect-tiers
	disconnect-tiers
	duplicate
	get
	list
	remove
	remove-instance
	remove-instance-config
	remove-tier
	update
	update-tier
	upload-image
```

#### morpheus app-templates add

```
Usage: morpheus app-templates add [name] [options]
        --config JSON                App Template Config JSON
        --config-yaml YAML           App Template Config YAML
        --config-file FILE           App Template Config from a local JSON or YAML file
        --name VALUE                 Name
        --description VALUE          Description (optional)
        --category VALUE             Category (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Create a new app template.
[name] is optional and can be passed as --name or inside the config instead.
```

#### morpheus app-templates add-instance

```
Usage: morpheus app-templates add-instance [template] [tier] [instance-type]
        --name VALUE                 Instance Name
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

Update an app template, adding an instance.
[template] is required. This is the name or id of an app template.
[tier] is required and will be prompted for. This is the name of the tier.
[instance-type] is required and will be prompted for. This is the type of instance.
```

#### morpheus app-templates add-instance-config

```
Usage: morpheus app-templates add-instance-config [template] [tier] [instance]
    -g, --group GROUP                Group
    -c, --cloud CLOUD                Cloud
    -e, --env ENVIRONMENT            Environment
        --name VALUE                 Instance Name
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

Update an app template, adding an instance config.
[template] is required. This is the name or id of an app template.
[tier] is required. This is the name of the tier.
[instance] is required. This is the type of instance.
```

#### morpheus app-templates add-tier

```
Usage: morpheus app-templates add-tier [template] [tier]
        --name VALUE                 Tier Name
        --bootOrder NUMBER           Boot Order
        --linkedTiers x,y,z          Connected Tiers.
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

#### morpheus app-templates connect-tiers

```
Usage: morpheus app-templates connect-tiers [template] [Tier1] [Tier2]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates disconnect-tiers

```
Usage: morpheus app-templates disconnect-tiers [template] [Tier1] [Tier2]
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates duplicate

```
Usage: morpheus app-templates duplicate [template] [new name]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Duplicate an app template.
[template] is required. This is the name or id of an app template.
[new name] is required. This is the name for the clone.
```

#### morpheus app-templates get

```
Usage: morpheus app-templates get [template]
    -c, --config                     Display raw config only. Default is YAML. Combine with -j for JSON instead.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
        --yaml                       YAML Output
        --csv                        CSV Output
        --csv-delim CHAR             Delimiter for CSV Output values. Default: ','
        --csv-newline [CHAR]         Delimiter for CSV Output rows. Default: '\n'
        --csv-quotes                 Wrap CSV values with ". Default: false
        --csv-no-header              Exclude header for CSV Output.
        --fields x,y,z               Filter Output to a limited set of fields. Default is all fields.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -r, --remote REMOTE              Remote Appliance Name to use for this command. The active appliance is used by default.
    -I, --insecure                   Allow insecure HTTPS communication.  i.e. bad SSL certificate.
    -T, --token ACCESS_TOKEN         Access Token for api requests. While authenticated to a remote, the current saved credentials are used.
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Get details about an app template.
[template] is required. This is the name or id of an app template.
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

List app templates.
```

#### morpheus app-templates remove

```
Usage: morpheus app-templates remove [template]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Delete an app template.
[template] is required. This is the name or id of an app template.
```

#### morpheus app-templates remove-instance

```
Usage: morpheus app-templates remove-instance [template] [tier] [instance]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates remove-instance-config

```
Usage: morpheus app-templates remove-instance-config [template] [tier] [instance] -g GROUP -c CLOUD
    -g, --group GROUP                Group
    -c, --cloud CLOUD                Cloud
    -e, --env ENV                    Environment
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Update an app template, removing a specified instance config.
[template] is required. This is the name or id of an app template.
[tier] is required. This is the name of the tier.
[instance] is required. This is the type of instance.
The config scope is specified with the -g GROUP, -c CLOUD and -e ENV. The -g and -c options are required.
```

#### morpheus app-templates remove-tier

```
Usage: morpheus app-templates remove-tier [template] [tier]
    -y, --yes                        Auto Confirm
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

#### morpheus app-templates update

```
Usage: morpheus app-templates update [template] [options]
        --config JSON                App Template Config JSON
        --config-yaml YAML           App Template Config YAML
        --config-file FILE           App Template Config from a local JSON or YAML file
        --name VALUE                 Name (optional)
        --description VALUE          Description (optional)
        --category VALUE             Category (optional)
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Update an app template.
[template] is required. This is the name or id of an app template.
[options] Available options include --name and --description. This will update only the specified values.
[--config] or [--config-file] can be used to replace the entire app template.
```

#### morpheus app-templates update-tier

```
Usage: morpheus app-templates update-tier [template] [tier]
        --name VALUE                 Tier Name
        --bootOrder NUMBER           Boot Order
        --linkedTiers x,y,z          Connected Tiers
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

#### morpheus app-templates upload-image

```
Usage: morpheus app-templates upload-image [template] [file]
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

Upload an image file to be used as the icon for an app template.
[template] is required. This is the name or id of an app template.
[file] is required. This is the local path of a file to upload [png|jpg|svg].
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
Usage: morpheus apps remove [name] [-fB]
    -f, --force                      Force Delete
    -B, --keep-backups               Preserve copy of backups
        --remove-instances [on|off]  Remove instances. Default is on.
        --remove-volumes [on|off]    Remove Volumes. Default is on. Applies to certain types only.
        --releaseEIPs                Release EIPs. Default is false. Applies to Amazon only.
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
Usage: morpheus apps update [name] [options]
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


### morpheus archives

```
Usage: morpheus archives [command] [options]
Commands:
	add
	add-file-link
	download
	download-bucket
	file-history
	get
	get-file
	list
	list-files
	ls
	remove
	remove-file
	remove-file-link
	rm
	update
	upload
```

#### morpheus archives add

```
Usage: morpheus archives add [options]
        --name VALUE                 Name
        --description VALUE          Description
        --storageProvider VALUE      Storage Provider ID
        --payload JSON               JSON Payload
        --payload-file FILE          JSON Payload from a local file
        --visibility [private|public]
                                     Visibility determines if read access is restricted to the specified Tenants (Private) or all tenants (Public).
        --accounts LIST              Tenant Accounts (comma separated ids)
        --isPublic [on|off]          Enabling Public URL allows files to be downloaded without any authentication.
    -O, --option OPTION              Option in the format var="value"
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
        --json-raw                   JSON Output that is not so pretty.
    -d, --dry-run                    Dry Run, print the API request instead of executing it
    -q, --quiet                      No Output, do not print to stdout
    -C, --nocolor                    Disable ANSI coloring
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

Create a new archive bucket.
```

#### morpheus archives add-file-link

```
