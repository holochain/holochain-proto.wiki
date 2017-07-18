The Holochain command-line tool suite consists of these commands:

- [hcadmin](hcadmin-Command) for administering your installed holochain applications
- [hcd](hcd-Command) for running and serving a holochain application
- [hcdev](hcdev-Command) for developing and testing holochain applications

These commands are all written in go, however currently the `hcdev` command relies on some bash scripts that live in holochain `bin` directory.  We plan on migrating this all into go so that they will also work on Windows environments.