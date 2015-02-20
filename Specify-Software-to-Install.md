By default, an entire full stack of software is installed in the VM. This will usually take quite some time to complete since many of the packages are compiled from the source code. If you do not need the entire stack installed but only a select few, it is possible to do just that.

### Custom Software Stack
1. Create a `.install` file in the root of the repository.
2. Add each software you wish installed on its own line.
3. Continue to use the VM provision tool as usual.

Note: You will specify the tag of each software on the each line. This can be found at https://github.com/oohnoitz/dev-vm/blob/master/.provision/playbooks/development.yml.