Commands Used:

Installation- sudo apt install nikto

Verify Installation- nikto version

Scan- nikto -h http://localhost (as DVWA is hosted on local machine)



Target: localhost (127.0.0.1)
Port: 80
Web Server: Apache/2.4.62 (Debian)
Scan Duration: 6 seconds
Total Requests: 7850



**Issues Identified: 11**



**Missing security headers:**

X-Frame-Options (risk of clickjacking)

X-Content-Type-Options (risk of MIME-type sniffing attacks)



**Hidden directories found:**

/config/

/tests/

/database/

/docs/



**Sensitive or potentially dangerous endpoints exposed:**

/server-status (reveals Apache server information)

/login.php (admin or authentication page accessible)



Even nikto can be used with scripts and plugins to find vulnerabilities and security issues in a web server.

Also nikto helps find out outdated headers and server configurations.

