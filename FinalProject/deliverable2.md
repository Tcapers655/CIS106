# Deliverable 2: 

## 1. Server Hardware Specifications

**What are the server hardware specifications (virtual machine settings)?**


<img src="images/hardware1.png" width="600">
<img src="images/hardware2.png" width="600">
<img src="images/hardware3.png" width="800">

## 2. Debian Login Screen

<img src="images/login.png" width="600">

## 3. IP Address of the Debian Server

**What is the IP address of your Debian Server Virtual Machine?**

<img src="images/ipaddress.png" width="600">
```
hostname -I
```

### 4.1 Check if the Firewall Is Running

```
ufw status
```

- This command checks whether the firewall is active or inactive.
- It also displays the firewall rules.

### 4.2 Disable the Firewall

```
ufw disable
```

- This command turns off the firewall.
- Disabling the firewall can leave the server less protected.

### 4.3 Add Apache to the Firewall

```
ufw allow 'WWW Full'
```

- This command allows HTTP and HTTPS traffic through the firewall.
- These rules allow people to access websites hosted on the server.


## 5. Working with Apache Commands

**What different commands do we use to work with Apache?**


### 5.1 Check if Apache Is Running

```
systemctl status apache2
```

- This command checks whether the Apache web server is running.
- Look for `active (running)` in the output.

<img src="images/apache5a.png" width="600">

### 5.2 Stop Apache

```
systemctl stop apache2
```

- This command stops the Apache web server.
- You can check its status again to see if it is inactive.

<img src="images/apache5b.png" width="600">

### 5.3 Restart Apache

```
systemctl restart apache2
```

- This command restarts the Apache web server.
- It can be used after making changes to Apache.

<img src="images/apache5c.png" width="600">

### 5.4 Test Apache Configuration

```
apache2ctl configtest
```

- This command checks the Apache configuration files for errors.
- If the configuration is correct, the output should display `Syntax OK`.

<img src="images/apache5d.png" width="600">

### 5.5 Check the Installed Apache Version

```
apache2 -v
```

- This command displays the installed Apache version.

<img src="images/apache5e.png" width="600">

### 5.6 Common Apache Configuration Files

Some common Apache configuration files and folders include:

- `/etc/apache2/apache2.conf` - The main Apache configuration file.
- `/etc/apache2/ports.conf` - Contains the ports Apache listens on.
- `/etc/apache2/sites-available/` - Stores available website configurations.

Use these commands to view the configuration files and folders:

```
ls /etc/apache2
ls /etc/apache2/sites-available
ls /etc/apache2/sites-enabled
```
<img src="images/apache5f.png" width="600">

### 5.7 Where Apache Stores Logs

Apache stores its log files in:

```
/var/log/apache2/
```
<img src="images/apache5g.png" width="600">

Two important log files are:

- `access.log` - Records requests made to the web server.
- `error.log` - Records errors that happen with Apache.

### 5.8 Basic Commands to Review Apache Logs


Display the error log:


<img src="images/apache5h.png" width="1000">

```
cat /var/log/apache2/error.log
```

Display the last 10 lines of the error log:


<img src="images/apache5h.2.png" width="1000">

```
tail -n 10 /var/log/apache2/error.log
```

