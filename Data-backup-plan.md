# Backup strategy #

1. Security and confidentiality of personal data is inviolable.
1. Technical and organizational measures taken by the data controller
   to protect the personal data against accidental or unlawful destruction
   or accidental loss, alteration, unauthorized disclosure or access
   must be documented.
1. Any person acting under the authority of the data controller,
   including a processor, must not process the data except
   on documented instructions from the controller.
1. The design complexity of a service instance should be kept as simple and
   manageable as possible, without compromising information security and
   confidentiality, and especially considering automated disaster recovery.

### Data retention and archival ###

1. Data retention periods and policies must be documented.
1. Latest verified backup data must be retained
   for the lifetime of the service instance.
1. Personal data retention is subject to different local regulations.
1. During the service instance lifetime, archived versions of backup data
   may be retained for up to 5 years.
1. After the service instance termination, archived backup data
   may be retained for up to 5 years.
1. The relevant security credentials must be retained separately
   from the data that they protect.

### Objectives ###

1. A service instance must be operable and maintainable
   by a small team of amateur system administrators or
   by a single person having an adequate set of competencies.
1. The recovery time objective (RTO) is about one week.
1. The recovery point objective (RPO) is about two or three days.
1. The recovery consistency objective (RCO) within two or more
   interconnected service instances in the event of one suffering a disaster
   is 100% for all end user personal data.

### Service administrators ###

With the given constraints, there is no reasonable way to prevent a service
administrator, who has unlimited access to a service instance, from gaining
full access to the same data that is contained in the archives.
Therefore, this approach does not attempt to protect the archives from the
service administrators. People who use a service must be able to trust its
administrators.

Anyone with access to any of the archive data storage facilities and the
archives private key can restore data from the application data archives.
Only the service administrators are trusted with these credentials.

### Inverse requirements ###

* Currently, no RCO has been set for service administration, platform,
  infrastructure, and development environments.
* Continuous archiving and point-in-time recovery (PITR) are not required.
* Strong anonymity and plausible deniability are not required.

# Backup data preparation #

### Configuration data ###

The configuration management process maintains all host and application
configuration data under an external revision control service.

#### Public configuration data ####

Purpose | CMDB | URL
---|---|---
Administrative client system | admin_client_ansible | https://github.com/sakaal/admin_client_ansible
Service commons | service_commons_ansible | https://github.com/sakaal/service_commons_ansible
Service infrastructure | service_infra_ansible | https://github.com/sakaal/service_infra_ansible
Administrative access auto-configuration | bastion_ansible | https://github.com/sakaal/bastion_ansible
Service platform | service_platform_ansible | https://github.com/sakaal/service_platform_ansible
Continuous delivery | continuous_delivery_ansible | https://github.com/sakaal/continuous_delivery_ansible

#### Private configuration data (specific to a service instance) ####

Purpose | CMDB template | URL
---|---|---
Main inventory | com.example_main_ansible | https://github.com/sakaal/com.example_main_ansible
Administrative access&nbsp;control inventory | com.example_bastion_ansible | https://github.com/sakaal/com.example_bastion_ansible

### Application data archives ###

Each logical database is archived periodically to a separate file.
The file name contains the database name and a timestamp.

# Data protection #

[Archive keys](Archive keys) are covered by the
[administrative access plan](Administrative access plan).
The administrative access plan must observe the archival data retention periods
in relation to the credentials management life cycle.

![Diagram: Triple backup with crypto](img/Triple_backup_with_crypto.png)

### Asymmetric cryptosystem for data archive passwords ###

* An archive file is encrypted symmetrically using a strong password
  that is saved in a file.
* Asymmetric encryption is used for protecting the password file.

This system requires a [secure offline host](Secure offline host) for opening
the password files of archives to be restored. The backup client public keys
must be collected and transferred to the secure offline host that encrypts the
password files again for each client.

* The encrypted archive files can be kept online.
* Only the password files need to go through the secure offline host on restore.

Credential | Use
---|---
Archives public&nbsp;key  | is distributed to all clients for online encryption of archive password files on the client.
Archives private&nbsp;key | is kept offline for decryption of password files of archives to be restored.
Backup client public&nbsp;key  | are collected from the clients (upon restore) for offline encryption of archive password files to be transferred back to each client.
Backup client private&nbsp;key | are generated on the clients for online decryption of password files for data to be restored from archives on the client.

