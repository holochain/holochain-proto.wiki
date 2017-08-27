# hcadmin: holochain administration tool reference

The hcadmin command provides command line interface to running and managing holochain applications.

## hcadmin --help
To get help from the command line, type ```$ hcdev --help```

You'll see this response:
```
NAME:
   hcadmin - holochain administration tool

USAGE:
   hcadmin [global options] command [command options] [arguments...]

VERSION:
   0.0.2 (holochain 15)

COMMANDS:
     init, i    setup the holochain service
     dump, d    display a text dump of chain and/or dht data
     join, j    joins a holochain by copying an instance from a source and generating genesis blocks
     bridge, b  allows to-chain to make calls to functions in from-chain
     status, s  display information about installed chains
     help, h    Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --debug        debugging output
   --path value   path to holochain directory (default: ~/.holochain)
   --verbose, -V  verbose output
   --help, -h     show help
   --version, -v  print the version
```

## hcadmin init

```hcadmin init <agent-id-string>```

This command initializes the holochain environment, and must be run before you install or run chains.    You must provide a unique agent identification, usually and e-mail, as an argument to this command.

This command initializes the system with a default identity and generates default public/private keys for interacting with other networked peers. You provide a single string of identifying information which will be provided to the application as your `agent_name`. This is often an email address.  

This command creates a `~/.holochain` directory (by default, which you can override with the `--path` flag) where all your holochain data will be stored.

## hcadmin join

```hcadmin join <path-to-holochain-source> <chain-name>```

Use this command to join an existing holochain. Note: this function will be replaced by the holochain package manager still in development.

## hcadmin bridge

```hcadmin bridge <from-chain-name> <to-chain-name> [--bridgeFromAppData <data>] [--bridgeToAppData <data>]```

Bridging allows the *from* chain to make calls to the *to* chain if they were designed to do so.  For example our holochat application can be bridged to our *dpki* app for identity management.

## hcadmin status
To see what holochains are installed on your system, just type ```hcadmin status```. You'll get a result showing each chain name and the the ID/hash of the DNA of the chain.

For example, results should look something like this:
```
installed holochains:
     escrow QmT6cuoNgGUxWwa9bHsKeyhEW2VmJPWc1DgKfVU6ehjkjE 
     flack Qm9yPX4cX3hA9DNkx6kNjdKRmPLdDZeJrPcWChpLv6X7PG
```

You can also get more detailed information on the status of a particular chain with:
```hcadmin status <chain-name>```

## hcadmin dump
Dumps the contents of a holochain's chain or dht.  You can dump the chain data with:

```hcadmin dump <chain-name> --chain```

and the DHT data with:

```hcdev dump <chain-name> --dht```
