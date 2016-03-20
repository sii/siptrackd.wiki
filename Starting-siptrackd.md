# Starting siptrackd

Run `siptrackd --help` for more info.

Minimum number of arguments.

`siptrackd -s storage_local.cfg -b stmysql --searcher whoosh --searcher-args /tmp/st-whoosh -l -`

# Storage configuration

See the example in the repo. 

    [mysql]
    hostname=localhost
    username=root
    password=secret password
    dbname=siptrackd
    
    [sqlite]
    filename=/tmp/siptrackd.db

You must create the DB, tables will be created at first start.