### Application data archive encryption ###

Encryption of application data archive files is performed on the
backup client nodes that are hosting the application or its database.

1. Generate a Base64-encoded strong random password for each archive file.
   Save the password in a separate file named after the archive,
   but with a different file name extension.
1. Use the generated password for symmetric encryption of the archive file.
   Indicate the encryption algorithm in the file name extension.
1. Shred the cleartext original archive file.
1. Encrypt the password file using the archives public key.
1. Shred the cleartext original password file.

### Application data restoration from archives ###

The following access credentials are needed:

* **Administrative client system** (ACS)
  * ACS file system encryption
  * ACS user account
  * ACS sensitive data management
    * Administrative access to the online service
* **Removable media** file system encryption
* **Secure offline host** (SECOH)
  * SECOH file system encryption
  * SECOH user account
  * SECOH secret data management
    * Archives private keys of the times when the archives were encrypted

Restoration of application data from encrypted archive files
requires the following steps:

1. Collect the encrypted password files of each archive to be restored.
   These are also called the *safe password files*.

1. Collect the backup client public keys from all the client nodes
   where the data is to be restored.

1. Transfer the safe password files and client keys to an ACS together with
   a map specifying which archive will be restored on which client node.

1. Copy the safe password files, client keys, and the map to removable media.

1. Bring the removable media to the secure offline host
   that has the archives private key.

1. Decipher the safe password files (on an encrypted file system).
   This produces the plaintext password files.

1. Encrypt the plaintext password files again to the public key of each client
   node according to the map. This produces the *client password files*.

1. Shred the plaintext password files on the offline host.

1. Copy the client password files and their destination client addresses
   to the removable media.

1. Shred the client password files on the offline host.
   (Leave them on the removable media only.)

1. Bring the removable media back to an ACS.

1. Transfer the client password files to their destination client nodes.

1. Shred the client password files on the ACS and on the removable media.

1. Transfer the symmetrically encrypted application data archives
   from the nearest archive storage location to each of the relevant
   destination client nodes to be restored.

1. Decipher the client password files using the backup client private key
   (on an encrypted file system) on the destination node.

1. Decipher the application data archives using the password files.

1. Shred the plaintext and client password files on the client node.

1. Restore the application data on the client nodes.

1. After the application data has been restored,
   delete the archive copies on the client node.

### Re-encryption (in the event of potential private key compromise) ###

Always use archival keys with a remaining validity period that
is significantly longer than the archive data retention period.
This avoids the need to re-encrypt the archives under normal conditions.

Existing archives may have to be re-encrypted under certain circumstances:

* If the archives private key was to expire
  before the archival period of the data.
* If the archives private key may have been compromised.
* If new means may be expected to emerge to compromise the currently
  effective cryptosystem before the end of the archival period.

The risk of unauthorized access to copies of the encrypted archives is
likely to occur. An encryption method that is currently considered secure
by cryptanalysis may become vulnerable due to future advances in technology.
In order to protect the confidentiality of personal data and the privacy of
people who may still be living, a recommended safety margin designed for
long-term data retention should apply.

#### Limitations ####

Re-encrypting archives is not effective in case a service administrator
no longer enjoys trust of the people whose personal data is archived.
An undependable person, having enjoyed administrative privileges, may
be in possession of a copy of the archives before the re-encryption,
and withhold the fact.

#### Procedure ####

With the current implementation, the re-encryption procedure is as follows:

##### Before processing #####

1. All remaining backup clients must have been changed to use a different key.
   Do not re-encrypt archives, if their key is still in use.
1. Any archive files that have passed their retention period must be securely
   erased.
1. Redundant copies must exist of the entire archives to the current key (that
   is going to be changed). In order not to lose redundancy, proceed one copy
   at a time. Do not process all the copies at the same time.
1. Verify the data integrity of at least two copies of the entire archives.
1. Check that the secure offline host has at least twice the size of the entire
   archive available in free local storage capacity. If the offline host does
   not have sufficient capacity, the processing may have to be split in batches.

##### Offline processing #####

1. Load a copy of the application data archives (that will be retained)
   to a secure offline host.
1. Verify the data integrity of the loaded copy.
1. Decipher the archives, one file at a time, generating a new random
   password for each, and encrypt them to the new keys.
