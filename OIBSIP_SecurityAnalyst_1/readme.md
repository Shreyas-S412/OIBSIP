* The scan covered **256 IP addresses** in the 192.168.32.0/24 network and found **4 active hosts**.
* **192.168.32.1** is running a **MySQL database service on port 3306 (MySQL 8.0.44)**, with all other ports filtered, indicating firewall protection.
* **192.168.32.2** is providing a **DNS service on port 53 using dnsmasq 2.78**, while all other ports are closed, meaning no additional services are exposed.
* **192.168.32.254** has all scanned ports filtered, which is typical behavior for a **router or firewall** that blocks unsolicited connections.
* **192.168.32.131** is reachable but has all ports closed, suggesting it is a **client or inactive host** with no running network services.



**Some Common Ports that could be seen open:**

* **21 (FTP):** File transfer service
* **22 (SSH):** Secure remote login
* **23 (Telnet):** Unencrypted remote login
* **25 (SMTP):** Email sending service
* **53 (DNS):** Domain name resolution
* **80 (HTTP):** Web traffic (unencrypted)
* **443 (HTTPS):** Secure web traffic
* **3306 (MySQL):** MySQL database access
* **8080:** Alternative web service port
