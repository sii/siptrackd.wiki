# Requirements on RedHat

    $ sudo yum install openldap-devel mariadb-devel mariadb

# Install in virtualenv

    $ virtualenv ~/.venv/siptrackd
    $ . ~/.venv/siptrackd/bin/activate
    $ pip install -r requirements.txt
    $ python setup.py install