1. Transfer the new archives back to an online ACS to be restored in the
   archival storage facilities.

##### Replacing of the old archives #####

In order not to lose redundancy, do these steps one copy at a time:

1. Another verified copy, old or new, of the entire archives must exist
   before processing this copy.
1. If the storage facility supports secure data erasure, issue that command
   to wipe this copy of the entire old archives. Otherwise, use whichever
   available method is the most appropriate.
1. Load the new archives back to the storage facility, in place where
   the old archives existed.

##### After processing #####

Every copy of the archives in existence (or no longer in existence) must
have been processed. Retaining any archives to the key that is now obsolete
would be an unacceptable security risk.


# Data storage locations #

Archive data storage providers are documented in the
[service catalog](Service catalog).

Physically secure storage is not required. All archived data is encrypted.

### On-site online data storage ###

On-site online data storage facilities reside with the primary site
hosting provider.

* The on-site backup service is configured to pull archive files
  from the client nodes.
* Alternatively, the **on-site backup service address** is
  configured for each node (or group) that
  has direct access to push the archive files to the service.

#### Backup proxy hosts ####

Access to the on-site backup service may be limited to backup proxy hosts.
Archives from other hosts are first aggregated on the backup proxy hosts.

* The backup proxies are configured to pull archive files from
  those client nodes that have no direct access to the on-site backup service.
* Alternatively, a **backup proxy service address** is configured
  for each node (or group) that does not have direct access
  to the on-site backup service, to push the archive files to the proxy host.
* The backup proxy hosts are backup client nodes with access
  to the on-site backup service.

### Off-site online data storage ###

Off-site online data storage facilities reside with
geographically diverse providers other than the primary site hosting provider.

* The off-site backup service is configured to pull archive files
  from the on-site backup service.
* Alternatively, the **off-site backup service address** is configured
  for an off-site backup agent node to transfer copies of the on-site
  archives to the off-site backup service.

### Off-site offline data storage ###

Off-site offline data storage facilities reside with the service administrators.

The service administrators keep offline copies of the archives and
their password files. Offline archives require physical access and therefore
offer complete protection from online threats, except at the point when the
offline copy is prepared or restored.

The off-site offline data may be kept on a
[secure offline host](Secure offline host).

# Data transfer protocols #

### Secure in-band channel ###

Encrypted archive files and their encrypted password files are transferred
from the backup clients to the on-site backup service over the SCP or SFTP
protocol either directly or via a backup proxy host.

The asymmetrically encrypted password files are transferred to administrative
client systems to be stored offline.

The on-site backup service and/or the backup clients are configured for
SSH public key authentication to allow non-interactive access.

### Secure out-of-band channel ###

The service administrators can connect to the off-site archives
out-of-band with regard to the service instance.
Other backup related channels are currently in-band.

The hosting provider does not count internal traffic between the
service nodes and the on-site archives towards traffic quotas.

### Physical delivery ###

The offline archives kept by the service administrators require
physical delivery of removable media or a storage device to an online node
when preparing or restoring the archives.

# Disaster recovery #

The service has been designed from ground up to be recoverable.
Disaster recovery procedure is the same as the
[service&nbsp;deployment&nbsp;process](Service deployment)
with the latest verified data from the archives.

1. Reinstantiate configuration data from the CMDBs.
1. Restore application data from the archives.

### Backup infrastructure locations ###

Hosting providers are documented in the [service catalog](Service catalog).

* Alternative availability zone
* Alternative hosting provider

## References ##

* http://en.wikipedia.org/wiki/Data_archive
* http://en.wikipedia.org/wiki/Data_retention
* http://en.wikipedia.org/wiki/Disaster_Recovery
* http://en.wikipedia.org/wiki/Recovery_consistency_objective
* http://en.wikipedia.org/wiki/Recovery_point_objective
* http://en.wikipedia.org/wiki/Recovery_time_objective
* http://en.wikipedia.org/wiki/Seven_tiers_of_disaster_recovery
* http://www.enisa.europa.eu/activities/identity-and-trust/library/deliverables/recommended-cryptographic-measures-securing-personal-data

### How-tos ###

* http://blog.altudov.com/2010/09/27/using-openssl-for-asymmetric-encryption-of-backups/
* http://christophersu.net/2012/encrypt-archives-gpg-openssl/
