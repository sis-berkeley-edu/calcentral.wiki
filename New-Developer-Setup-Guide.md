The following guide is intended to expedite your development environment setup.
It is intended for Mac OS X 10.14.6 (Mojave) users. After following the
steps in this guide, it is recommended that you then refer to the setup
instructions in the [CalCentral README], then the
[CalCentral Development Internal Documentation].

[calcentral readme]: https://github.com/sis-berkeley-edu/calcentral/blob/master/README.md
[calcentral development internal documentation]: https://wikihub.berkeley.edu/display/SIS/CalCentral+Development

# Install Xcode

Download and install the latest version of Xcode. To download Xcode you will
need an Apple ID. It is recommended that you [register an Apple ID] for use with
your workstation using your `berkeley.edu` email address.

You have two options to install Xcode.

1. Login to the [Apple Developer Downloads] page using your Apple ID, agree to
   the terms and conditions, then download Xcode.
1. Open the App Store application, login using your Apple ID, search and
   download Xcode.

[register an apple id]: https://appleid.apple.com/account#!&page=create
[apple developer downloads]: https://developer.apple.com/downloads/

# Install Xcode Command Line Tools

In the latest version of Xcode, the command line tools are distributed as a
separate package. These are needed for RVM to properly build new Ruby versions.

1. Open Xcode, and open the Preferences window (⌘+,).
1. Switch to the 'Downloads' tab.
1. Click the download button to the right of "Command Line Tools".

![download command line xcode tools](assets/new-dev-setup/xcode-cmdline-tools-download.png)

This may have changed if you're using OS X Mavericks or a newer version of
X-Code. If you do not see the Command Line Tools option for download, continue
with the Homebrew installation and you should be prompted with a dialog box
after installing Homebrew that provides the option to download the command line
tools:

![install xcode select comment line tool](assets/new-dev-setup/xcode-select-command-install.png)

# Install Homebrew

You can use the following shell command in your Terminal to download and execute
a Ruby script to install Homebrew.

```shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

If this command doesn't work, go to [http://brew.sh/](http://brew.sh/) to find
the updated Homebrew install command.

You can run `brew update` to make sure all packages are loaded after this is
completed. It's also recommended that you use `brew doctor` to detect any issues
with the Homebrew installation.

# Place Homebrew First in Path

When running Homebrew software and libraries, it's best for them to detect each
other in the environment, especially when trying to build new software. You can
ensure that this is the case by editing /etc/paths as super user so that
/usr/local/bin is defined before the other paths.

```shell
$ sudo nano /etc/paths

