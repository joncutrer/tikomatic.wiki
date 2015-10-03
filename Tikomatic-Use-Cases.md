Tikomatic command line usage examples and recipes.  For all the examples below we assume the target router is 192.168.1.1.

##### Command line usage help, list available commands
    tikomatic list

##### Specify host/username/password with long options
    tikomatic [command] --host 192.168.1.1 --username=admin --password=password

##### Specify host/username/password with short options
    tikomatic [command] --host 192.168.1.1 --uadmin --ppassword

##### Read host/username/password from an ini file
    tikomatic [command] -c host.ini

    Contents of host.ini
    ----------------------
    host=192.168.1.1
    username=admin
    password=password
    ----------------------

The remainder of the examples on this page will use the -c method of specifying host/user/pass.

##### Get system resources info
    tikomatic sys:res -c host.ini

##### Get router uptime
    tikomatic sys:res:uptime -c host.ini

    Output:
    23h48m53s

##### Reboot router
    tikomatic sys:reboot -c host.ini

    Output:
    Confirm Reboot?Y
    Rebooting...

##### Reboot router (no prompt)
    tikomatic sys:reboot now -c host.ini

    Output:
    Rebooting...

##### Reboot router in 10 minutes
    tikomatic sys:reboot in 10 -c host.ini

    Output:
    Reboot scheduled

##### Get status of pending reboot
    tikomatic sys:reboot status -c host.ini

    Output:
    Router will reboot in 3 minutes

##### Cancel pending reboot
    tikomatic sys:reboot cancel -c host.ini

    Output:
    Reboot canceled

##### Print list of active users
    tikomatic user:active -c ../host.ini

    Output:
    +----+----------------------+-------+---------------+--------+-------+--------+
    | id | when                 | name  | address       | via    | group | radius |
    +----+----------------------+-------+---------------+--------+-------+--------+
    | *1 | oct/03/2015 04:36:37 | admin | 192.168.1.107 | winbox | full  | false  |
    | *2 | oct/03/2015 04:36:37 | admin | 192.168.1.107 | telnet | full  | false  |
    | *D | oct/03/2015 05:44:36 | admin | 192.168.1.107 | api    | full  | false  |
    +----+----------------------+-------+---------------+--------+-------+--------+

##### Print list of IP Addresses
    tikomatic ip:address -c ../host.ini
    +-----+------------------+-------------+-----------+------------------+---------+---------+----------+
    | .id | address          | network     | interface | actual-interface | invalid | dynamic | disabled |
    +-----+------------------+-------------+-----------+------------------+---------+---------+----------+
    | *1  | 192.168.1.99/24  | 192.168.1.0 | ether1    | ether1           | false   | false   | false    |
    | *2  | 192.168.1.112/24 | 192.168.1.0 | ether1    | ether1           | false   | true    | false    |
    +-----+------------------+-------------+-----------+------------------+---------+---------+----------+