The ecs-sync distribution comes with scripts to aid in configuring a Linux VM to run ecs-sync (and optionally the UI) as a service.  In 3.0, this will be the standard configuration for all methods of running the tool (CLI, XML or Web UI).  In 2.1, it is not required, but it is how [the OVA](http://130753149435015067.public.ecstestdrive.com/share/ECS-Sync-3.2.7.ova) is configured by default.  Here is a rough diagram of the service architecture.

![ecs-sync 2.1 UI architecture](http://130753149435015067.public.ecstestdrive.com/images/ecs-sync-2.1-ui-arch.png)

As you can see, the 2.1 UI was designed to support a single use-case of syncing Filesystem directories to ECS buckets.  In 3.0, just about all storage plugins and filters will be supported as well.  The goal for 3.0 is to allow any type of configuration to be submitted via CLI, XML or Web UI using essentially the same structure.

The installation scripts will install a number of dependencies, including Sqlite, MariaDB (OSS mySQL), Java, some standard analysis tools, etc.  The procedure for preparing a VM and running these scripts is outlined below.

1. Create a 64-bit Linux VM (CentOS or RHEL 6.4+ is supported).
    - Ideally, the VM should have at least 8 vCores and 16GB memory, but the biggest requirement is to maximize the network pipe to both the source and the target.
    - Our internal OVA uses CentOS 7 minimal.
1. Upload the ecs-sync distribution zip and UI jar file to the VM.
    - Get these files from the latest release page [here](https://github.com/EMCECS/ecs-sync/releases).
    - Unzip the distribution zip (after which you can delete the zip file), then move the UI jar into the folder that was created (next to the ecs-sync jar).
1. Update installed packages to latest version: `sudo yum update`
1. Run the OS configuration script.
    - NOTE: RHEL & CentOS 6.x require manual execution of some tasks in this script.  If you are installing on an older OS that does not support systemd, use the corresponding sysV commands instead.
    - As root, change CWD to the distribution folder and run `ova/configure-centos.sh`.
    - At some point, you will be guided through the `mysql_secure_installation` script.  There is no root password by default; you should set one.
    - Remember your mySQL root password so that you can enter it when prompted later.
1. Run the ecs-sync install script.
    - This will install the ecs-sync and ecs-sync-ui services.  If you are running 2.1 in CLI-only, you can skip this step.
    - As root, from within the distribution folder, run `ova/install.sh`.
1. If you are performing any CAS migrations, install the [CAS SDK](https://developer-content.emc.com/downloads/centera/download.htm).
1. If you are writing to a filesystem (NFS, SMB, etc.), install [iozone](http://www.iozone.org/) to test write performance.
    - You should build an RPM from the SRPM, since there is no published package available for RedHat.
1. If you are writing to ECS via S3, install [bucket-perf](http://130753149435015067.public.ecstestdrive.com/share/bucket-perf-3.2.jar) to test S3 write performance.
    - This is just a self-executing jar file, so place it in an accessible location on the VM.

## Deploying the OVA
Note that our pre-installed OVA is configured for DHCP by default.  If you require a static IP, you can configure this by logging into the VM console and running `nmtui`.  This is a standard text UI and the easiest way to configure networking.  Use <kbd>Tab</kbd> and <kbd>Shift</kbd><kbd>Tab</kbd> to move through the options, <kbd>Enter</kbd> to select an option and <kbd>Space</kbd> to toggle a checkbox.

* NOTE: You should **change the OS passwords** on the OVA immediately after deployment.

## Updates and vulnerabilities
Our OVA is based on CentOS minimal and, prior to each version release, is updated with the latest OS patches.  However, there will always be some updates made available between release and deployment time.  With this in mind, you are encouraged to always `sudo yum update` after deployment to avoid any vulnerability exposure in a production environment.