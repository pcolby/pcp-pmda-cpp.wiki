```sh
sudo yum install fedora-review nano
sudo usermod -a -G mock liveuser
sudo gpasswd -r mock
newgrp mock
fedora-review -b 1199693
```