/usr/local/bin
/usr/bin
/bin
/usr/sbin
/sbin
```

# Lunchy

Most of the daemons you'll be using (memcached) are installed by Homebrew, and
can be configured to start and stop with your machine or server using launchd.
You can start and stop these services on demand using the [Lunchy] gem.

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

[lunchy]: https://github.com/mperham/lunchy

## Disabling Launchd Services

Lunchy makes it easy to start and stop services, but usually servers you install
via Homebrew are configured to run when you start your machine up. You may not
need Postgres or Memcached running at all times on your machine.

To conserve your computer's memory/CPU/etc, you can use a tool such as
[Lingon] (\$5 license), or simply edit the files in `~/Library/LaunchAgents`
that correspond to the service you do not want running all the time so that the
'RunAtLoad' key is 'false'.

```
<key>RunAtLoad</key>
<false/>
```

More info on [LaunchD].

[lingon]: https://www.peterborgapps.com/lingon/
[launchd]: https://en.wikipedia.org/wiki/Launchd

# Install and Configure Git

Install Git.

```shell
brew install git
```

Configure Git. Make sure you use the same email address that is associated with
the Github account you use (see below). A personal Github account is
recommended, so that your contributions are public.

```shell
git config --global user.email "your.email.address@example.com"
git config --global user.name "Your Name"
```

# Establish Github Account with SSH Keys

Your changes to CalCentral will be contributed to the public Github repository
in the form of [pull requests]. If you do not already have a Github account,
you'll have to [register for a new one]. You can use any Github account, such as
a personal one, or create one using your `berkeley.edu` email address as the
contact. Using your personal account is recommended, as it ensures that your
contributions are publicly available as a portfolio piece.

After you've chosen an established Github account to use, you'll need to
generate SSH keys, and configure your Github account to use one of the keys when
accessing your repositories.

[Github Help - Generating SSH Keys]

During the creation of your SSH key, make sure to set a password for your key.
You'll only need to enter the password once more the first time you use the key,
as the [Apple Keychain] system will remember and automatically provide your
password from then on during authentication events.

[pull requests]: https://help.github.com/articles/using-pull-requests
[register for a new one]: https://github.com/signup/free
[github help - generating ssh keys]: https://help.github.com/articles/generating-ssh-keys
[apple keychain]: http://en.wikipedia.org/wiki/Keychain_(Apple)

# Install Ruby Versioning Tool

CalCentral developers prefer to use [RVM] or [RBenv] to manage different Ruby
versions used locally for different projects. CalCentral relies on jRuby.

## Install RVM

```shell
$ \curl -L https://get.rvm.io | bash
```

Once the installation is completed, run the update script.

```
$ rvm get head
```

## Install RBenv

Alternatively [install RBEnv] using the following command:

```shell
$ brew install rbenv
```

[rvm]: https://rvm.io/
[rbenv]: https://github.com/rbenv/rbenv
[install rbenv]: https://github.com/rbenv/rbenv#homebrew-on-macos

# Install Memcached

The CalCentral application uses Memcached for cacheing data obtained from remote
sources.

```shell
$ brew install memcached
```

After Memcached is installed run the following to configure Memcached to launch
upon startup.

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

Alternatively, you can run Memcached manually when needed using the following
command.

```shell
$ /usr/local/opt/memcached/bin/memcached
```

# Install Node Package Manager

Download [NodeJS](http://nodejs.org/) and install it. After this is completed,
the 'npm' command should be available from your command line.

```shell
$ which npm
/usr/local/bin/npm
```

If you already had NodeJS installed, it's recommended that you update it.

```shell
$ npm install -g npm
```

# Encrypt File Storage

You will need to store sensitive information on your machine such as database
passwords and student information. To ensure that this information is protected
in the event of hardware theft (i.e. stolen laptop), you should configure your
workstation to encrypt your entire hard drive for the safe keeping of sensitive
information.

## FileVault

The recommended way of protecting the sensitive data on your machine is to
encrypt the entire hard drive using the FileVault feature of Mac OS X. The
System Administrators that provided you with your machine should have enabled
this setting already. If they have not, proceed with the following instructions.

Under System Preferences go to 'Security & Privacy', then click on the
'FileVault' tab/buton at the top. Click on 'Turn On FileVault...' if it is
enabled. If the button is not enabled, you'll have to click on the lock in the
bottom left corner of the window, then enter your password to unlock these
settings.

![security and privacy - filevault](assets/new-dev-setup/filevault-settings.png)

A recovery key will be displayed. Write this key down, and provide it to the
system administration staff that provided you with the laptop, so that they can
store this key in a safe location.

![filevault - write down your recovery key](assets/new-dev-setup/filevault-recovery-key.png)

Click on Continue, and you'll be prompted to store the recovery key in your
Apple account. Choose to not store the key, as you're relying on your
departments staff to do this.

![filevault - choose to not store the recovery key with Apple](assets/new-dev-setup/filevault-recovery-key-storage.png)

Click on Continue again, then choose to restart your machine.

![filevault - restart computer](assets/new-dev-setup/filevault-restart.png)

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

There are times when you'll want to flush all stored values within your local
development workstations Memcache server. Add this alias to make that quick and
easy.

```
alias flushmem="echo 'flush_all' | nc localhost 11211"
```

## Reconfigure Screenshot Folder

COMMAND+SHIFT+4 provides an option to take screenshots, which are saved to the
Desktop with Mac OS X. Reconfigure your workstation to store screenshots
elsewhere.

```shell
$ defaults write com.apple.screencapture location ~/Pictures/screenshots/
$ killall SystemUIServer
```

## Display Hard Drive Icon on the Desktop

By default Mac OS X no longer displays the hard drive icon on the desktop. This
makes it difficult to traverse your hard drive in Finder, or check how much
total disk space you have left.

It is also annoying how finder displays all your files by default. Change this
to display your home folder instead.

1. In the Finder, choose **Preferences** from the **Finder** menu.
1. Under 'Show these items on the desktop' check the 'Hard Disks' box.
1. Under 'New Finder Window shows' select your home directory.

It's also useful to open the finder and drag the 'Macintosh HD' drive icon to
the sidebar of your Finder so that the root hard drive is available as a
"Favorite" shortcut.

## Configure Default Editor

Add the following to your shell configuration file (`~/.bashrc`, `~/.zshrc`,
etc), to configure your preferred text editor.

```
# Configure Textmate as Editor
export EDITOR="mate -w"

# Configure Sublime as Editor
export EDITOR='subl -n -w'

# Use VSCode as Editor
export EDITOR="code --wait"
```

This may require that you create a link to the executable for your text editor
in your path.

```shell
# Link Sublime Text 3
$ ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" /usr/local/bin/subl
```

You can also configure Git to use a specific text editor.

```shell
$ git config --global core.editor "code --wait"
```

## Install XQuartz

Newer versions of Mac OS X do not include the [X.org] X Windows
system. Some tests may require a frame buffer tool for headless testing, xvfb,
which is included with [XQuartz].

[x.org]: http://x.org/
[xquartz]: http://xquartz.macosforge.org/landing/
