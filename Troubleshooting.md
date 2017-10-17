## Troubleshooting the UI

### Grails Error on First Login
This is expected and can be ignored. The error will resolve once a new user email is successfully submitted to the UI.

### Attempting to Initialize Shows "Missing Configuration" Error
Sometimes attempting to initialized will show the "Missing Configuration" error. This is likely because the user has entered their email address and pressed [ enter ]. This action will throw the above error every time. The user must ***click*** the "Save & Write Configuration to Storage" button for the email to be correctly saved. Until the email is successfully saved the UI will remain un-initialized and the user will not be able to proceed.

### SSLHandshakeException when using SSL to connect to storage
If you see an error similar to the following:
```
javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: 
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException:
unable to find valid certification path to requested target
```
Your storage may be using an SSL certificate that is not trusted or well-known to Java. If so, you will need to [add the certificate](Using-Corporate-CA-or-Self-Signed-SSL-Certificate) to the Java keystore on ***each*** ecs-sync VM.

### "Sync Options" fields required when creating a new sync
These fields are not intended to be required. This is a documented bug in 3.1 that will be addressed in 3.1.1. The problem shows up when using Chrome, Internet Explorer, and Firefox browsers. To get around this show ***all*** advanced options fields and enter [space] into each of the empty fields. Doing this will allow the user to submit a new sync.

### Unexplained CAS object failures
If you cannot find an explanation for CAS object failures, try turning on [CAS SDK logging](Turning-on-CAS-SDK-logging), which may provide additional info.

### CAS-related core dumps
If you are running a CAS migration and see core dumps (where the ecs-sync service dies), you may be hitting a socket limit on Centera.  To avoid this, you should try lowering your total thread count.  If that still does not work, you can try upgrading to 3.2.3+ and [disabling estimation](Disabling-Estimation).

### "Skipped" objects appear on first run of a sync
Skipped objects are a sign that and object has already been migrated (there is a row in the database that shows it has been successfully transferred or verified and the source object has not changed since that time).  If you see this during the first run of a sync, you probably have duplicate entries in your source list file.  Verify that your source list is "clean" by running `sort -u [file] > [file].clean`.