# Web-Application-Enumeration-with-Gobuster-Curl-and-Burp-Suite

DVWA Web Enumeration and HTTP Analysis
Author: Peta-Gaye McKenzie  
Lab: Day 3, Kali Linux Homelab  
Date: December 31, 2026  
Scope: Authorized, isolated VMware homelab only
Objective
Enumerate a deliberately vulnerable web application, interpret HTTP responses, assess exposed resources, and inspect an authenticated login flow through Burp Suite.
Environment
Testing VM: Kali Linux (`192.168.56.X` as recorded in Day 2; not reverified for Day 3)
Target: DVWA on `192.168.56.x:80` (Metasploitable 2 lab)
Tools: Gobuster 3.8.2, curl, Burp Suite
Wordlist: `/usr/share/wordlists/dirb/common.txt` (4,613 entries tested)
> All commands were run against an owned or authorized internal lab target. Do not run enumeration against systems without permission.
Methodology and Evidence
1. Directory enumeration
```bash
gobuster dir -u http://192.168.56.x/dvwa/ -w /usr/share/wordlists/dirb/common.txt -t 5
```
Gobuster completed 4,613 / 4,613 requests. Notable results included:
Path	Status	Observation
`.htaccess`, `.htpasswd`, `.hta`	403	Requests denied
`config/`, `docs/`, `external/`	301	Redirect to trailing-slash directory
`login`, `favicon.ico`, `README`, `robots.txt`, `setup`, `php.ini`	200	Resource responded
`about`, `index.php`, `security`, `phpinfo.php`	302	Redirect to login page in scan
A status code indicates response behavior, not automatically a vulnerability.
2. Publicly retrievable PHP-related configuration file
```bash
curl -i http://192.168.56.x/dvwa/php.ini
```
Observed `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 148`. Response body included:
```ini
magic_quotes_gpc = Off
allow_url_fopen on
allow_url_include on
```
The file stated that it attempts to override the original PHP configuration and may not work. Therefore public exposure of configuration-related text is confirmed, but the effective PHP settings, remote inclusion, and code execution are not established. No passwords were observed in the displayed excerpt.
3. Directory listing
```bash
curl -s http://192.168.56.x/dvwa/config/
```
Observed `HTTP 200` and a directory index listing `config.inc.php`. This confirms directory listing / file-name disclosure in the lab, but not disclosure of the PHP source or database credentials.
4. PHP file response check
```bash
curl -s -D - -o /dev/null http://192.168.56.60/dvwa/config/config.inc.php
```
Observed `HTTP 200`, `Content-Type: text/html`, `Content-Length: 0`. This is consistent with PHP executing without output; no source-code disclosure was observed. The response body was intentionally discarded to avoid displaying secrets.
5. Burp Suite authentication traffic
Opened DVWA in Burp's built-in browser.
Enabled Proxy > Intercept, submitted lab credentials, and captured `POST /dvwa/login.php`.
Clicked Forward, disabled interception, and reached the DVWA dashboard.
In Proxy > HTTP history, inspected the response:
```http
HTTP/1.1 302 Found
Location: index.php
```


