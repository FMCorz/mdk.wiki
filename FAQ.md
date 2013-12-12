#### Can MDK remember my Jira password?

Yes, you will need the python package `keyring`.

Using Ubuntu/Debian:

    sudo apt-get install python-keyring

Using MacOS:

    sudo easy_install pip
    sudo pip install keyring

#### How to checkout a branch from a tracker issue?

    mdk pull --no-merge MDL-12345