This is a list of changes in the most recent versions of the CLI.

All versions of the CLI are tested to be compatible with the matching version of the Morpheus Appliance.

Backwards compatability with older appliances should be preserved in most cases.

## 9.1.2

This version corresponds to the release of the Morpheus API version **9.1.2**.

### Enhancements
* Updated `clusters get` to support cluster `uuid`.

# Fixes
* Fixed Azure Marketplace input to prompt for SKU and Version separately

## 9.1.0

This version corresponds to the release of the Morpheus API version **9.1.0**.

### Enhancements
* New command `distributed-workers` for managing distributed workers.
* New command `affinity-groups` to consolidate affinity group management for both clusters and clouds.
* New command `host-vm-groups ` to for host VM group management.

## 9.0.2

This version corresponds to the release of the Morpheus API version **9.0.2**.

### Enhancements
* New subcommand `hosts create-linked-clone`
* Updated `clusters list-affinity-groups|get-affinity-group|add-affinity-groups|update-affinity-group|remove-affinity-group` to support more options and prompting for configuration
* Updated `instances resize` and `hosts resize` to support options `--storage-controller ARRAY` for configuration storage controllers during resize.

### Fixes
* Fixed `backups add` to prompt for all the plugin specific options during configuration.

## 9.0.1

This version corresponds to the release of the Morpheus API version **9.0.1**.

### Enhancements
* New subcommand `clusters update-version` to upgrade cluster layouts
* New options `--include-tenants` and `--tenant ID` for `networks`
* New option `--heartbeat-target` for `clusters update-datastore` and Heartbeat Target prompt if the type is capable

### Fixes
* Increase timeout for `/api/options` requests and `/api/instances/service-plans` from 30 to 180 seconds.
* Update `instances list` to include LABELS column (inadvertantly removed)
* Update `instances add` to skip the config parameter `hugepages: "off"`

## 9.0.0

This version corresponds to the release of the Morpheus API version **9.0.0**.

### Enhancements
* New command `tokens` for managing API Keys.
* New options `--include-tenants` and `--tenant ID` for `clouds`, `groups`, `instances`, `servers`
* New option `--supports-vm-secure-metadata` for `clusters update` and display the value on `clusters get`

### Fixes
* Fixed `workflows execute` custom options prompting for dependent option types returning an empty list.

## 8.1.2

This version corresponds to the release of the Morpheus API version **8.1.2**.

*There are no changes other than the version being updated to 8.1.2 to match the appliance. This will be the last 8.1 release.*

## 8.1.1.1

### Fixes
* Fixed .gemspec dependency version for `http` to resolve Docker image build.

## 8.1.1

This version corresponds to the release of the Morpheus API version **8.1.1**.

### Enhancements
* New command `systems` for managing systems

### Fixes
* Fixed issue with `image-builder add` not supoprting KVM

## 8.1.0

This version corresponds to the release of the Morpheus API version **8.1.0**.

### Enhancements
* Updated `tenants` to support multitenancy tenants of tenants functionality. Parent Tenant is now an input parameter.
* Updated `roles` to support multitenancy tenants of tenants functionality, parent tenant users can manage the roles of their sub-tenants.
* Updated `roles` to support `--cluster-types` options for managing a role's cluster type access.
* Updated `library-option-lists add|get` support headere options for Inject System Auth Header
* Updated `backups` to display Backup Type and Backup Location

### Fixes
* Fixed problem where executing `morpheus` commands inside of a script being read by stdin where the program would parse all lines after the command as arguments. The previous behavior was to support piped input to the cli, if you still need that behavior you can use `--stdin` like this: `echo 42 | morpheus instances get --stdin`

## 8.0.13

This version corresponds to the release of the Morpheus API version **8.0.13**.

### Fixes
* Fixed issue with `catalog-item-types add` to allow using configs that are not valid JSON. For these types of configs it will be sent a string instead of an object which requires API version 8.0.13.
* Fixed issue with `-O sshHosts="[{\"name\": \"c3-dl360g11-36\", \"ip\": \"10.157.132.27\"}]"` where the resulting payload was invalid for the sshHosts parameter.

## 8.0.12.2

### Fixes
* Fixed issue with some typeahead prompts not accepting entered value.

## 8.0.12.1

### Fixes
* Removed `money` gem dependency to fix Docker image builds.

