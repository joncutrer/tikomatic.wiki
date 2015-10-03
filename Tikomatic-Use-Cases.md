Tikomatic command line usage examples and recipes.  For all the examples below we assume the target router is 192.168.1.1.

### Command line usage help, list available commands
    tikomatic list

### Specify host/username/password with long options
    tikomatic [command] --host 192.168.1.1 --username=admin --password=password

### Specify host/username/password with short options
    tikomatic [command] --host 192.168.1.1 --uadmin --ppassword

### Read host/username/password from an ini file
    tikomatic [command] -c host.ini

    Contents of host.ini
    ----------------------
    host=192.168.1.1
    username=admin
    password=password
    ----------------------

The remainder of the examples on this page will use the -c method of specifying host/user/pass.

### Get router uptime
    tikomatic sys:uptime --host 192.168.1.1 --username=admin --password=password

### Get system resources info
    tikomatic sys:res -c host.ini

### Reboot router
    tikomatic sys:reboot --host 192.168.1.1 --username=admin --password=password