---
myst:
  html_meta:
    description: Enable TPM-backed full disk encryption when you install Ubuntu Desktop to protect your data with your computer's security chip.
---

```{tags} Installation, Security
```

(encrypt-your-disk-with-tpm)=
# Encrypt your disk with TPM

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/installation/disk-encryption/encrypt-your-disk-with-tpm).
:::

Hardware-backed disk encryption protects the data on your disk using the Trusted Platform Module (TPM) chip. It encrypts your Ubuntu installation and your whole disk. Compared to traditional encryption methods such as LUKS, hardware-backed disk encryption can provide more convenience or more security, depending on your configuration.

To learn how this encryption works, see {ref}`hardware-backed-disk-encryption`.



## Enable the encryption during installation

You can enable hardware-backed encryption when you install Ubuntu Desktop. You cannot enable or disable it after installation.

To install Ubuntu with hardware-backed encryption:

1. Follow the instructions in {ref}`install-ubuntu-desktop` until {guilabel}`Disk setup`.

1. On the {guilabel}`Disk setup` screen, select {menuselection}`Erase disk and install Ubuntu --> Use hardware-backed disk encryption`.

    :::{important}
    **Back up your data.** In this setup, Ubuntu overwrites your whole disk. All files will be deleted on the device where you're installing Ubuntu.
    :::
    
1. Check if the installer reports any errors.

    Your system might not support all the required security features. In that case, the installer doesn't allow you to proceed with TPM/FDE, or it requires that you set a PIN or a passphrase. For more information, refer to {ref}`hardware-backed-disk-encryption-requirements`.

    In some cases, your system isn't configured for TPM/FDE but it's possible to reconfigure it. The Ubuntu installer suggests automated or manual actions to resolve this. Some actions might require you to reboot the system to apply the modifications in the firmware.

1. On the {guilabel}`Create your account` screen, set a secure password for all user accounts. Without an encryption passphrase, your data is only as safe as the weakest of the user passwords.

1. When the installation is done, the installer shows your recovery key for your encrypted disk.

    You can save the recovery key as a text file on another USB stick. You can also load the QR code with your phone or take a photo of the screen showing the recovery key.

    **Store it somewhere safe**, such as in a password manager.

    :::{important}
    If you lose your recovery key, you might lose access to your data in certain scenarios. While you're logged in, replace the existing recovery key as soon as possible. See {ref}`tpm-fde-get-a-new-recovery-key`.
    :::

1. After starting your new Ubuntu Desktop system, you can {ref}`configure a disk encryption PIN or passphrase <tpm-fde-set-passphrase>`.

## Configure the encryption after installation

Refer to {ref}`configure-hardware-backed-disk-encryption`.
