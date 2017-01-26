# Using the new ecs-sync UI

Ecs-sync requires an XML configuration file in order to run a sync. Previously these had to be written by hand, or by using the XML generator. While these are still legitimate options for running ecs-sync, there is now an simpler, faster, and easier way.

The new ecs-sync UI has been released, making running migrations simpler than ever before. The following guide will lay out instructions for its use. With the addition of the new web UI it is no longer necessary to run migrations through the command line or manually create, or edit, the required XML config files

## Installing the UI 

The new UI is installed easily and instructions can be found [here](https://github.com/EMCECS/ecs-sync/wiki/Service-Installation) with the general ecs-sync instructions. 

## Logging In
The default credentials for the sync UI are admin/ecs-sync. It is, of course, recommended that this password be changed immediately. The default password is changed by running `sudo htpasswd /etc/httpd/.htpasswd admin` on the ecs-sync host server.

After a fresh installation the UI must be initialized before it can be used. Upon first login the user will see: 
![](https://github.com/captntuttle/pics/blob/master/Screen%20Shot%202017-01-17%20at%209.15.33%20AM.png)

This means that the UI must be initialized before being used. As noted in the troubleshooting page, the grails error can be ignored and will resolve once a user email is successfully submitted. Instructions can be found [here](https://github.com/EMCECS/ecs-sync/wiki/Initializing-the-UI). 

Note the option to store configuration files on a remote ECS server. This is a helpful way of preserving configuration files independently of ecs-sync servers, in the case of teardown, rebuild, etc.

## Starting a sync
After the UI is initialized it is ready to be used. A single, one-time sync can be run by going to the 'Status' tab on the top left. 