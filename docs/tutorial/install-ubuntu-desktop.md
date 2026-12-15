---
myst:
  html_meta:
    description: Install Ubuntu Desktop 26.04 LTS on your laptop or PC from a USB stick using the graphical installer, including disk setup and encryption.
sequential_nav: both
---

```{tags} Installation
```

(install-ubuntu-desktop)=
# Install Ubuntu Desktop

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/tutorial/install-ubuntu/install-ubuntu-desktop).
:::

<!--
Original source: <https://discourse.ubuntu.com/t/install-ubuntu-desktop/25312/>
Original author: Oliver Smith <oliversmith@canonical.com>
-->

In this tutorial, we'll download and install Ubuntu Desktop 26.04 LTS on your laptop or PC.

If you've never installed an operating system, don't worry: Ubuntu makes the process very easy. You'll encounter a guided installer that will ask you a couple of questions. Whenever you're not sure what to pick, you can just select the default option, which ensures that you end up with a fully usable Ubuntu installation. No deep technical knowledge is required.

What you'll need:

* A laptop or PC with at least 25GB of storage space.

* A flash drive, 8GB or above recommended.


## Will Ubuntu work on my computer?

While Ubuntu works on a wide range of devices, it's best to use a device listed on the [Ubuntu certified hardware](https://ubuntu.com/certified?q=&category=Laptop&category=Desktop&limit=20) page. These devices have been tested and confirmed to work well with Ubuntu.

If you can't see your device there, you can always just {ref}`try-ubuntu-desktop` and check if everything works as expected.

```{include} /reuse/apple-silicon-disclaimer.txt
```

For guidance on installing Ubuntu on platforms based on architectures other than x86 (including **ARM** or **RISC-V** boards, such as **Raspberry Pi**), see {external+hw:doc}`index`.


(installation-back-up-your-data)=
## Back up your data

If you're installing Ubuntu on a PC or laptop that you've used previously, back up your data before you start the installation:

* Move any **files** that you want to keep to another storage device, such as an external disk or a USB drive.

* To back up your **web browser**, connect your browser to an online account, such as a Firefox account or a Google account. After the Ubuntu installation, your browser synchronizes your data when you log into your account. Note that the Safari browser doesn't work on Ubuntu.

Back up your files from the **USB flash drive**. The drive will be erased.


<!--
The docs/reuse/boot-ubuntu-from-usb.txt file is reused between the live system tutorial and the installation tutorial.
-->
:::{include} /reuse/boot-ubuntu-from-usb.txt
:::


## Follow the installer

The Ubuntu Desktop installer opens.

1. Choose your language.

    ![The Choose your language page](/images/installer/choose-your-language.png)

1. Select any accessibility settings that your require.

    ![The Accessibility page](/images/installer/accessibility.png)

1. Select your keyboard layout.

    ![The Keyboard layout page](/images/installer/keyboard-layout.png)

1. Connect to your network.

    This allows Ubuntu to download updates and third party drivers, such as NVIDIA graphics drivers, during installation.

    ![The Internet connection page](/images/installer/internet-connection.png)

    The network connection is optional. If you can't connect, the Ubuntu installation will still work.

1. The installer gives you the choice to try or install Ubuntu.

    If you click {guilabel}`Try Ubuntu`, you can preview Ubuntu without making any changes to your PC. You can use the preview to test if your hardware works correctly with Ubuntu. You can then return to the installer menu at any time by clicking the {guilabel}`Install Ubuntu` shortcut on the desktop.

    ![The Try or install Ubuntu page](/images/installer/try-or-install-ubuntu.png)

    To proceed, click {guilabel}`Install Ubuntu`.

:::{warning}
Some PCs use Intel RST (Rapid Storage Technology), which is not supported by Ubuntu. If this is the case, you won't be able to proceed with the installation unless you disable RST on your machine.

If you encounter this alert, see {ref}`reconfigure-windows-to-use-ahci` to resolve the issue. To learn more, see {ref}`intel-rst-during-ubuntu-installation`.
:::


## Type of installation

Here, you can select how you want to be guided through the installation and what software you want to install.

