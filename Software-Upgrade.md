For any version after 3.0, upgrading the ecs-sync software is fairly straight forward.  Assuming it is installed via the standard [[Service Installation|Service-Installation]] (or you are using the OVA), simply follow the two steps below.

1. Upload the ecs-sync distribution zip and UI jar file to the VM.
    - Get these files from the latest release page [here](https://github.com/EMCECS/ecs-sync/releases).
    - Unzip the distribution zip (after which you can delete the zip file), then move the UI jar into the folder that was created (next to the ecs-sync jar).
1. Run the ecs-sync install script.
    - This will upgrade the ecs-sync and ecs-sync-ui services.
    - As root, from within the distribution folder, run ova/install.sh.

Note that this will *kill* any running jobs and wipe the job list, so make sure you stop and archive any previous jobs first.  This procedure can also be used to downgrade or install any 3.x version.