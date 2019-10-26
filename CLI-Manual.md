# CLI Manual

Use the following command to view the CLI Manual:

```bash
morpheus man
```

The entire CLI manual used to be documented here, however it has grown too large. 

Use the `morpheus man` command to generate and read the CLI manual. The document is located at  `~/.morpheus/CLI-Manual-4.1.1.md`, depending on the version installed.

Here is just the first part of what the CLI Manual document looks like:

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
    -h, --help                       Print this help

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
    access-token
    alias
    appliance-settings
    apps
    archives
    benchmark
    blueprints
    clouds
    clusters
    containers
    cypher
    datastores
    deploy
    deployments
    edit-profile
    edit-rc
    environments
    execute-schedules
    execution-request
    file-copy-request
    groups
    hosts
    image-builder
    instance-types
    instances
    key-pairs
    library-file-templates
    library-instance-types
    library-layouts
    library-node-types
    library-option-lists
    library-option-types
    library-scripts
    library-upgrades
    license
    load-balancers
    login
    logout
    logs
    monitor-alerts
    monitor-apps
    monitor-checks
    monitor-contacts
    monitor-groups
    monitor-incidents
    network-domains
    network-groups
    network-pool-servers
    network-pools
    network-proxies
    network-services
    networks
    passwd
    policies
    power-schedules
    process
    recent-activity
    remote
    reports
    resource-folders
    resource-pools
    roles
    security-groups
    shell
    storage-buckets
    tasks
    tenants
    user-groups
    user-settings
    user-sources
    users
    version
    virtual-images
    whoami
    wiki
    workflows
Options:
    -e, --exec EXPRESSION            Execute the command(s) expression. This is an alternative to passing [command] [options]
        --noprofile                  Do not read and execute the personal initialization script .morpheus_profile
    -C, --nocolor                    Disable ANSI coloring
    -B, --benchmark                  Print benchmark time after the command is finished.
    -V, --debug                      Print extra output for debugging.
    -v, --version                    Print the version.
    -h, --help                       Print this help

For more information, see https://github.com/gomorpheus/morpheus-cli/wiki
```
