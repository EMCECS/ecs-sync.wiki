Ecs-sync can also be installed as a service on Windows.  Since it is Java-based, it will technically run on any platform that offers a JVM.  However, installing dependencies and setting up a service is a different process, and not easily automated.

# Prerequisites
To install ecs-sync on Windows, you will need the following software:
* [Java 8](https://java.com/en/download/): required to run ecs-sync
* [MariaDB](https://downloads.mariadb.org/): required for ecs-sync's status database (see [note](#mariadb-installation))
* [YAJSW](https://sourceforge.net/projects/yajsw): required to run ecs-sync as a service on Windows

Be sure to choose the appropriate bit-level of the above software for your version of Windows (32-bit vs 64-bit).

## MariaDB Installation
During the MariaDB installation, be sure to enable UTF-8 support in the Wizard:  

<img alt="Enable UTF-8 Support" src="https://130753149435015067.public.ecstestdrive.com/images/MariaDB-install-1.png" border="1" />

After MariaDB is installed, you may want to lock it down by changing the service so it cannot be accessed from the network.  You can do this by modifying the `my.ini` file.  First, open the file from the MariaDB folder in the start menu:  

![Locate my.ini in Start Menu](https://130753149435015067.public.ecstestdrive.com/images/MariaDB-install-2.png)

Then add the following line:

![Add bind-address Line](https://130753149435015067.public.ecstestdrive.com/images/MariaDB-install-3.png)

Save and close the file.  After that you will have to restart the MariaDB service.  [Open the Services console](http://www.thewindowsclub.com/open-windows-services), then locate the MySQL service, right-click and click "restart".

# Installation

1. Download ecs-sync packages
1. TBD

## 1. Download ecs-sync packages

First, download the software packages from the [release page](https://github.com/EMCECS/ecs-sync/releases).

TBD...