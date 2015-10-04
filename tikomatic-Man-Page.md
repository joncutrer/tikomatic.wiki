Tikomatic
=========

###Available Commands

    export                 Export configuration of remote device
    help                   Displays help for a command
    license                Display Software License
    list                   Lists commands
    update                 Updates tikomatic to the latest version
    user                   Create/Read/Update/Delete users
    ip
    ip:address             Work with /ip address(es)
    ip:fw:address-list     Work with /ip firewall address-list lists
    ip:fw:connection       Print active firewall connections
    sys
    sys:cpuload            Get CPU load of remote device
    sys:history            Print configuration change history
    sys:reboot             Reboot Router
    sys:res                Get System/Resource info
    sys:uptime             Get device uptime
    sys:version            Get RouterOS software version
    user
    user:active            Get list of active users
    user:group             Create/Read/Update/Delete user groups
    user:ssh-keys          Get list of user ssh keys
    user:ssh-keys:private  Get list of user private ssh keys


export
------

* Description: Export configuration of remote device
* Usage:

  * `export [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Export configuration of remote device

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

help
----

* Description: Displays help for a command
* Usage:

  * `help [--format FORMAT] [--raw] [--] [<command_name>]`

The <info>help</info> command displays help for a given command:

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar help list</info>

You can also output the help in other formats by using the <comment>--format</comment> option:

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar help --format=xml list</info>

To display the list of available commands, please use the <info>list</info> command.

### Arguments:

**command_name:**

* Name: command_name
* Is required: no
* Is array: no
* Description: The command name
* Default: `'help'`

### Options:

**format:**

* Name: `--format`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: The output format (txt, xml, json, or md)
* Default: `'txt'`

**raw:**

* Name: `--raw`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output raw command help
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

license
-------

* Description: Display Software License
* Usage:

  * `license`

Display Software License

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

list
----

* Description: Lists commands
* Usage:

  * `list [--raw] [--format FORMAT] [--] [<namespace>]`

The <info>list</info> command lists all commands:

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar list</info>

You can also display the commands for a specific namespace:

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar list test</info>

You can also output the information in other formats by using the <comment>--format</comment> option:

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar list --format=xml</info>

It's also possible to get raw list of commands (useful for embedding command runner):

  <info>php C:\dev\projects\tikomatic\build\\tikomatic.phar list --raw</info>

### Arguments:

**namespace:**

* Name: namespace
* Is required: no
* Is array: no
* Description: The namespace name
* Default: `NULL`

### Options:

**raw:**

* Name: `--raw`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output raw command list
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: The output format (txt, xml, json, or md)
* Default: `'txt'`

update
------

* Description: Updates tikomatic to the latest version
* Usage:

  * `update`

Updates tikomatic to the latest version

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

user
----

* Description: Create/Read/Update/Delete users
* Usage:

  * `user [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Create/Read/Update/Delete users

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

ip:address
----------

* Description: Work with /ip address(es)
* Usage:

  * `ip:address [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT] [--] [<action>]...`

Work with /ip address(es)

### Arguments:

**action:**

* Name: action
* Is required: no
* Is array: yes
* Description: enable | disable | add | remove
* Default: `array ()`

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

ip:fw:address-list
------------------

* Description: Work with /ip firewall address-list lists
* Usage:

  * `ip:fw:address-list [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Work with /ip firewall address-list lists

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

ip:fw:connection
----------------

* Description: Print active firewall connections
* Usage:

  * `ip:fw:connection [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Print active firewall connections

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:cpuload
-----------

* Description: Get CPU load of remote device
* Usage:

  * `sys:cpuload [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get CPU load of remote device

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:history
-----------

* Description: Print configuration change history
* Usage:

  * `sys:history [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Print configuration change history

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:reboot
----------

* Description: Reboot Router
* Usage:

  * `sys:reboot [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT] [--] [<action>]...`

Reboot Router

### Arguments:

**action:**

* Name: action
* Is required: no
* Is array: yes
* Description: now | in <time> | status | cancel
* Default: `array ()`

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:res
-------

* Description: Get System/Resource info
* Usage:

  * `sys:res [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get System/Resource info

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:uptime
----------

* Description: Get device uptime
* Usage:

  * `sys:uptime [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get device uptime

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

sys:version
-----------

* Description: Get RouterOS software version
* Usage:

  * `sys:version [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get RouterOS software version

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

user:active
-----------

* Description: Get list of active users
* Usage:

  * `user:active [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get list of active users

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

user:group
----------

* Description: Create/Read/Update/Delete user groups
* Usage:

  * `user:group [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Create/Read/Update/Delete user groups

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

user:ssh-keys
-------------

* Description: Get list of user ssh keys
* Usage:

  * `user:ssh-keys [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get list of user ssh keys

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`

user:ssh-keys:private
---------------------

* Description: Get list of user private ssh keys
* Usage:

  * `user:ssh-keys:private [-c|--conf CONF] [--host HOST] [-u|--username [USERNAME]] [-p|--password [PASSWORD]] [-P|--port [PORT]] [-s|--ssl] [-f|--format FORMAT]`

Get list of user private ssh keys

### Options:

**conf:**

* Name: `--conf`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Path to ini file containing host,username,password
* Default: `NULL`

**host:**

* Name: `--host`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Hostname or IP Address
* Default: `NULL`

**username:**

* Name: `--username`
* Shortcut: `-u`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login username
* Default: `NULL`

**password:**

* Name: `--password`
* Shortcut: `-p`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Login password
* Default: `NULL`

**port:**

* Name: `--port`
* Shortcut: `-P`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Port providing RouterOS API
* Default: `8728`

**ssl:**

* Name: `--ssl`
* Shortcut: `-s`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Connect to API using SSL/TLS
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: `-f`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Output Format (*table,xml,json,csv,tsv)
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question
* Default: `false`