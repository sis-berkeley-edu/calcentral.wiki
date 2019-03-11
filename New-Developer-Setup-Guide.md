The following guide is intended to expedite your development environment setup. It is intended for Mac OS X 10.11.6 (El Capitan) users. After following the steps in this guide, it is recommended that you then refer to the setup instructions in the [CalCentral README﻿](https://github.com/ets-berkeley-edu/calcentral/blob/master/README.md), then the [CalCentral Development Internal Documentation](https://wikihub.berkeley.edu/display/SIS/CalCentral+Development).

# Install Xcode

Download and install the latest version of Xcode. To download Xcode you will need an Apple ID. It is recommended that you [register an Apple ID](https://appleid.apple.com/) for use with your workstation using your `berkeley.edu` email address.

You have two options to install Xcode.

1. Login to the [Apple Developer Downloads](https://developer.apple.com/downloads/) page using your Apple ID, agree to the terms and conditions, then download Xcode.
1. Open the App Store application, login using your Apple ID, search and download Xcode.

# Install Xcode Command Line Tools

In the latest version of Xcode, the command line tools are distributed as a separate package. These are needed for RVM to properly build new Ruby versions.

1. Open Xcode, and open the Preferences window (⌘+,).
1. Switch to the 'Downloads' tab.
1. Click the download button to the right of "Command Line Tools".

![download command line xcode tools](assets/new-dev-setup/xcode-cmdline-tools-download.png)

This may have changed if you're using OS X Mavericks or a newer version of X-Code. If you do not see the Command Line Tools option for download, continue with the Homebrew installation and you should be prompted with a dialog box after installing Homebrew that provides the option to download the command line tools:

![install xcode select comment line tool](assets/new-dev-setup/xcode-select-command-install.png)

# Install Homebrew

You can use the following shell command in your Terminal to download and execute a Ruby script to install Homebrew.

```shell
$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

If this command doesn't work, go to [http://brew.sh/](http://brew.sh/) to find the updated Homebrew install command.

You can run `brew update` to make sure all packages are loaded after this is completed. It's also recommended that you use `brew doctor` to detect any issues with the Homebrew installation.

# Place Homebrew First in Path

When running Homebrew software and libraries, it's best for them to detect each other in the environment, especially when trying to build new software. You can ensure that this is the case by editing /etc/paths as super user so that /usr/local/bin is defined before the other paths.

```shell
$ sudo nano /etc/paths

/usr/local/bin
/usr/bin
/bin
/usr/sbin
/sbin
```

# Lunchy

Most of the daemons you'll be using (memcached, postgres) are installed by Homebrew, and can be configured to start and stop with your machine or server using launchd. You can start and stop these services on demand using the [Lunchy](https://github.com/mperham/lunchy) gem.

Installation:
```shell
$ gem install lunchy
```

Example:

```shell
$ lunchy stop memcached
stopped homebrew.mxcl.memcached
$ lunchy start memcached
started homebrew.mxcl.memcached
```

It's easier to use Lunchy to manage daemons than it is to use launchctl.

## Disabling Launchd Services

Lunchy makes it easy to start and stop services, but usually servers you install via Homebrew are configured to run when you start your machine up. You may not need Postgres or Memcached running at all times on your machine.

To conserve your computer's memory/CPU/etc, you can use a tool such as [Lingon](https://www.peterborgapps.com/lingon/) ($5 license), or simply edit the files in `~/Library/LaunchAgents` that correspond to the service you do not want running all the time so that the 'RunAtLoad' key is 'false'.

```
<key>RunAtLoad</key>
<false/>
```

More info on [LaunchD](http://launchd.info/).

# Install and Configure Git

Install Git.

```shell
brew install git
```

Configure Git. Make sure you use the same email address that is associated with the Github account you use (see below). A personal Github account is recommended, so that your contributions are public.

```shell
git config --global user.email "your.email.address@example.com"
git config --global user.name "Your Name"
```

# Establish Github Account with SSH Keys

Your changes to CalCentral will be contributed to the public Github repository in the form of [pull requests](https://help.github.com/articles/using-pull-requests). If you do not already have a Github account, you'll have to [register for a new one](https://github.com/signup/free). You can use any Github account, such as a personal one, or create one using your `berkeley.edu` email address as the contact. Using your personal account is recommended, as it ensures that your contributions are publicly available as a portfolio piece.

After you've chosen an established Github account to use, you'll need to generate SSH keys, and configure your Github account to use one of the keys when accessing your repositories.

[Github Help - Generating SSH Keys](https://help.github.com/articles/generating-ssh-keys)

During the creation of your SSH key, make sure to set a password for your key. You'll only need to enter the password once more the first time you use the key, as the [Apple Keychain](http://en.wikipedia.org/wiki/Keychain_(Apple)) system will remember and automatically provide your password from then on during authentication events.

# Install Postgres

If you receive the error `configure: error: file 'tclConfig.sh' is required for Tcl` while attempting to install PostgreSQL, use the following command instead.

```shell
$ brew install --no-tcl postgresql
```

After Postgres is installed:

```shell
$ ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
```

Initialize the database:

```shell
$ initdb /usr/local/var/postgres -E utf8
```

PostgreSQL previously had an issue with establishing the default socket directory on Mac OS X Mountain Lion (described in [CalCentral README.md](https://github.com/ets-berkeley-edu/calcentral/blob/master/README.md#installation)), but now it uses `/tmp` by default which works fine.

The configuration file is located at `/usr/local/var/postgres/postgresql.conf`

You can use these commands to start or stop the server, or follow the post-install instructions to control it using [Launchd](http://en.wikipedia.org/wiki/Launchd).

```shell
$ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
$ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log stop
```

Using Lunchy, you can instead say:

```shell
$ lunchy start postgresql
$ lunchy stop postgresql
```

Test the connection to the postgres database using this command:

```shell
$ psql postgres
```

You should get a prompt like the following:

```
psql (9.1.9, server 9.3.0)
WARNING: psql version 9.1, server version 9.3.
Some psql features might not work.
Type "help" for help.
postgres=#
Exit the prompt using '\q'.
```

# Install RVM

CalCentral developers prefer to use RVM to manage different Ruby versions used locally for different projects. CalCentral relies on jRuby.

```shell
$ \curl -L https://get.rvm.io | bash
```

Once the installation is completed, run the update script.

```
$ rvm get head
```

# Install Memcached

The CalCentral application uses Memcached for cacheing data obtained from remote sources.

```shell
$ brew install memcached
```

After Memcached is installed run the following to configure Memcached to launch upon startup.

```shell
$ ln -sfv /usr/local/opt/memcached/*.plist ~/Library/LaunchAgents
```

If you'd like to run Memcached in the background, use: 

```shell
$ lunchy stop memcached
stopped homebrew.mxcl.memcached
$ lunchy start memcached
started homebrew.mxcl.memcached
```

Alternatively, you can run Memcached manually when needed using the following command.

```shell
$ /usr/local/opt/memcached/bin/memcached
```

# Install Node Package Manager

Download [NodeJS](http://nodejs.org/) and install it. After this is completed, the 'npm' command should be available from your command line.

```shell
$ which npm
/usr/local/bin/npm
```

If you already had NodeJS installed, it's recommended that you update it.

```shell
$ npm install -g npm
```

# Replace Kerberos SSL Certificate

Workstations running Mac OS X Mountain Lion have a certificate configuration that conflicts with Java security, specifically an SSL certificate for Kerberos authentication (not used here at ETS). If you get an error like the following, then it's recommend that you attempt this procedure to troubleshoot the issue.

> problem creating X509 Aux certificate: java.io.IOException: problem parsing cert: java.security.cert.CertificateParsingException: java.io.IOException: Duplicate extensions not allowed

If you are not on OS X Mountain Lion, you can hold off on running the commands below to replace your SSL Certificate unless you get an error like the one above.

Do the following to backup your current OpenSSL configuration for trusted certificate authorities, and then replace it with an updated copy of trusted CA certificates.

```shell
$ mv /usr/local/etc/openssl/cert.pem /usr/local/etc/openssl/cert.pem.bak
$ curl https://curl.haxx.se/ca/cacert.pem -o /usr/local/etc/openssl/cert.pem
```

# Encrypt File Storage

You will need to store sensitive information on your machine such as database passwords and student information. To ensure that this information is protected in the event of hardware theft (i.e. stolen laptop), you should configure your workstation to encrypt your entire hard drive for the safe keeping of sensitive information.

## FileVault

The recommended way of protecting the sensitive data on your machine is to encrypt the entire hard drive using the FileVault feature of Mac OS X. The System Administrators that provided you with your machine should have enabled this setting already. If they have not, proceed with the following instructions.

Under System Preferences go to 'Security & Privacy', then click on the 'FileVault' tab/buton at the top. Click on 'Turn On FileVault...' if it is enabled. If the button is not enabled, you'll have to click on the lock in the bottom left corner of the window, then enter your password to unlock these settings.

![security and privacy - filevault](assets/new-dev-setup/filevault-settings.png)

A recovery key will be displayed. Write this key down, and provide it to the system administration staff that provided you with the laptop, so that they can store this key in a safe location.

![filevault - write down your recovery key](assets/new-dev-setup/filevault-recovery-key.png)

Click on Continue, and you'll be prompted to store the recovery key in your Apple account. Choose to not store the key, as you're relying on your departments staff to do this.

![filevault - choose to not store the recovery key with Apple](assets/new-dev-setup/filevault-recovery-key-storage.png)

Click on Continue again, then choose to restart your machine.

![filevault - restart computer](assets/new-dev-setup/filevault-restart.png)

## Encrypted Volume

If you are storing extremely sensitive information on your workstation, it is recommended that you use an encrypted file volume within your machine as an extra layer of security in addition to the FileVault.

The first step is to open the 'Disk Utility' program. This is available under Applications > Utilities > Disk Utility. Alternatively, you can use ⌘ + Space Bar to access the 'Spotlight' and search for 'Disk Utility' and open the program.

Once the program is open, click on the 'New Image' button at the top of the program.

![disk utility - encrypted volume](assets/new-dev-setup/disk-utility-encrypted-volume.png)

Make sure that none of the options, such as the 'Macintosh HD' or any other DVDs shown in the left window are selected, or else the program will try to create a new disk image from the selected hard drive. Navigate to the proper location you wish to save the file in, and then in the 'Save As' field give the Apple Disk Image (DMG) file an appropriate name. In my case I've saved the image in my home directory (not shown below) with the name `private_volume`.

For the 'Name' field you'll want to give the image a proper name. When you setup this image to mount to a part of the file system, this will be the name of the directory which is mounted. I recommend simply 'private', so that when it's mounted to your home directory you end up with a path of `~/private/`.

![disk utility - name as 'private-volume'](assets/new-dev-setup/disk-utility-private-volume.png)

The size of the image depends on your preference. I found that in practice I've never used more than 1 MB for all the text files containing sensitive keys and passwords, so the 40 MB 'Size' option would be fine. Just in case, I choose '100 MB'. Since I'm using such a small encrypted volume, I've decided to use the strongest encryption (256-bit AES), single Apple partition map, with read/write image format, with Mac OS Extended (Journaled) format.

![disk utility - password protection](assets/new-dev-setup/disk-utility-password-protect.png)

The password you set for the volume does allow spaces, so I highly recommend the [XKCD password format](http://preshing.com/20110811/xkcd-password-generator/). Uncheck the 'Remember password in my keychain' option so that you are prompted for the encrypted volume password, thus providing an additional layer of security.

After you press 'OK' the drive will be automatically mounted, much like a USB drive or DVD is mounted in the Finder. I recommend opening the Finder and then 'Eject' the disk image from the 'Devices' area.

## Create a Mounting Application

Next open the 'Automator' program from the Applications folder. When prompted to 'Choose a type for your document', choose 'Application' and then click on the 'Choose' button.

![Automator - Create Application](assets/new-dev-setup/automator-application-document.png)

Within the 'Actions' area on the left, click inside of the search field at the top and type 'script'. In the resulting options, double click on 'Run Applescript'.

![Automator - Run AppleScript action](assets/new-dev-setup/automator-run-applescript.png)

Paste in the following script, with the paths to your disk image and your home directory modified.

```
display dialog "Enter Encrypted Volume Password:" default answer "" with hidden answer
set the pass to the text returned of the result
do shell script "printf " & quoted form of pass & " | /usr/bin/hdiutil attach -stdinpass Users/myusername/protected_volume.dmg -mountroot /Users/myusername/"
```

![Automator - Password prompt script](assets/new-dev-setup/automator-applescript-password-prompt.png)

After you've done this, go to the File menu and select 'Save'. Save the new script to your systems 'Applications' folder with the name 'MountProtectedImage'.

![Automator - Mount Protected Images](assets/new-dev-setup/automator-mount-protected-image.png)

## Mounting Upon Startup

I would have advised you to simply create a shell script in `~/bin` with executable permissions, but that simply doesn't work with this next step. Under the Apple menu in the upper left corner of your screen, select to view the System Preferences, and then select 'Users and Groups'.

Make sure your own user account is selected, and then click on the 'Login Items' button at the top.

![Settings - Users and Groups](assets/new-dev-setup/settings-users-and-groups.png)

This will display the various programs that are setup to start up when you login to your account. Click on the '+' button below the list of applications, then select the 'MountProtectedImage' application you created in your Applications folder and click on the 'Add' button.

![Applications/MountProtectedImage](assets/new-dev-setup/applications-mount-protected-image.png)

After you've done this, you'll see the new application show up in the list. You can close the System Preferences window at this point.

Now lets test to see if the mounting is setup properly. Close all the programs and log out of your account. When you log back in you'll be prompted to enter the password as per the Applescript coding.

![Enter Encrypted Volume Password](assets/new-dev-setup/enter-encrypted-volume-password.png)

You can ensure that this work by logging out, then logging in again, and checking to see if the file storage area is available via `~/private` in your command line, or if you see the 'private' device mounted under 'Devices' in your Finder.

## Locking Your Workstation

Obviously having an encrypted file system is not useful unless your workstation is locked when a thief attempts to steal your laptop. Make sure that you use the [Sleep keystroke](https://support.apple.com/en-us/HT201236#sleep) (Shift + Control + Power Button / Media Eject Button) to put your workstation to sleep when you are stepping away from your laptop.

Also make sure that under System Preferences > Security and Privacy that your machine is setup to prompt for a password after being put to sleep.

![Settings - Security and Privacy - General tab](assets/new-dev-setup/settings-security-and-privacy-general.png)

Additionally make sure that your machine is setup to go to sleep automatically after 5 minutes under both Battery or Power Adapter mode, just to ensure that your workstation will become locked when left unattended as a backup.

![Settings - Energy Saver Power Adapter tab](assets/new-dev-setup/settings-energy-saver-power-adapter-tab.png)

# Enable Firewall

The built-in Firewall for Mac OS X is available for configuration via Apple Menu -> System Preferences -> Security & Privacy under the Firewall tab. The firewall in Mac OS X v10.5.1 and later is an Application Firewall, which allows you to control connections on a per-application basis, rather than a per-port basis. This makes it easier to gain the benefits of firewall protection, and helps prevent undesirable applications from taking control of network ports that have been opened for legitimate applications.

# Install VPN Client

If you are working remotely, and need to access resources that are only available from within the Berkeley campus network, you'll need the ability to establish a virtual private network (VPN) connection with the campus network.

This is facilitated using the Cisco VPN client known as Anyconnect, which is available for download from the [Information Services and Technology (IST) website](http://ist.berkeley.edu/software-central/cisco-vpn).

After downloading and installing the VPN client, refer to the [Getting started with the Cisco AnyConnect VPN Client](https://kb.berkeley.edu/page.php?id=23065) knowledge base article.

The hostname you'll be connecting to for the VPN connection is `ucbvpn.berkeley.edu`.

# Optional Tools / Configurations

## Suppress Logging Output when running Rspec

If you like the documentation format output with Rspec, you can setup the following alias in your shell configuration (`~/.bashrc`, `~/.zshrc`).

```
alias rspec="bundle exec rspec --format documentation"
```

By default your CalCentral project will still output error logger statements to STDOUT, resulting in very hard to read spec results. To suppress this, add a 'LOGGER_STDOUT' variable to the alias with value 'false'. 

```
alias rspec="LOGGER_STDOUT=false bundle exec rspec --format documentation"
```
This will instruct the CalCentral configuration to not output logging to STDOUT.

## Flush Memcached

There are times when you'll want to flush all stored values within your local development workstations Memcache server. Add this alias to make that quick and easy.

```
alias flushmem="echo 'flush_all' | nc localhost 11211"
```

## Reconfigure Screenshot Folder

COMMAND+SHIFT+4 provides an option to take screenshots, which are saved to the Desktop with Mac OS X. Reconfigure your workstation to store screenshots elsewhere.

```shell
$ defaults write com.apple.screencapture location ~/Pictures/screenshots/
$ killall SystemUIServer
```

## Display Hard Drive Icon on the Desktop

By default Mac OS X no longer displays the hard drive icon on the desktop. This makes it difficult to traverse your hard drive in Finder, or check how much total disk space you have left.

It is also annoying how finder displays all your files by default. Change this to display your home folder instead.
 
1. In the Finder, choose **Preferences** from the **Finder** menu.
1. Under 'Show these items on the desktop' check the 'Hard Disks' box.
1. Under 'New Finder Window shows' select your home directory.

It's also useful to open the finder and drag the 'Macintosh HD' drive icon to the sidebar of your Finder so that the root hard drive is available as a "Favorite" shortcut.

## Configure Default Editor

Add the following to your shell configuration file (`~/.bashrc`, `~/.zshrc`, etc), to configure your preferred text editor.

```
# Configure Textmate as Editor
export EDITOR="mate -w"

# Configure Sublime as Editor
export EDITOR='subl -n -w'

# Use VSCode as Editor
export EDITOR="code --wait"
```

This may require that you create a link to the executable for your text editor in your path.

```shell
# Link Sublime Text 3
$ ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" /usr/local/bin/subl
```

You can also configure Git to use a specific text editor.

```shell
$ git config --global core.editor "code --wait"
```

## Install XQuartz

Newer versions of Mac OS X do not include the [X.org](http://x.org/) X Windows system. Some tests may require a frame buffer tool for headless testing, xvfb, which is included with [XQuartz](http://xquartz.macosforge.org/landing/).

## Install SQL Developer

Testing SQL queries in the test environment is not effective, as the [local H2 database](http://www.h2database.com/html/main.html) is used instead of an actual Oracle database. You could test Oracle queries from the Rails console, but this may not be very useful when troubleshooting the syntax of your queries, as not much is provided to explain the location of the syntax error.

To avoid such limitations, you can use [Oracle SQL Developer](http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html) to perform example queries that you plan on embedding for use in your code.

You may have something similar to this configuration in your `~/.calcentral_config/development.local.yml`:
```
# Oracle Views
edodb:
  fake: false
  adapter: jdbc
  driver: oracle.jdbc.OracleDriver
  username: db_username
  password: 'jA$onL1ke$CHeez3%$!'
  # url: jdbc:oracle:thin:@dba-database-server-1.berkeley.edu:1521:bcsdev
  url: jdbc:oracle:thin:@localhost:1559:bcsdev
  pool: 200
  timeout: 5000
```

This is the configuration that that the Rails application on your workstation (localhost) uses to connect to the Oracle database when you're on the campus network.

To configure SQL Developer, extract the settings from your configuration file into the new connection you setup like so:

![SQL Developer - Connection Settings](assets/new-dev-setup/sql-developer-connection-settings.png)

*Note: The above example configuration has been fictionalized and does not reflect the real username, password, or hostname you should use.*

## SSH Tunneling

Some database servers are configured so that network access is only available from certain IP addresses (i.e. whitelisted). You cannot access these servers from a database client on your local machine directly, so you must connect to the database server through a machine that is whitelisted.

In network security terms, a machine that acts as the only access point to other machines is known as a [Bastion host](https://en.wikipedia.org/wiki/Bastion_host). While the Development, QA, and Production servers are not intended to be used as bastion hosts, they be used as such to access a database servers because they are on the whitelist for that server.

To setup SSH tunneling with SQL Developer, you must install SQL Developer version 4.1. [Download SQL Developer version 4.1](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index-097090.html).

To run SQL Developer version 4.1, you must also install the Java SE Developer Kit (JDK) version 8. [Download JDK v8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

![SQL Developer - View menu - SSH](assets/new-dev-setup/sql-developer-view-ssh.png)

Right-click inside of this area, and then select 'New SSH Host'.

![SQL Developer - New SSH Host](assets/new-dev-setup/sql-developer-new-ssh-host.png)

Enter the hostname, username, and port for the SSH server you will be connecting through. Provide an appropriate name for the SSH server, as this will show up in the list of SSH hosts. Press the OK button to save the new SSH host.

![SQL Developer - New SSH Host Configuration](assets/new-dev-setup/sql-developer-new-ssh-host-config.png)

Right-click on the new SSH host, and select 'New Local Port Forward'. We would have done this in the previous window, however the 'Add a Local Port Forward' option was not displaying consistently during the creation of this guide.

![SQL Developer - New Local Port Forward](assets/new-dev-setup/sql-developer-new-local-port-forward.png)

Enter a name for the database server you are wishing to connect to FROM the SSH host, which is acting as your bastion server. Also provide the hostname and port for the database server which the SSH host will connect to. After you've done this, choose 'Use specific local port', and enter the port number that you will connect to locally (1539 recommended). Press OK to continue.

Port 1539 will provide the local opening to the SSH tunnel that is opened through the SSH host, and will connect to the hostname and port for the database server.

![SQL Developer - New Local Port Forward Configuration](assets/new-dev-setup/sql-developer-new-local-port-forward-config.png)

Right-click on the SSH host and choose to connect to it. This establishes a simple SSH connection to the remote SSH host.

![SQL Developer - SSH Host Connect](assets/new-dev-setup/sql-developer-ssh-host-connect.png)

Now we simply need to add our database connection settings. Click on the green plus sign, or right click on 'Connections', then choose 'New Connection'.

![SQL Developer - New Connection](assets/new-dev-setup/sql-developer-new-connection.png)

You can provide any 'Connection Name' you wish. The username and password provided should be the one used to authenticate with the database server. You may optionally choose to save the password.

Under the 'Oracle' tab, you should leave the 'Connection Type' so that 'Basic' is selected. Since the SSH tunnel will connect you to the remote database host, enter 'localhost' for Hostname, and the port number for the SSH tunnel (1539). The 'SID' should reflect the Site Identifier that is required by the remote host.

Click on 'Save' to save these settings, then click on 'Connect' to establish the connection. If all your settings are correct, it should connect to the remote database server without error.

![SQL Developer - New Connection Configuration](assets/new-dev-setup/sql-developer-new-connection-config.png)

### Manual tunneling via the Command Line

If you wish to use a database program other than SQL Developer, you can instead use SSH directly from the command line to establish a tunneled SSH connection.

The following command will establish an open port on the local machine (localhost) on port 1539. It will establish the SSH tunnel through ets-calcentral-dev-01.ist.berkeley.edu, which will connect directly to dba-database-server.ist.berkeley.edu on port 1521.

```shell
$ ssh -L 1539:dba-database-server.berkeley.edu:1521 johnsmith@bastion-host-server-01.berkeley.edu
```

After running this command you will have command line access to the "bastion-host-server-01" via SSH, however will not be able to exit this SSH session until any connections via the local port 1539 (the opening of the tunnel) are closed.

Alternatively you can setup an alias in `~/.ssh/config` like so:
```
Host dbtunnel
  HostName bastion-host-server-01.berkeley.edu
  LocalForward 1543 dba-database-server-1.berkeley.edu:1521
  LocalForward 1539 dba-database-server-2.berkeley.edu:1521
```

You can simply establish this connection from the command line by using the `ssh dbtunnel` command.