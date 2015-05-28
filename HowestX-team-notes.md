# Links en resources

## Devstack

* [edX Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) op de edx-configuration wiki
* [Developing on the edX Developer Stack](https://github.com/edx/edx-platform/wiki/Developing-on-the-edX-Developer-Stack) op de edx-platform wiki
* [Running the Open edX Developer Stack](http://edx-installing-configuring-and-running.readthedocs.org/en/latest/devstack/run_devstack.html) op ReadTheDocs

## Theming

* [Stanford theming](https://github.com/edx/edx-platform/wiki/Stanford-Theming) op de edx-platform wiki
* [Custom Theming](https://github.com/edx/edx-platform/wiki/Custom-Theming) op de edx-platform wiki

## Architecture

* [Open edX architecture](https://open.edx.org/contributing-to-edx/architecture)

## LDAP

* [Python LDAP authentication with Microsoft Active Directory](http://thomastoye.be/2015/ldap-with-python-and-ad/), fantastische post :)

# Theme installeren

    $ cd themes # themes directory, doe dit op de gemounte NFS shares vanaf je eigen computer
    $ git clone git@github.com:HowestX/howestx-theme.git # clone https://github.com/HowestX/howestx-theme
    $ cd howestx-theme
    $ npm install -g grunt-cli bower # moet je maar een keer uitvoeren, maak dat node installed is
    $ npm install # uitvoeren wanneer dependencies zijn gewijzigd (komt weinig voor) of wanneer je opnieuw clonet
    $ bower install # uitvoeren wanneer dependencies zijn gewijzigd (komt weinig voor) of wanneer je opnieuw clonet
    $ grunt # belangrijkste in de workflow, dit zal continu builden wanneer er files gewijzigd zijn
    $ grunt test # om te linten en code style te checken
    $ grunt build # one-time build, meestal wil je gewoon grunt omdat dat continu zal watchen
