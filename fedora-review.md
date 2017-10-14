Just some notes on using a fresh Fedora Live instance to test / validate this project's source RPM(s).

```sh
sudo yum install fedora-review nano
sudo usermod -a -G mock liveuser # replace liveuser with your user
sudo gpasswd -r mock
newgrp mock
fedora-review -b 1199693
```

See also [1199693](https://bugzilla.redhat.com/show_bug.cgi?id=1199693).