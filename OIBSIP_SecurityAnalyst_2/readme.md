**Some Commands Used:**



* Enable UFW:

&nbsp;	sudo ufw enable

* Allow SSH (port 22):

&nbsp;	sudo ufw allow 22/tcp

* Deny HTTP (port 80):

&nbsp;	sudo ufw deny 80/tcp



**Configurations Explained:**



* SSH (port 22) is allowed so remote login is possible
* HTTP (port 80) is blocked, so web access over HTTP is not allowed
* Rules apply to both IPv4 and IPv6
* Only services explicitly allowed (like SSH) can accept incoming connections





