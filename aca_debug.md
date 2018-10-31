There are several potential issues with the hirs-AttestationCA application that can occur while installing. HIRS will log all error log files under the tomcat log directory (located at ```/var/log/tomcat/HIRS*```). Note that the  file /etc/hirs/logging.properties can be edited to configure the desired level. Valid levels that may be set are, in order of decreasing verbosity: trace, debug, info, warn, error, fatal.

## Error/Debug procedure

### No Attestation portal appears at HIRS_Server package. Portal URL:
```https://<server-address>:8443/HIRS_AttestationCAPortal/```

This can be due to multiple reasons. Most common are:
* Check that the HIRS_Server and HIRS_ACA is installed on the server
    * sudo yum list installed | grep HIRS
* Check that tomcat is running
    * sudo systemctl tomcat status (Centos 7)
* Check that there is not a firewall blocking between your browser and the server the ACA is installed on. 
    * Use tracetroute, netcat, or other test to see if port is being blocked from your device: traceroute -p 8443 privacyCAaddress 
* For firefox check that there are not multiple certificates in your browser for the ACA application (happens when the ACA is installed more than five times)
* SeLinux is in enforcing made and the hirs policy has not been applied:
```
Inspect the ACA Portal Log in found in /var/log/tomcat/HIRS_AttestationCA.log and look following error to confirm this situation:
""GET /HIRS_AttestationCAPortal HTTP/1.1" 404 -
SELinux was blocking the connection from tomcat to mysqld, indicated in the audit logs by: node=server22.simp.test type=AVC msg=audit(1539714234.510:4782): avc: denied { name_connect } for pid=12058 comm="java" dest=3306 scontext=system_u:system_r:tomcat_t:s0 tcontext=system_u:object_r:mysqld_port_t:s0 tclass=tcp_socket"
```
This indicates that SeLinux was enabled but the HIRS policy has not been applied. Follow the instructions in the HIRS installation page under the SeLinux section for re-installing the HIRS SeLinux policy file.

### Cannot find Keytool
Sometimes java paths can become convoluted when multiple versions of java are installed. Keytool is installed with java and sometime the reference to keytool can be lost even though which ketool seems to work. If edit /etc/hirs/provisioner/hirs-provisioner-config.sh and replace the call to key tool with the full path to key tool.
Example:
* which keytool  /usr/bin/keytool
* sudo nano /etc/hirs/provisioner/hirs-provisioner-config.sh
* Use the path from the output of which