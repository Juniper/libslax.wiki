Some notes from building RPMs.

Spec files are built automatically for each release.

copy tarballs and spec files to /vagrant/

copy /vagrant/tarball.tar.gz /root/rpmbuild/SOURCES/
rpmbuild -vvv -va ${package}.spec

copy /root/rpmbuild/RPMS/x86_64/${package}-${version}-1.fc18.x86_64.rpm /vagrant

then upload to github.
