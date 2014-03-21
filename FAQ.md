#### Can MDK remember my Jira password?

Yes, you will need the python package `keyring`.

Using Ubuntu/Debian:

    sudo apt-get install python-keyring

Using MacOS:

    sudo easy_install pip
    sudo pip install keyring

#### How to checkout a branch from a tracker issue?

    mdk pull --no-merge MDL-12345

#### Behat is not working any more!

It might have happened because your Firefox was automatically updated, which often means that the version of Selenium that MDK cached is outdated. Run the following command to force the download of the latest version of Selenium.

    mdk behat --selenium-download

#### How to upgrade all the instances, except one

Add a file called `.noupgrade` in the wwwroot of your Moodle instance. Now, when running `mdk upgrade --all` this instance will be skipped.