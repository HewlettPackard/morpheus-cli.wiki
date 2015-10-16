The CLI provides several convenience commands for managing your instances. This subsection of the CLI is still being built out but some useful ones are already up and ready to go.


## Listing Instances

```bash
$ morpheus instances list

Morpheus Instances
==================

=  Bertram Labs Marketing DB (MySQL) - running
=  Labs East Rundeck DB (MySQL) - running
=  Mongo Test (Mongo) - running
=  Mongo Test 2 (Mongo) - running
=  Morpheus Marketing - Development SQL (MySQL) - running
=  Morpheus Marketing - Tomcat (Tomcat) - running
=  Morpheus Marketing DB - Staging (MySQL) - running
=  V1 - Elastic Search (Elastic Search) - running
=  V1 - Mongo (Mongo) - running
=  V1 - MySQL (MySQL) - running
=  V1 - Redis (Redis) - running
```

Simply calling the list command will output a list of instances your account has access to. You can see it not only displays the name of the instance but also the instance type as well as running state (aka status).

## Working with a specific Instance

There are several commands pertaining to specific instances. For example it is very easy to stop,start, and restart a running instance. To do so you can execute one of the following commands:

```bash
$ morpheus instances stop "My Instance Name"
$ morpheus instances start "My Instance Name"
$ morpheus instances restart "My Instance Name"
```

You can also fetch the current usage statistics from the perspective of memory and storage from an instance:

```bash
$ morpheus instances stats "V1 - Redis"

V1 - Redis (Redis)
==================

Memory: 	134.28 MiB / 512.00 MiB
Storage: 	99.77 MiB / 1.95 GiB
```

### Environment Variables

The CLI provides several useful commands for managing the environment variables applied to the running instance. To list the known environment variables simply execute:

```bash
$ morpheus instances envs "Spud Marketing"
```

You can assign environment variables as well with the `setenv` command

```bash
$ morpheus instances setenv INSTANCE NAME VALUE [-e]
```

The `-e` argument allows you to mark an environment variable as exportable. Exportable means that if this instance were to be added to an App, all other instances in that app would automatic get this environment variable.

To delete an environment variable simply use the `delenv` command:

```bash
$ morpheus instances delenv INSTANCE NAME
```

**NOTE**: Containers must be restarted for new environment variables to be applied. Be sure to run a restart of the instance after you are done manipulating the environment.

## Creating Instances

The CLI makes it very easy to add new instances into the environment. There are still features being added here for container specific configuration but most of this is operational. The first step is to ensure an active Server group is selected within your cli. To do so simply execute `morpheus groups list` then select a group using `morpheus groups use "My group name"`.