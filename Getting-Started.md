The Morpheus CLI is a ruby based command line interface that provides a lot of functionality out of the box and is rapidly growing in coverage to be able to perform every task that can be performed in the Morpheus UI. It is also a great way to get started in exploring the morpheus API and understanding some of the data model aspects.

## Installation

A Prerequisite to running the CLI is to have ruby 2.0.0+ installed (2.5 or greater recommended). Once the ruby runtime is installed simply use rubygems to install the cli `gem install morpheus-cli`. Once the gem is installed all cli commands can be run on the shell via `morpheus`. 

## Setup

The first thing that needs to be done after installing the cli is pointing the cli to the appliance. The CLI can be pointed at many appliances and uses the RESTful OAUTH public developer apis to perform tasks. To set this up simply add a remote appliance with the command `morpheus remote add [name] [url]`.

```
morpheus remote add dev https://mymorpheus.com
morpheus remote use dev
morpheus login
```

There are several commands available when dealing with configuration of remote appliances. To see what commands are available just type `morpheus remote`.

The above setup is redundant, because the first remote added is used by default and `remote add` will prompt to login (or setup), and the first remote added is used by default. Prompting can be skipped with `-N` or `--quiet`, for example with the command `remote add dev https://mymorpheus.com -N --use`

If you want to have the client Ignore SSL Errors, use `--insecure`, for example with the command `remote add dev https://mymorpheus.com --insecure`.

## Getting Started

To get started with the CLI, the [shell](Shell) command is helpful. It provides a way to view and search your command history and some autocomplete features for learning the CLI. Most importantly, you do not need to prefix every command with `morpheus `, as you do when working in your operating system's terminal like Bash or PowerShell.

To confirm that we are hooked into the appliance properly lets check our authentication information:

```
morpheus> whoami
Current User
==================

ID: 1
Account: Labs (Master Account)
First Name: Demo
Last Name: Environment
Username: david
Email: david@morpheusdata.com
Role: System Admin

Current User | dev http://localhost:8080
==================

      ID: 127
  Tenant: Labs (Master Account)
    Name: David E
Username: david
   Email: david@morpheusdata.com
    Role: System Admin

```

Fantastic! We are now ready to start our adventure in the Morpheus CLI. If this command fails please be sure to verify the appliance url entered previously is correct, and also verify the provided credentials are correctly entered.

While the CLI is always under development, it provides a ton of features that that make working with the morpheus api easy. There are several base commands with subcommands within for example. Lets look at what happens when we simply type `morpheus` on the command line:

```
morpheus: [command] argument is required.
Usage: morpheus [command] [options]
Commands:
    access-token
    activity
    alias
    appliance-settings
    approvals
    apps
    archives
    backup-settings
    benchmark
    blueprints
    budgets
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
    guidance
    health
    hosts
    image-builder
    instance-types
    instances
    integrations
    invoices
    jobs
    key-pairs
    library-cluster-layouts
    library-file-templates
    library-instance-types
    library-layouts
    library-node-types
    library-option-lists
    library-option-types
    library-scripts
    library-spec-templates
    library-upgrades
    license
    load-balancers
    log-settings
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
    network-routers
    network-services
    networks
    passwd
    ping
    policies
    power-schedules
    price-sets
    prices
    process
    provisioning-licenses
    provisioning-settings
    recent-activity
    remote
    reports
    resource-folders
    resource-pools
    roles
    security-groups
    service-plans
    setup
    shell
    storage-buckets
    subnets
    tasks
    tenants
    user-groups
    user-settings
    user-sources
    users
    version
    virtual-images
    whitelabel-settings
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

The cli is split into commands. Many of these commands have subcommands available for performing certain actions. For example lets look at `morpheus users`
	
```
morpheus: [command] argument is required
Usage: morpheus users [command] [options]
Commands:
    add
    count
    get
    list
    passwd
    permissions
    remove
    update
```

```
morpheus> groups list

Morpheus Groups
==================

   Automation - denver
=> Demo - Multi
   Morpheus AWS - US-West
   Morpheus Azure - US West
   Morpheus Google - Auto
   morpheus-approvals - 
   NIck-Demo - Chicago
   San Mateo Hyper-V - San Mateo, CA
   San Mateo Nutanix - San Mateo, CA
   San Mateo Openstack - San Mateo, CA
   San Mateo Servers - San Mateo, CA
   San Mateo UCS - San Mateo, CA
   San Mateo Vmware - San Mateo, CA
   San Mateo Xen - San Mateo, CA
   snow-approvals - 
   SoftLayer - Dallas-9

Viewing 1-16 of 16

```

<!-- todo: update this. groups list has changed, it's a table now with id,name,location,clouds,hosts -->

In the above example the currently active group is `Demo` as can be seen by the `=>` symbol to the left of the group name. To switch groups simply run:

```
morpheus groups use "San Mateo Xen"
```

This now becomes the active group we would like to provision into. Another thing to know before provisioning is we do have to also specify the cloud we want to provision into . This does require the cloud be in the group that is currently active. To see a list of clouds in the relevant group simpyl run:


```
morpheus clouds list -g "San Mateo Xen"
```

This will scope the clouds command to list only clouds in the group specified.

Morpheus makes it very easy to get started provisioning via the CLI. It provides a list of instance-types that can be provisioned via the `instance-types list` command. Lets get started by provisioning an ubuntu virtual machine.

```
morpheus> instances add