## 8.0.12

This version corresponds to the release of the Morpheus API version **8.0.12**.

### Enhancements
* New command `migrations` for managing migration plans
* New subcommands `clusters list-types` and `clusters get-type` to view cluster type details
* Updated `instances list` and `hosts list` to support `--parent` option for finding instances servers by parent server (hypervisor) name or id

### Fixes
* Fixed `networks add --allow-ip-override` not being added for some network types

## 8.0.11.1

### Fixes
* Fixed behavior in newer ruby versions such as 3.3.7 where using tab to auto-complete causes odd behavior. Fixes [Issue #41](https://github.com/HewlettPackard/morpheus-cli/issues/41)

## 8.0.11

This version corresponds to the release of the Morpheus API version **8.0.11**.

### Enhancements
* Updated `instances add|resize` to prompt for Storage Profile on HVM volumes.
* Updated `storage-buckets add` to support `--type amazons3` for AWS S3.

### Fixes
* Fixed error seen in new ruby versions such as 3.3.7 where using tab to auto-complete causes an error when no matches are found. Fixes [Issue #40](https://github.com/HewlettPackard/morpheus-cli/issues/40)
* Fixed `hosts maintenance -O host=94` error
* Fixed `clouds add -O type=vmware -N` error

## 8.0.10.1

### Fixes
* Fixed .gemspec dependency version for `tins` to resolve Docker image build.

## 8.0.10

This version corresponds to the release of the Morpheus API version **8.0.10**.

### Enhancements
* New command `storage-volumes resize`.
* Updated `instances add` for baremetal support such as ip address and virtual interface prompting.
* Updated `instances action` for Add Node for baremetal support with Resource Pool prompting.
* Updated `clusters add` for kubernetes and enabling kubevip loadbalancers
* Updated `clusters add` for new options `--default-repo-account Default Repo Account` and `--image-server [on|off]", ['on','off'] Act As Image Server`
* Updated `hosts make-managed` to prompt for Instance Type, Version and Layout
* Updated `process get` to display Message if present

# Fixes
* Fixed `clusters add` formatting of the `sshHosts` parameter to ensure it's an array of objects

## 8.0.9

This version corresponds to the release of the Morpheus API version **8.0.9**.

### Enhancements
* New commands `clouds list-affinity-groups|get-affinity-group|add-affinity-groups|update-affinity-group|remove-affinity-group` for managing cloud affinity groups
* New commands `clusters list-affinity-groups|get-affinity-group|add-affinity-groups|update-affinity-group|remove-affinity-group` for managing cluster affinity groups
* New subcommand `virtual-images download` to download a zip file of virtual image files
* Updated `hosts upgrade-agent` to refresh process until complete

## 8.0.8

This version corresponds to the release of the Morpheus API version **8.0.8**.

### Enhancements
* New subcommand `hosts snapshot` for server level snapshots
* Improved `instances snapshots` to allow filtering and finding a snapshot by name or id

# Fixes
* Fixed `clusters add-worker` building payload with redundant server object

## 8.0.7

This version corresponds to the release of the Morpheus API version **8.0.7**.

### Enhancements
* Updated `license get|test` to display Sockets limit and License Version
* Updated `service-plans get` to display Server Type

## 8.0.6

This version corresponds to the release of the Morpheus API version **8.0.6**.

### Enhancements
* New command `storage-datastores` for managing storage datastores
* New subcommand `datastores add` for adding cloud datastores
* Updated `user-settings clear-access-token|regenerate-access-token` to support new option `--id ID` for clearing and regenerating a specific token by ID.
* Updated `clients add` to support Redirect URI.
* New subcommand `network-floating-ips allocate` for allocating network floating IPs
* Updated `clusters add` to improve Load Balancer input prompting

# Fixes
* Fixed `network-routers add` not prompting for Cluster for the OVS Bridge router type
* Fixed SyntaxError issue seen when using Ruby 3.4+

## 8.0.5

This version corresponds to the release of the Morpheus API version **8.0.5**.

### Enhancements
* New command `backups restore` commands for restoring backup results to a new or existing instance.
* New command `hosts list-devices|assign-device|attach-device|detach-device` for managing host device assignment

### Fixes
* Fixed `hosts maintenance --deleteLocalData` not setting the request parameter correctly
* Fixed `hosts leave-maintenance` displaying the wrong message on success
* Fixed `license get` to display expired licenses as "(expired)" instead of a positive number of days

## 8.0.4.1

### Fixes
* Fixed warnings about keys being duplicated and overwritten

## 8.0.4

This version corresponds to the release of the Morpheus API version **8.0.4**.

### Enhancements
* Updated `license get` to display all installed licenses
* Updated `license install|test` to work with stackable licenses using new options `--add` and `--replace`
* Updated `license uninstall` to support new option `--key KEY` for uninstalling a specific license key
* Updated `hosts maintenance` to support new options `--force`,`--deleteEmptyDir`, `--deleteLocalData`
--deleteEmptyDir

### Fixes
* Fixed `clusters add` not prompting for Resource Pool and Security Groups for MKS
* Fixed `clusters add --workflow` option using the wrong parameter name in the payload
* Fixed `networks add` not prompting for Network Domain for custom network types.

## 8.0.3

This version corresponds to the release of the Morpheus API version **8.0.3**.

### Enhancements
* Updated `instances snapshot` to refresh process until complete and then show snapshot details

## 8.0.2

This version corresponds to the release of the Morpheus API version **8.0.2**.

### Enhancements
* Updated `instances add` and `instances resize` volume configuration to prompt for Storage Controller Mount Point for `controllerMountPoint` parameter
* Updated `virtual-images convert` to prompt for options
* Updated `clusters update` to support new option `--useAgent on|off` for relaying Kubernetes communication through the agent
* Updated `clusters add-datastore|remove-datastore` to handle asynchronous API behavior

### Fixes
* Fixed interactive login prompting for fommands run with `--dry-run` while not logged in
* Fixed `instances add` and `instances resize` volume configuration Datastore options not containing all the available options. Now it always loads them `/api/data-stores`
* Fixed `library-cluster-layouts get` error. Using id worked but name or code caused an error
* Fixed `--select` so that it renders pretty json when used with `-j` eg. `instances get 42 --select volumes -j`
* Fixed `clusters add` for kubernetes on KVM causing an error trying to prompt for Resource Pool
* Fixed `history [search]` not showing the most recent commands when a search query is used

## 8.0.1

This version corresponds to the release of the Morpheus API version **8.0.1**.

### Enhancements
* New subcommand `virtual-images convert` for converting virtual image formats

### Fixes
* Fixed `clouds add` prompting for credentials for standard cloud type.

## 8.0.0

This version corresponds to the release of the Morpheus API version **8.0.0**.

### Enhancements
* New subcommands `clusters add-datastore|remove-datastore|get-container` for managing cluster datastores
* New command `library-operating-systems` for managing library operating systems
* New subcommands `processes retry|cancel` for retrying and cancelling processes
* Updated `clusters update` to support new option `--autoRecoverPowerState [on|off]` and `clusters get` to display Auto Power On VMs
* Updated `backups` with better support of the different backup job types
* Updated `setup` to support new option `--license` and prompt for a License Key before the setup request
* Updated `license get` to display new license settings for socket limit and task types
* Updated `virtual-images add` to prompt for upload type file or url and prompt for URL/Path to set `url` and if url is used then create virtual image and file in one request instead of making the subsequent call to upload the file.
* Updated `hosts update` to support new option `--ssh-key-pair` to set SSH Key

### Fixes
* Fixed `instances resize` including extra interfaces for multi server instances and creating duplicates. It no longer includes networkInterfaces in the payload by default since the API no longer requires it. There is a new option `--include-network-interfaces` to include the current network interfaces in the payload which may be used for older appliances or for help building a payload to add/edit interfaces.

## 7.0.7

This version corresponds to the release of the Morpheus API version **7.0.7**.

### Enhancements
* MVM Cluster type support

## 7.0.6

This version corresponds to the release of the Morpheus API version **7.0.6**.

### Enhancements
* New command `servers maintenance|leave-maintenance` command for managing MVM host maintenance mode
* New command `servers maintenance` commands for managing MVM virtual machine server placement

### Fixes
* Fixed `provisioning-licenses` displaying Description twice
* Fixed `instances add` payload to include `ipMode=static` when `ipAddress` is passed.
* Fixed `clusters add` payload to use `servicePlanOptions` instead of `plan.options` for custom plan options.

## 7.0.4.1-3

### Fixes
* Fixed gem install dependency issue with public_suffix

## 7.0.4

This version corresponds to the release of the Morpheus API version **7.0.4**.

### Enhancements
* Updated `network-servers` to prompt for visibility and tenants
* Updated `execution-request execute` to support new option `--send-keys`

### Fixes
* Fixed several unit tests

## 7.0.3.1-3

### Fixes
* Fixed gem install dependency issue with ffi

## 7.0.3

This version corresponds to the release of the Morpheus API version **7.0.3**.

### Fixes
* Fixed issue with `network-routers firewall-rule [router] [rule] --dry-run`

## 7.0.2.1

### Fixes
* Fixed `man` error

## 7.0.2

This version corresponds to the release of the Morpheus API version **7.0.2**.

### Enhancements
* New command `email-templates` for managing email templates.
* Updated `budgets` to support Forecast Model

### Fixes
* Fixed issue with `clusters add` and the resource pool option type loading
* Fixed issue with `--curl` when the payload is a file and not 'application/json'


## 7.0.1

This version corresponds to the release of the Morpheus API version **7.0.1**.

### Enhancements
* Updated `license get` to show License Usage for new standard limits.

## 7.0.0

This version corresponds to the release of the Morpheus API version **7.0.0**.

### Enhancements
* Updated `license get` to show License Usage containing bar graph for each limit and support new standard license limit type.

### Fixes
* Fix `catalog-item-types update-logo` not updating the logo

## 6.3.4

This version corresponds to the release of the Morpheus API version **6.3.4**.

### Enhancements
* Updated `clouds` to support viewing and setting Labels
* Updated `groups` to support viewing and setting Labels
* Updated `groups list|get` to display the same information as the UI, including counts for Instances, Hosts, VMs

### Fixes
* Fix bug that prevented more than 1024 characters from being entered as a prompt input, for example on `license install` 'License Key:' prompt
* Fix `setup` license install printing deprecation warning about 'license apply' command
* Fix `networks list` showing inactive subnets as active

## 6.3.3

This version corresponds to the release of the Morpheus API version **6.3.3**.

### Fixes
* Removed command `dashboard`.

## 6.3.2

This version corresponds to the release of the Morpheus API version **6.3.2**.

### Enhancements
* Updated `resource-folders update` to support `--default-folder on` and `-image-target on`

### Fixes
* Fix prompting for options that have type=hidden and use an optionSource
* Fix prompting for options that use the `requireOnCode` flag to determine if they are required
* Fix `resource-folders get` always showing Default: No
* Fix `catalog add` making an extra and unneccesary api request to /api/catalog-item-types

## 6.3.1

This version corresponds to the release of the Morpheus API version **6.3.1**.

### Enhancements

* New command `library-cluster-packages` for managing cluster packages.
* New command `library-forms` for managing option forms and their inputs.
* Renamed `self-service` to `catalog-item-types`. The old command still exists, though it will be deprecated in the future.  Please update your scripts to use `catalog-item-types`.
* Updated `catalog-item-types` to support forms.
* Updated `catalog` to support types that use forms. The CLI only supports prompting for the Basic input types, but support for all of the Advanced and Provisioning input types will be added soon.

### Fixes
* Fixed `certificates add --type nsxtCertificate` issue with the integration options not being provided for the Service prompt. 

## 6.3.0

This version corresponds to the release of the Morpheus API version **6.3.0**.

### Enhancements
* Updated `roles` to support Landing Url field named `landingUrl`

### Fixes
* Fixed `policies get-type` to allow the policy type name or id to be specified instead of requiring id

## 6.2.3

This version corresponds to the release of the Morpheus API version **6.2.3** and **6.0.8**.

### Enhancements
* New command `network-servers` for managing Network Server integrations (NSX, etc).
* New subcommand `clusters refresh`
* New subcommand `clouds type` to view details about a specific cloud type
* Updated `clouds get` to display Last Sync and Sync Duration

## 6.2.2

This version corresponds to the release of the Morpheus API version **6.2.2**.

### Enhancements
* Updated `catalog-item-type get` command to display instanceSpec as config in JSON format.

### Fixes
* Removed `plugins check-updates` which is not yet implemented.

## 6.2.1.1

### Fixes
* Fixed `service-catalog add-order` error due to JSON request body not being built correctly.

## 6.2.1

This version corresponds to the release of the Morpheus API version **6.2.1** and **6.0.6**.

### Enhancements
* Remove deprecated New Relic settings from `monitor-settings` command.

### Fixes
* Fixed `roles update-catalog-item-type-access|update-report-type-access|update-vdi-pool-access|update-task-access|update-workflow-access` resulting in a 'Not Found' error for resources with access set to *default*.
* Fixed `monitor-settings update` resulting in *Specify at least one option to update.* error. This impacted several other commands as well.

## 6.2.0

This version corresponds to the release of the Morpheus API version **6.2.0** and **6.0.5**.

### Enhancements
* New command `backups` for managing backups.
* Updated `instances` and `apps` to use new `displayName` property returned by the API.
* Updated `instances run-workflow` to support new option `--phase PHASE`, and also `servers run-workflow`.

## 6.1.2

This version corresponds to the release of the Morpheus API version **6.1.2**.

### Enhancements
* Updated `instances add-schedule` to prompt for timezone
* Remove deprecated command `doc`

### Fixes
* Fixed `load-balancer-pools update` error.

## 6.1.1

This version corresponds to the release of the Morpheus API version **6.1.1**.

### Enhancements
* New command `load-balancer-pool-nodes` for managing load balancer pool nodes.
* Updated `roles get|list-permissions` to hide all resources with access set to `default`. There is a new option called `--include-default-access` to show all resource permissions, including default access.

### Fixes
* Fixed `cypher` so that item key is now now url encoded. This issue would occur when then item key contained a space or other special character.
* Fixed `instances add` and `networks add` network prompts not being scoped to the selected resource pool.


## 6.1.0

This version corresponds to the release of the Morpheus API version **6.1.0**.

### Enhancements
* Updated `service-catalog add` to support new option `--payloads PATH`, providing a way to many many api requests with one command, one for each file matching the PATH pattern or directory.
* Deprecated option `payload-dir`. The old options will still work for now, but are hidden.

## 6.0.2

This version corresponds to the release of the Morpheus API version **6.0.2**.

### Enhancements
* New subcommand `network-services refresh`
* Updated `service-plans` to support new options `--min|max-sockets` for Min/Max Sockets and `--min|max-cores-per-socket` for Min/Max core sper socket

### Fixes
* Fixed `instances add` issue with Resource Pool input always requiring a `pool-` prefix.
* Fixed `curl -XPOST --data` option not including the passed JSON data in the request.

## 6.0.1

This version corresponds to the release of the Morpheus API version **6.0.1**.

### Enhancements
* Updated command `tasks execute` and `workflows execute` to support the new Instance Label and Server Label options. They also will now prompt for the context and target if --instances or --hosts are not passed
* Updated command `jobs execute` to support new Instance Label and Server Label options
* Lowered the default refresh interval from 10 to 5 seconds for commands `jobs execute`, `tasks execute`, `workflows execute`, `apps apply`, `instances apply`
* Updated `catalog` to support Quantity
* Updated `service-plans` options `--min-storage` and `--max-storage` label to 'Total Storage' and to always be in GB

### Fixes
* Fixed `process` and `jobs` table wrapping due to output and error values containing newlines.
* Fixed `instances add` requiring Resource Pool selection when provision type does not require it.

## 6.0.0

This version corresponds to the release of the Morpheus API version **6.0.0**.

### Enhancements
* New command `resource-pool-groups` for managing resource pool groups
* New command `key-pairs generate` for generating key pairs
* New command `network-floating-ips` for managing floating ips
* New commands `containers attach-floating-ip|detach-floating-ip` for container floating ip management
* Updated `clusters add` to prompt for Floating IP
* Updated `apps remove`, `instances remove`, and `catalog remove` to support option `--release-ips [on|off]`. This replaces `--releaseEIPs`, which still exists as a hidden option. The CLI still sends both API parameters to accomadate new and older versions of the API.
* Updated `appliance-settings get|set` for new setting Stats Retainment Period
* Updated `catalog` and `self-service` for better support of the workflow item type.

### Fixes
* Fixed `roles update-global-*-access` commands to allow access value `custom`, which is still needed with API versions before 5.5.2.
* Fixed `apps get` error seen with apps containing multiple tiers
* Fixed `tasks execute` and `workflows execute` not supporting the `--quiet` option to supress output