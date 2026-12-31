# Nagios Installation & Configuration Guide

## Prerequisites (Debian Machine)

* **Configure Hostname:** `sudo nano /etc/hostname` (set to `debian`)
  * *Meaning:* Opens the system's hostname file in the Nano text editor so you can set the machine's name.
* **Configure Static IP:** `192.168.56.127` (edit `/etc/network/interfaces`)
* **Configure APT:** Ensure `apt-get` commands work properly (check `/etc/apt/sources.list`)

## 1. Install Dependencies

```bash
sudo apt install -y apache2 apache2-utils autoconf gcc libc6 libgd-dev make php libssl-dev python3 tree unzip wget
mkdir nagios
cd nagios
```

### Command Meanings:
* `sudo apt install -y apache2 ... wget`: Installs the required packages (Apache web server, C compiler `gcc`, `make`, `php`, `python3`, `wget`, etc.) needed to compile and run Nagios. The `-y` flag automatically answers "Yes" to all confirmation prompts.
* `mkdir nagios`: Creates a new directory (folder) named `nagios`.
* `cd nagios`: Changes the current working directory into the newly created `nagios` folder.

## 2. Download Nagios Source Code

```bash
wget -q https://go.nagios.org/downloads/nagioscore/releases/nagios-4.5.10.tar.gz
ls -l
tar -zxf nagios-4.5.10.tar.gz
ls -l
cd nagios-4.5.10
```

> **Note:** Nagios does not have a built-in user interface, so we need the help of Apache for the UI.

```bash
sudo ./configure --with-httpd-conf=/etc/apache2/sites-enabled
```

### Command Meanings:
* `wget -q https://...tar.gz`: Downloads the compressed Nagios Core source archive (`.tar.gz`) from the internet. The `-q` (quiet) flag hides the download progress output.
* `ls -l`: Lists all files and directories in the current folder with detailed information (permissions, size, modification date).
* `tar -zxf nagios-4.5.10.tar.gz`: Extracts the `.tar.gz` archive (`z` = gzip, `x` = extract, `f` = file).
* `cd nagios-4.5.10`: Navigates into the extracted Nagios source code directory.
* `sudo ./configure --with-httpd-conf=/etc/apache2/sites-enabled`: Checks the system for required dependencies and configures Nagios to place its Apache web interface configuration file in `/etc/apache2/sites-enabled`.

## 3. Build Core Nagios

```bash
sudo make all
```

### Command Meaning:
* `sudo make all`: Compiles the source code to build the executable Nagios programs.

## 4. Create Nagios User and Group

```bash
sudo make install-groups-users
sudo passwd nagios
```

* **New password:** `admin@123`

### Add `www-data` User to the `nagios` Group

```bash
sudo usermod -a -G nagios www-data
```

### Command Meanings:
* `sudo make install-groups-users`: Creates a new system user and group named `nagios`.
* `sudo passwd nagios`: Sets a new password for the `nagios` user.
* `sudo usermod -a -G nagios www-data`: Appends (`-a`) the default Apache user (`www-data`) to the `nagios` group (`-G`) so the web interface can access Nagios files and execute commands.

## 5. Install Binaries, Service, and Configurations

### Install Binaries

```bash
sudo make install
ls -l /usr/local
```

* You should see that the `nagios` directory has been created.

### Install Service / Daemon

```bash
sudo make install-daemoninit
```

### Install Command Mode

```bash
sudo make install-commandmode
```

### Install Configuration Files

```bash
sudo make install-config
ls -l /usr/local/nagios
```

### Install Apache Web Configuration

```bash
sudo ls -l /etc/apache2/sites-*    # You can't see nagios.conf file yet
sudo make install-webconf
sudo ls -l /etc/apache2/sites-*    # Now you can see nagios.conf file
```

### Command Meanings:
* `sudo make install`: Installs the compiled Nagios binaries (main program files) into `/usr/local/nagios`.
* `ls -l /usr/local`: Verifies that the `nagios` directory has been created inside `/usr/local`.
* `sudo make install-daemoninit`: Sets up Nagios as a background service (daemon) so it starts automatically when the system boots.
* `sudo make install-commandmode`: Configures permissions on the external command file so you can send commands to Nagios via the web browser.
* `sudo make install-config`: Installs sample Nagios configuration files into `/usr/local/nagios/etc`.
* `sudo ls -l /etc/apache2/sites-*`: Checks whether the `nagios.conf` file exists in Apache's sites directories.
* `sudo make install-webconf`: Installs the Apache web server configuration file (`nagios.conf`) for the Nagios web interface.

