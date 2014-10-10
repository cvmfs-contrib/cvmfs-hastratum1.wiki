These are the instructions for installing from rpm.  They have been tested only on RHEL5 and RHEL6 based systems.  All of the install steps have to be performed on both machines; all the configuration on both machines has to be identical.  All the configuration has to be done as the root user.

1. If you will be installing a squid for monitoring, first follow the instructions at https://twiki.grid.iu.edu/bin/view/Documentation/Release3/InstallCvmfsStratum1.  If you will not be, then do at least these commands.  On any system:

 `# rpm -i http://frontier.cern.ch/dist/rpms/RPMS/noarch/frontier-release-1.1-1.noarch.rpm`

 For cvmfs software, on RHEL5-based systems do this:

 `rpm -i http://cvmrepo.web.cern.ch/cvmrepo/yum/cvmfs/EL/5/x86_64/cvmfs-release-2-4.el5.noarch.rpm`

 or on RHEL6-based systems do this:

 `rpm -i http://cvmrepo.web.cern.ch/cvmrepo/yum/cvmfs/EL/5/x86_64/cvmfs-release-2-4.el6.noarch.rpm`

1. Do this command to install all the package and dependencies:

 `yum -y install cvmfs-hastratum1`

1. For each of the following files, copy them to the corresponding file without a '.in' and then edit the copy:

 ```
 /etc/cvmfs/hastratum1.conf.in
 /etc/ha.d/authkeys.in
 /etc/ha.d/ha.cf.in
 /etc/ha.d/haresources.in
 ```

 Things to change in the files:
 * HOST1NAME and HOST2NAME - fully qualified domain names of your two machines
 * HOST1IP and HOST2IP - the IP addresses of your two machines
 * /storage/cvmfs - you can change this to a different directory if your big filesystem is elsewhere, but don't use /srv/cvmfs because that is used for something else
 * PASSWORD - make this a unique, hard to guess password, for example the output of
   
   ```
   dd if=/dev/urandom count=4 2>/dev/null | md5sum | cut -c1-32
   ```
   (but copy the same result to both machines, don't re-run it on both)

1. next step
 