1. Choose between an interactive and automated installation.

    The **interactive** option is the standard route for most users.

    With the **automated** installation options, advanced users can define their installation beforehand to standardize multiple systems and add further customization. These options require you to load a configuration file from another USB stick, from a web server or from the [Landscape](https://ubuntu.com/landscape) administration tool. An example tutorial for an automated installation is available at [Getting started with Autoinstall on Ubuntu Desktop 24.04 LTS](https://blog.local-optimum.net/getting-started-with-autoinstall-on-ubuntu-desktop-24-04-lts-147a1defb2de).

    ![The Type of installation page](/images/installer/type-of-installation.png)

    In this tutorial, we'll follow the **interactive** installation.

1. Choose between the {guilabel}`Default selection` and {guilabel}`Extended selection` options.

    The default installation comes with the basic essentials to get started, which you can then expand on after install using the App Center. The extended selection contains additional office tools and utilities.

    You can always install all these applications later if you have an internet connection.

    ![The Applications page](/images/installer/applications.png)

1. Here, you can install third-party software. It can improve device support and performance (for example, NVIDIA graphics drivers) and adds support for additional media formats.

    We recommend that you enable both options.

    ![The Optimise your computer page](/images/installer/optimise-your-computer.png)


## Disk setup

Select how Ubuntu should be installed on the disk:

* If you'd like Ubuntu to be the only operating system on your hard drive, select {guilabel}`Erase disk and install Ubuntu`. This is the easiest option.

* {guilabel}`Manual installation` is intended for expert users.

* If your device currently has another operating system installed, you also have the options to install Ubuntu alongside that system.

![The Disk setup page](/images/installer/disk-setup.png)

Let’s take a moment to review all of the above options in detail.

### Erase disk and install Ubuntu

If you select this option, Ubuntu takes up the entire disk space on the selected drive.

If your PC has multiple hard drives, you can select where Ubuntu is installed. This option allows you to install Ubuntu alongside an existing OS as long as they each have their own drive.

:::{warning}
Ensure that you're selecting the right drive in this case.
:::

### Encrypt your data

If you want to encrypt your data, you can enable disk encryption after you select the {guilabel}`Erase disk and install Ubuntu` option:

![The Encryption and file system page](/images/installer/encryption-and-file-system.png)

Select a disk encryption method:

- {guilabel}`Encrypt with a passphrase` is the recommended encryption option.

- {guilabel}`Use hardware-backed encryption` is a more convenient encryption method that only works on recent PCs.

    See {ref}`hardware-backed-disk-encryption`.

- Other encryption options are available when you click {guilabel}`Advanced options`.

    See {ref}`advanced-disk-setup-features`.

Depending on which encryption you've selected, the installer might ask you to create a passphrase that you'll need to enter during every system startup to unlock the disk.

![The Disk passphrase page](/images/installer/disk-passphrase.png)

:::{warning}
Keep your passphrase safe and don't lose it. Write it down and store it in a safe place outside of your local system. **You won't be able to recover your data without the password.**
:::

### Manual partitioning

Manual partitioning is designed for **advanced users** who want to create a specific configuration for their use case. If that's you, we assume that you know what you're doing and that you're comfortable with the installer interface.

Here, you can see all existing drives and partitions. You can create and manage new partition tables and configurations.

![The Manual partitioning page](/images/installer/manual-partitioning.png)

If the interface doesn't make sense, we recommend that you pick one of the automated disk setup options instead.

### Installing Ubuntu alongside another operating system

If you select this option, you'll be able to select the drive where you want to install Ubuntu and the amount of disk space that you'd like Ubuntu to use. The available space is limited by the size that the files on the disk occupy. Ubuntu will preserve all existing files.

This view automatically selects the largest partition on the drive. For more control, you can switch to the {guilabel}`Manual partitioning` option.

![The Install Ubuntu alongside other partitions page](/images/installer/install-ubuntu-alongside-other-partitions.png)

### Alert: Windows BitLocker is enabled

If your device has Windows BitLocker Drive Encryption enabled, the installer can't access the encrypted Windows installation. Because of that, it can't install Ubuntu safely alongside Windows.

<!--
If the installer detects BitLocker, it points you to the help.ubuntu.com/bitlocker URL.

This is a redirect to the last page of the installation tutorial, which explains BitLocker.

The redirect is configured in the .htaccess file in the Help repository:
https://code.launchpad.net/~ubuntu-core-doc/help.ubuntu.com/help.ubuntu.com
-->

![The BitLocker is enabled page](/images/installer/bitlocker-is-enabled.png)

You can either erase Windows and replace it with Ubuntu, or you can disable BitLocker and install Ubuntu alongside Windows. To disable BitLocker, see {ref}`turn-off-bitlocker-in-windows`. To learn more, see {ref}`bitlocker-during-ubuntu-installation`.

Alternatively, you can install Ubuntu to a separate, unencrypted disk if it's available on the system.


## User and password

On this screen, enter your name and pick a name for your computer as it will appear on the network. Enter your user name and a strong password.

You can choose to log in automatically or require a password. If you use your device while traveling, it's recommended to keep {guilabel}`Require my password to log in` enabled.

![The Create your account page](/images/installer/create-your-account.png)


## Select your timezone

Select your location and timezone from the map screen. Ubuntu can detect your location automatically if you're connected to the internet.

![The Select your timezone page](/images/installer/select-your-timezone.png)


## Ready to install

Here, you can see a summary of your installation configuration. Review  your setup before clicking {guilabel}`Install`.

![The Ready to install page](/images/installer/ready-to-install.png)

:::{note}
If you choose to import an autoinstall configuration at the start of the installation process, the installer takes you directly to this screen to confirm that your configuration is correct.
:::

Once you proceed, Ubuntu begins the installation process.


## Complete the installation

Sit back and enjoy the slideshow as Ubuntu installs in the background.

![The installation slideshow](/images/installer/slideshow.png)

Alternatively, you can watch a detailed output of the installation process by clicking the icon in the lower right corner of the window.

When the installation has completed, the installer prompts you to restart your machine. Click {guilabel}`Restart Now`.

![The Installation complete page](/images/installer/installation-complete.png)

When you restart, Ubuntu asks you to remove your USB flash drive from the device. Then, press {guilabel}`Enter`.

![The Remove the installation medium prompt](/images/installer/remove-the-installation-medium.png)


## Your new system is starting

Enter your disk encryption passphrase if you created one.

![The disk passphrase prompt](/images/installer/unlock-disk.png)

At the login screen, enter your user name and password.

![The Ubuntu login screen](/images/installer/login-screen.png)

And that’s it. Welcome to your new Ubuntu Desktop!

![The Ubuntu 26.04 desktop](/images/installer/ubuntu-26-04-desktop.png)

The Initial Setup app will help you with some additional setup options:

* Enabling location services.

* Opting into sending device information to Canonical to help improve Ubuntu.

    By default, Canonical doesn’t collect device information.

* Customizing the color scheme.

* Downloading additional apps from App Center.


## Don't forget to update

It’s always good practice to ensure your system is up to date, especially after a fresh install.

The easiest way to do this is via the **Software Updater** app. Search for Software Updater via the app menu (the Ubuntu icon in the bottom corner of your screen). It will check for updates and apply them.

![The Ubuntu Software Updater](/images/software-updater.png)

You can also update Ubuntu using the terminal:

1. Press {kbd}`Ctrl+Alt+T` to bring up a Terminal window.

1. Type in:

    ```{terminal}
    :copy:
    :user:
    :host:
    :dir:
    sudo apt update
    ```

    You will be prompted to enter your login password.

    This will check for updates and tell you if there are any that need applying.

1. To apply any updates, type:

    ```{terminal}
    :copy:
    :user:
    :host:
    :dir:
    sudo apt upgrade
    ```

1. Type **Y**, then press {kbd}`Enter` to confirm to finish the update process.

For details, see [Updating the system with APT](https://documentation.ubuntu.com/server/tutorial/managing-software/#updating-the-system-with-apt) in the Ubuntu Server documentation.

## You've installed Ubuntu

We hope you enjoy your new desktop.

If you backed up your data, you can now move them back into Ubuntu. If you backed up your web browser account, log in to synchronize your data.

Keep your system safe. Consider enabling [Ubuntu Pro](https://ubuntu.com/pro) in the Security Center to receive extended security updates. Ubuntu Pro is free for personal use on up to 5 machines.

If you have any issues, please contact us via the [Ubuntu Discourse](https://discourse.ubuntu.com/).

You can also read the latest news about Ubuntu Desktop on the [Ubuntu Blog](https://ubuntu.com/blog/desktop).

If you need to run both Ubuntu and Windows, you can [install Ubuntu on Windows Subsystem for Linux (WSL)](https://documentation.ubuntu.com/wsl/stable/).
