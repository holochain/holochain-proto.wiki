
# hcdev: holochain developer app reference

The hcdev application provides developers a convenient command line interface to running tests and serving chains while in development.  

## hc --help
To get help from the command line, type ```$ hc --help```

You'll see this response:
```
NAME:
   hcdev - holochain dev command line tool

USAGE:
   hcdev [global options] command [command options] [arguments...]

VERSION:
   0.0.0 (holochain 12)

COMMANDS:
     test, t        run chain's unit or scenario tests
     web, serve, w  serve a chain to the web on localhost:<port> (defaults to 4141)
     help, h        Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --debug           debugging output
   --execpath value  path to holochain dev execution directory (default: ~/.holochaindev)
   --path value      path to chain source definition directory (default: current working dir)
   --help, -h        show help
   --version, -v     print the version
```
You can also get help on any of the sub-commands by calling hc help structured like this: ```hc <command> help```

## hc test
This command runs the stand-alone tests in the `test` subdirectory for holochain in the current working directory.

``` hc test ```

## hc web [port]
Launch UI services via web socket to exposed application functions. By default, the browser services are available via http://localhost:4141.