## 6. Enable Apache Rewrite and CGI Modules

```bash
sudo a2enmod rewrite
sudo a2enmod cgi
```

### Command Meanings:
* `sudo a2enmod rewrite`: Enables Apache's `rewrite` module, which is used to redirect or modify URLs (e.g., redirecting `amazon.com` to `amazon.in`).
* `sudo a2enmod cgi`: Enables Apache's `cgi` (Common Gateway Interface) module, allowing Nagios web scripts to execute.

## 7. Create `nagiosadmin` User Account & Verify

```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```

* **Password:** `admin@123`

### Verify Configuration

```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

### Command Meanings:
* `sudo htpasswd -c ... nagiosadmin`: Creates (`-c`) the `nagiosadmin` user account and password required to log in to the Nagios web dashboard.
* `sudo /usr/local/nagios/bin/nagios -v ...`: Verifies (`-v`) the Nagios configuration file to check for syntax errors, missing object files, invalid commands, plugin paths, or permission issues.

## 8. Restart Services & Access Web UI

```bash
sudo systemctl restart apache2.service
sudo systemctl restart nagios.service
```

### Command Meanings:
* `sudo systemctl restart apache2.service`: Restarts the Apache web server to apply the new configuration changes.
* `sudo systemctl restart nagios.service`: Starts or restarts the Nagios monitoring service.

### Web UI Check:
1. Open your base machine web browser and go to: `http://192.168.56.127/nagios`
2. You should see the Nagios page displaying: **Daemon running with PID**.
3. Under **Hosts**, the status will initially show as **DOWN** (since plugins are not installed yet).

## 9. Install Nagios Plugins

> **Note:** Nagios is useless without plugins. A plugin is a file that contains commands.

### Install Dependencies for Nagios Plugins

```bash
sudo apt-get install -y automake autotools-dev bc build-essential dc gawk gettext libmcrypt-dev libnet-snmp-perl libssl-dev snmp
```

### Download & Install Nagios Plugins Source Code

```bash
cd ~/nagios
wget -q https://nagios-plugins.org/download/nagios-plugins-2.4.11.tar.gz
tar -zxf nagios-plugins-2.4.11.tar.gz
cd nagios-plugins-2.4.11
sudo ls /usr/local/nagios/libexec    # You cannot see any files yet
sudo ./configure
sudo make
sudo make install
sudo ls /usr/local/nagios/libexec    # You should see a list of files here
```

### Command Meanings:
* `sudo apt-get install -y automake ... snmp`: Installs the required tools and libraries to build and run Nagios plugins.
* `cd ~/nagios`: Navigates back to the `nagios` folder located inside your home directory (`~`).
* `wget -q https://...tar.gz`: Downloads the Nagios plugins source code archive.
* `tar -zxf ...`: Extracts the compressed plugins archive.
* `sudo ls /usr/local/nagios/libexec`: Lists the contents of the `libexec` directory where plugins are stored (it will be empty before installation).
* `sudo ./configure`: Checks system dependencies and prepares the plugins source code for compilation.
* `sudo make`: Compiles the plugins source code.
* `sudo make install`: Installs the compiled plugins into `/usr/local/nagios/libexec`.

### Verify in Web Browser:
1. Go to **Hosts** → You should now see the status is **UP**.
2. Click on **localhost** under `Host`.
3. On the right side, click on **Schedule a check of all services on this host** (white clock icon) → tick **Force Check** and click **Commit**.
4. Go to **Services** → Each status should now be **OK**.

## Extra Notes: Default Users

The user that web servers (Apache, Nginx, etc.) use by default for normal operation is `www-data`. To find out the default users for other services, run:

```bash
ps -aux | grep apache2
```

### Command Meaning:
* `ps -aux | grep apache2`: Lists all running processes on the system (`ps -aux`) and filters (`grep`) for `apache2` processes, showing which user (`www-data`) is running Apache.

## 10. NCPA — Nagios Cross Platform Agent (For Windows)

We will monitor a Windows machine on Nagios using Apache2:
* **Debian:** Server machine (where Nagios is configured).
* **Windows:** Client machine (to be monitored).

### On the Windows Machine:
1. Install **NCPA**.
2. During installation, it will ask for a token: enter `password1234` *(remember this token)*.
3. Complete the installation.
4. On your base machine browser, open: `https://192.168.56.<windows_ip>:5693`
5. Enter the token: `password1234`.
6. Check **Live Stats** — you should see live data with oscillation, which proves that NCPA is successfully installed.