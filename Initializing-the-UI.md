_**3.1+**_
## Quick Start

To quickly start using the ecs-sync UI, load the home page in a browser (`https://{vm_ip}`).  The default login is `admin/ecs-sync`.  On first login, you may see an error about a missing configuration and be brought to the Config tab.

## Configuration Tab

On first login, or after a restart, you may see an error about missing configuration.  If this is the first time you've loaded the UI on this VM, you will need to type in an alert email address (if you won't use scheduling or alerts, this doesn't have to be real).  Then click **Save & Write Configuration to Storage**.  That's it!  The UI is now ready to use.

If you have already configured an alert address and the service or VM has simply been restarted, you may click on **Read Configuration from Disk**.

_NOTE: If you are using an ECS bucket for ecs-sync config storage, you will need to provide the endpoint and credentials after each restart (**Write** the config once in the beginning, then **Read** the config on each subsequent restart)._

## Configure SMTP Server for Alerts

_NOTE: Alerts only apply to scheduled sync jobs. If you are not using the scheduler, no alerts will be sent._  
_NOTE: If you are working on a PS migration, please make use of xDoctor's reporting features._

To configure the SMTP server for alerts, you must edit the following lines of the `/opt/emc/ecs-sync/application-production.yml` file:

    grails:
        mail:
            host: localhost
            port: 25
    #        username: 'foo'
    #        password: 'bar'
    #        props: [
    #            "mail.smtp.auth": true,
    #            "mail.smtp.socketFactory.port": 465,
    #            "mail.smtp.socketFactory.class": 'javax.net.ssl.SSLSocketFactory',
    #            "mail.smtp.socketFactory.fallback": false
    #        ]

Change the `host` and `port` values to match your SMTP server.  You might also need to uncomment and set other lines if the server requires authentication and/or SSL.