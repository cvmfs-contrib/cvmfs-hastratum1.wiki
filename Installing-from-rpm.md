These are the instructions for installing from rpm.  They have been tested only on RHEL6 and RHEL7 based systems.  All of the install steps have to be performed on both machines; all the configuration on both machines has to be identical.  All the configuration has to be done as the root user.

1. If you will be installing a squid for monitoring and for caching the geoapi calls, first follow the Open Science Grid instructions for [installing](https://opensciencegrid.org/docs/other/install-cvmfs-stratum1/#installing-frontier-squid-and-frontier-awstats) and [configuring](https://opensciencegrid.org/docs/other/install-cvmfs-stratum1/#configuring-frontier-squid) frontier-squid for a CVMFS stratum 1.  

1. Set up the [cvmfs-contrib](https://cvmfs-contrib.github.io) yum repository:
    ```
    # yum -y install https://ecsft.cern.ch/dist/cvmfs/cvmfs-contrib-release/cvmfs-contrib-release-latest.noarch.rpm
    ```

1. For cvmfs software, do this:
    ```
    # yum -y install http://cvmrepo.web.cern.ch/cvmrepo/yum/cvmfs-release-latest.noarch.rpm
    ```

1. Do this command on both machines to install the package and dependencies including cvmfs-server:
    ```
    # yum -y install cvmfs-hastratum1 cvmfs-config-default mod_wsgi
    ```
    If you will be using heartbeat, also do this command:
    ```
    # yum -y install heartbeat
    ```
    heartbeat is not officially supported on EL7, but the EL6 rpms still work.  You can use our yum mirror of it by putting the following in /etc/yum.repos.d/heartbeat.repo:
    ```
    [heartbeat]
    name=CERN FRONTIER el7 heartbeat repository
    baseurl=http://frontier.cern.ch/dist/heartbeat-el7/
    enabled=1
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-cern-frontier
    protect=1
    ```
    The gpg key is in the [frontier-release rpm](http://frontier.cern.ch/dist/rpms/RPMS/noarch/frontier-release-1.1-1.noarch.rpm) or you can [download it directly](http://frontier.cern.ch/dist/rpms/cernFrontierGpgPublicKey) and install it in /etc/pki/rpm-gpg/RPM-GPG-KEY-cern-frontier.

1. If your site uses kerberos authentication, know that the scripts manage the kerberos credentials so they can run for a long time or from cron.  For that reason you need to add two lines of the following form to ~/.k5login on your machines:
    ```
    host/HOST1NAME@YOUR.DOMAIN
    host/HOST2NAME@YOUR.DOMAIN
    ```
    where HOST1NAME and HOST2NAME are the fully qualified domain name of your two machines and YOUR.DOMAIN is your keberos domain.  For the purposes of manually copying files during some of the following steps, if you don't otherwise have it set up so you can copy between the machines without a password, you may want to run `kinit -k` to initialize the host keberos credentials for your commands.

    If your site does not use kerberos authentication, set up the two machines to be able to connect as root between each other without a password such as with a special key in ~root/.ssh/authorized_keys.

1. For each of the following files, on one of the machines copy them to the corresponding file without a '.in' and then edit the copy (ignore the /etc/ha.d files if you are not using heartbeat):

   ```
   /etc/cvmfs/hastratum1.conf.in
   /etc/ha.d/ha.cf.in
   /etc/ha.d/haresources.in
   /etc/ha.d/authkeys.in
   ```

   Things to change in the `.in` files:
   * HOST1NAME and HOST2NAME - fully qualified domain names of your two machines
   * HOST1IP and HOST2IP - the IP addresses of your two machines
   * /storage/cvmfs - you can change this to a different directory if your big filesystem is elsewhere, but don't use /srv/cvmfs because that is used for something else
   * /srv/cvmfs - this is the value (set for SRV) of the directory that pull_and_push looks in to find out the repositories to snapshot.  Set this to a different directory to snapshot a different set of repositories.  At Fermilab we set this to `${OVERRIDE_SRV:-/srv/cvmfs}` so we can override the value from different cron jobs to snapshot repositories at different rates, putting some on a fast track.
   * GATEWAYIP (heartbeat only) - the IP address of a well-known, always up nearby service that represents connectivity to the internet, usually the router gateway address shown in `netstat -rn`
   * SERVICEIP (heartbeat only) - the shared service IP address that is moved back and forth between the two machines
   * eth0 (heartbeat only) - change this to your network device shown by `ifconfig` if it is not eth0
   * PASSWORD (heartbeat only) - make this a unique, hard to guess password, for example the output of<br>

       `dd if=/dev/urandom count=4 2>/dev/null | md5sum | cut -c1-32`

       (but copy the same result to both machines, don't re-run it on both)

   Parameters to set in `/etc/cvmfs/hastratum1.conf` when not using heartbeat:
   * IS_HA_MASTER_CMD - if not using heartbeat, set this to a shell command that can be eval'ed to return a zero exit code if on the master machine
   * IS_HA_BACKUP_CMD - if not using heartbeat, set this to a shell command that can be eval'ed to return a zero exit code if on the backup machine

   Optional parameters you may add to `/etc/cvmfs/hastratum1.conf`:
   * `HTTPPORT=N` where N is the TCP port of apache on the two machines (default 8081)
   * `MAXPARALLELPULL=N` where N is the number of parallel cvmfsha-pull-and-push operations you want to allow.  One is started each time from cron (configured below), but more may be started if previous ones are still running.  The default is 4.  

   OSG stratum 1s should also add this to `/etc/cvmfs/hastratum1.conf`:
   * `EXTRAKEYS=/etc/cvmfs/keys/opensciencegrid.org/opensciencegrid.org.pub`

   After have made your edits on one machine, copy the files to the other machine so they're identical.

1. Create `/etc/httpd/conf.d/cvmfs.conf` with the following contents
    ```
    Listen 8081
    KeepAlive On
    RewriteEngine On
    # Point /opt to /cvmfs for backward compatibility of old CERN client configs
    RewriteRule ^/opt/(.*)$ /cvmfs/$1
    # Point api URLs to the WSGI handler
    RewriteRule ^/cvmfs/([^/]+)/api/(.*)$ /var/www/wsgi-scripts/cvmfs-server/cvmfs-api.wsgi/$1/$2
    # Change /cvmfs to where the storage is
    RewriteRule ^/cvmfs/(.*)$ /storage/cvmfs/$1
    <Directory "/storage/cvmfs"> 
        Options -MultiViews +FollowSymLinks -Indexes
        AllowOverride All 
        Require all granted

        EnableMMAP Off 
        EnableSendFile Off

        <FilesMatch "^\.cvmfs">
            ForceType application/x-cvmfs
        </FilesMatch>

        Header unset Last-Modified
        RequestHeader unset If-Modified-Since
        FileETag None

        ExpiresActive On
        ExpiresDefault "access plus 3 days" 
        ExpiresByType text/html "access plus 15 minutes" 
        ExpiresByType application/x-cvmfs "access plus 61 seconds"
        ExpiresByType application/json "access plus 61 seconds"
    </Directory>

    # Enable the api functions
    WSGIDaemonProcess cvmfs-api threads=64 display-name=%{GROUP} \
        python-path=/usr/share/cvmfs-server/webapi
    <Directory /var/www/wsgi-scripts/cvmfs-server>
        WSGIProcessGroup cvmfs-api
        WSGIApplicationGroup cvmfs-api
        Options ExecCGI
        SetHandler wsgi-script
        Required all granted
    </Directory>
    WSGISocketPrefix /var/run/wsgi
    ```
    On EL6-based systems (apache httpd 2.2) replace the "Require all granted" with two lines "Order allow, deny" and "Allow from all".

    No "RewriteRule" for supporting short repository names because the add-repository command inserts symbolic links for the short name for cern.ch and opensciencegrid.org repositories for backward compatibility.

    If you are not using squid, also add `Listen 8000` and `Listen 8080` to the top of the above configuration file.

    Copy the file to the other machine and then run these commands on both machines on systemd systems such as EL7:
    ```
    # systemctl enable httpd
    # systemctl start httpd
    ``` 
    On EL6, instead run this on both machines:
    ```
    # chkconfig httpd on
    # service httpd start
    ```

1. If you are using heartbeat, start it on both machines, like this on EL7 systems:

    `# systemctl start heartbeat`

    On EL6 instead run

    `# service start heartbeat`
 

    Verify it is working by trying out the commands in the [Intro to working with heartbeat](Intro-to-working-with-heartbeat) page.

    If you are not using heartbeat, make sure that whatever mechanism you use to switch your service IP to from the master to the backup calls this command on the master:

    `/usr/share/cvmfs-hastratum1/push-abort stop`

1. Add the first small repository with this command on either machine (it sets up both machines):

    `# cvmfsha-add-repository config-egi.egi.eu http://cvmfs-stratum0.gridpp.rl.ac.uk:8000`

    If anything goes wrong, you will need to run `cvmfsha-remove-repository config-egi.egi.eu` on either machine to clean up the partially created repository.

1. After a repository is successfully created, try a test run of this command:

    `# cvmfsha-pull-and-push`

    It normally runs from cron only on the master machine so all its output goes to logs.  Check the logs in
    ```
    /var/log/cvmfs/cvmfs-pull.log
    /var/log/cvmfs/cvmfs-push.log
    ```
    To verify that the repository was successfully pulled and pushed without errors.

1. Create /etc/cron.d/cvmfs-hastratum1 with the following line on both machines:
    ```
    */5 * * * * root cvmfsha-is-master && /usr/sbin/cvmfsha-pull-and-push
    ```
    If you're maintaining a large stratum 1, instead of the "*/5" in the first column use the value for your site at https://twiki.cern.ch/twiki/bin/view/CvmFS/StratumOnes.

    Also add this cron entry for cleaning up old temporary files daily:
    ```
    0 9 * * * root   find /srv/cvmfs/*.*/data/txn -name "*.*" -mtime +2 2>/dev/null|xargs rm -f
    ```
    and add this entry for running garbage collection daily on all garbage-collectable repositories:
    ```
    9 1 * * * root   /usr/sbin/cvmfsha-gc-all >>/var/log/cvmfs/gc.log 2>&1
    ```
1. If you want to automatically add replicas to your stratum 1 based on what is currently installed on stratum 0s or other stratum 1s, copy `/etc/cvmfs/manage-replicas.conf.in` to `/etc/cvmfs/manage-replicas.conf` and read the documentation in the comments of that file or [online](https://github.com/DrDaveD/cvmfs-hastratum1/blob/master/manage-replicas.conf.in).  Once you're satisfied that it is working, add the following cron entry to have it run once an hour:

    ```
    3 * * * * root   /usr/share/cvmfs-hastratum1/manage-replicas >>/var/log/cvmfs/manage-replicas.log 2>&1 
    ```

 


