Just some notes on using a fresh Fedora Live instance to test / validate this project's source RPM(s).

```sh
sudo yum install fedora-review nano
sudo usermod -a -G mock liveuser # replace liveuser with your user
sudo gpasswd -r mock
newgrp mock
fedora-review -b 1199693
```

See also:
* RedHat Bugzilla [1199693](https://bugzilla.redhat.com/show_bug.cgi?id=1199693)
* Pragure [3658](https://pagure.io/releng/fedora-scm-requests/issue/3658)
* https://src.fedoraproject.org/rpms/pcp-pmda-cpp
* https://koji.fedoraproject.org/koji/packageinfo?packageID=26034