Usage: morpheus instances add TYPE NAME
    -g, --group GROUP                Group
    -c, --cloud CLOUD                Cloud
    -O, --option OPTION              Option
    -N, --no-prompt                  Skip prompts. Use default values for all optional fields.
    -j, --json                       JSON Output
    -d, --dry-run                    Dry Run, print json without making the actual request.
    -r, --remote REMOTE              Remote Appliance
    -U, --url REMOTE                 API Url
    -u, --username USERNAME          Username
    -p, --password PASSWORD          Password
    -T, --token ACCESS_TOKEN         Access Token
    -C, --nocolor                    ANSI
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help

```

```
morpheus> instances add ubuntu MyInstanceName -c "San Mateo Vmware" 

morpheus> instances add ubuntu -c "San Mateo Vmware" dre-test
Layout ['?' for options]: ?
  * Layout [-O layout=] - Select which configuration of the instance type to be provisioned.

Options
===============
 * Docker Ubuntu Container [104]
 * VMware VM [105]
 * Existing Ubuntu [497]


Layout ['?' for options]: VMware VM
Plan ['?' for options]: ?
  * Plan [-O servicePlan=] - Choose the appropriately sized plan for this instance

Options
===============
 * Memory: 512MB Storage: 10GB [10]
 * Memory: 1GB Storage: 10GB [11]
 * Memory: 2GB Storage: 20GB [12]
 * Memory: 4GB Storage: 40GB [13]
 * Memory: 8GB Storage: 80GB [14]
 * Memory: 16GB Storage: 160GB [15]
 * Memory: 24GB Storage: 240GB [16]
 * Memory: 32GB Storage: 320GB [17]


Plan ['?' for options]: 10
Root Volume Label [root]: 
Root Volume Size (GB) [10]: 
Root Datastore ['?' for options]: ?
  * Root Datastore [-O rootVolume.datastoreId=] - Choose a datastore.

Options
===============
 * Auto - Cluster [autoCluster]
 * Auto - Datastore [auto]
 * cluster: labs-ds-cluster - 2.9TB Free [19]
 * store: ds-130-root - 178.5GB Free [5]
 * store: ds-130-vm - 699.0GB Free [6]
 * store: ds-131-root - 191.3GB Free [1]
 * store: ds-131-vm - 798.9GB Free [9]
 * store: ds-132-root - 191.2GB Free [4]
 * store: ds-132-vm - 799.4GB Free [10]
 * store: ds-177-root - 399.4GB Free [3]
 * store: labs-vm - 2.9TB Free [18]
 * store: VeeamBackup_WIN-0JNJSO32KI4 - 5.1GB Free [8]
 * store: VeeamBackup_WIN-QGARB6FA1GQ - 2.7GB Free [17]


Root Datastore ['?' for options]: Auto - Cluster
Add data volume? (yes/no): no
Network ['?' for options]: VM Network
Network Interface Type ['?' for options]: E1000
IP Address: Using DHCP
Add another network interface? (yes/no): no
Public Key (optional) ['?' for options]: 
Resource Pool ['?' for options]: ?
  * Resource Pool [-O config.vmwareResourcePoolId=] - 

Options
===============
 * Resources [resgroup-56]
 * Resources / Brian [resgroup-2301]
 * Resources / Brian / Macbook [resgroup-2302]
 * Resources / David [resgroup-2158]
 * Resources / David / Macbook [resgroup-2160]

Resource Pool ['?' for options]: resgroup-2160
```

As can be seen in the example above, the CLI nicely prompts the user for input on required options for provisioning this particular instance type within this particular cloud. It provides capabilities of adding multiple disks and multiple networks in this scenario. It is also posslbe to skip these prompts and provision everything via one command line syntax by using the `-O optionName=value` syntax:

```
morpheus> instances add ubuntu MyInstanceName -c "San Mateo Vmware"  -O layout=105 -O servicePlan=10 -O rootVolume.datastoreId=autoCluster
```

This will cause morpheus cli to skip prompting for input on these prompts. All inputs have an equivalent `-O` option that can be passed. To see what that option argument is simply enter `?` on the input prompt to get specifics.

Now your VM should be provisioning and status can be checked by simply typing `morpheus instances list`.

## List Arguments

Most of the `list` command types can be queried or paged via the cli. To do this simply look at the help information for the relevant list command

```
morpheus> instances list -h
Usage: morpheus [options]
    -g, --group GROUP                Group Name
    -m, --max MAX                    Max Results
    -o, --offset OFFSET              Offset Results
    -s, --search PHRASE              Search Phrase
    -S, --sort ORDER                 Sort Order
    -D, --desc                       Reverse Sort Order
    -j, --json                       JSON Output
    -r, --remote REMOTE              Remote Appliance
    -U, --url REMOTE                 API Url
    -u, --username USERNAME          Username
    -p, --password PASSWORD          Password
    -T, --token ACCESS_TOKEN         Access Token
    -C, --nocolor                    ANSI
    -V, --debug                      Print extra output for debugging. 
    -h, --help                       Prints this help
```

