autotools

    ./configure --prefix=${HOME}
    make
    make install

python

    pip install --user ${PROGRAM}
    #  or
    ./setup.py install --user

npm (nodejs)

[http://stackoverflow.com/a/13021677](http://stackoverflow.com/a/13021677)

Ruby

    gem install --user-install ${PROGRAM}