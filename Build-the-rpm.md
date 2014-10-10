In order to build the rpm, assuming you have set up your own standard RPMBUILD area:

1. Check out the source from github into a separate working area.
1. In your RPMBUILD/SOURCES directory, make a cvmfs-hastratum1-$VERSION symlink where $VERSION is the Version field from cvmfs-hastratum1.spec
1. In the same directory, create a tarball with <br>
 ```
 tar chvf cvmfs-hastratum1-$VERSION.tgz --exclude .git cvmfs-hastratum1-$VERSION
 ```
1. In your RPMBUILD/SPEC directory, make a cvmfs-hastratum1.spec symlink pointing to the file in your working area.
1. In the same directory build with <br>
 ```
 rpmbuild -ba cvmfs-hastratum1.spec
 ```