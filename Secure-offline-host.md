A *secure offline host* (SECOH) is a high-security computing node
for the storage and processing of confidential data.
The secure host comprises a *main unit* and a set of detachable
*memory devices* that are equally critical to the overall system security.

### Objectives ###

* A best practice for secure, decentralized, peer-to-peer service
  administration, independent of a central authority
* Based on open source software and commodity hardware
* Accessible cost, suitable for a limited budget
* As simple as possible, assuming that the user is
  a security conscious system administrator

The intended primary use of the secure host is described
in the following documents:

* [Administrative access plan](Administrative access plan)
* [Data backup plan](Data backup plan)
* [Archive keys](Archive keys)
* Document safe (coming)

## Preparing a secure offline host ##

### Prerequisites ###

1. A computer with a removable media drive (also a keyboard and a display);
   for example, a personal notebook computer
1. An [ACS](https://github.com/sakaal/admin_client) with a compatible removable
   media drive
1. One or more compatible removable memory devices;
   for example, a Micro SD chip or a USB drive
1. One or more conventional hard drives and means of connecting them;
   for example, a compatible external HDD docking station or enclosure,
   or internal drive bays

### Suitable storage devices ###

Use conventional hard drives for memory paging (swap space) and encrypted
file systems.

Simple deletion of files from flash memory devices does not erase stored files.
They can be recovered with the aid of recovery software.
Wear leveling technology used in modern flash memory devices may prevent
file shredding software from effective operation.

See: Wikipedia on [shred limitations](http://en.wikipedia.org/wiki/Shred_%28Unix%29#Limitations)

### Installation ###

1. Obtain an open source operating system image.

1. Have storage volume imaging software available.

1. Write the image to a removable media.

1. Boot the machine from the image and install the operating system.

1. Configure the operating system manually using the standard installer.
   * Set up file system encryption.
   * Also the swap space must be encrypted.

1. Set a strong passphrase for file system encryption and a strong password
   for the default user account.
   * Generate the passwords either manually or with a TRNG; for example,
     using the haveged entropy daemon on the ACS.

1. Configure a minimal environment with as few services and software
   packages as possible.

1. Install at least some UTF-8 locale.

1. Set a host name that does not disclose confidential information,
   for example a randomly generated name.
   * This makes it harder to associate the machine with the service instance
     in case it falls in wrong hands.

1. Set GPU memory to minimum. A high-security machine does not need a GUI.

1. Enable the Secure Shell daemon (SSH server).

1. For occasional physically isolated local network access:
   * Authorize the public keys of your SSH client machine
     for access to the secure offline host.
   * Prevent interactive boot.
   * Require boot password for single user mode.
   * Disallow SSH password authentication.
   * Disallow root SSH access.
   * Refer to the service infrastructure configuration items for
     [administrative access](https://github.com/sakaal/service_infra_ansible/blob/master/roles/admin_access/tasks/main.yml)
     for detailed instructions on how to secure the host.
     Note that the same steps may be performed differently
     on different operating systems.

1. Set the following banner for SSH login and restart the SSH server:

        SECURE OFFLINE HOST - ACCESS ONLY FROM WITHIN AN ISOLATED NETWORK

1. Synchronize the clock. Some security protocols may rely on correct time.
   * The clock may drift. Be prepared to synchronize it again later.

1. Install an offline package manager to allow offline software updates
   and installations.
   * After the installation has completed, generate a signature for
     later offline updates.

1. Produce a list of installed software packages for later reference.

1. See the [administrative access plan](Administrative access plan)
   for instructions on how to create an encrypted storage volume
   for sensitive data management.
   * You can use the same instructions to create a similar image
     on the offline host.
   * Please keep in mind that the secret data on the offline host
     is more security-critical than the sensitive data on the ACS. 

## Backing up a secure offline host ##

Backup copies of secret data stored on the secure offline host may only be made
on encrypted memory devices that have not and never will be connected to any
device that may have been or might become connected to the Internet or any
wireless network.

Use of secure backup media is permitted on hosts permanently contained within
private, physically isolated wired networks that the service administrator can
personally guarantee to be secure.

Keys to secure backup media are kept in the document safe.

## Disposal of digital media ##

Try to dispose of old storage devices while they are still functional.
This allows shredding the entire contents of the device before it's passed
on to a disposal service.

If you have followed the instructions and used only encrypted file systems,
after having shred the data, you may sell the still functioning drive
or dispose it.

Non-functioning drives and all flash memory devices must be properly disposed
of, if they may have contained confidential, sensitive or personal data.

See:

* http://serverfault.com/questions/3854/how-do-i-destroy-a-hard-disk
