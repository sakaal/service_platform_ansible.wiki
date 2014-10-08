This document details the complete life cycle management (coming)
of access credentials to the application data archives.

Credential | Life&nbsp;span | Management | Used where; to:&nbsp;what&nbsp;purpose
---|:-:|---|---|---
Archives public key | Long (archival period) | Distributed to the clients | Used online on the hosts that produce application data archives; to:&nbsp;Encrypt the password files used for protecting the archives.
Archives private key | Long (archival period) | Generated manually and kept offline by service administrators | Used offline on a host where password files for the archives are decrypted before restoring application data; to:&nbsp;Decrypt the password files used for protecting the archives.
Backup client public keys | Short (client&nbsp;node) | Collected from the clients | Used offline on a host that has password files for archives to be restored; to:&nbsp;Encrypt the password files to be sent back to each client for restoring application data from the archives.
Backup client private keys | Short (client&nbsp;node) | Generated on each client | Used online on a host where application data is restored from archives; to:&nbsp;Decrypt password files to use for restoring application data from the archives.

### Archiving configuration management ###

The service platform has a configuration item for managing the
[archive keys](https://github.com/sakaal/service_platform_ansible/tree/master/roles/archive_keys).

### File naming convention ###

Note that most of the keys are deployed on different nodes.
The same location and naming conventions are nevertheless used for clarity.

#### Current keys ####

    (fqdn)_(label).(extension)

These may be symbolic links to the time-stamped key files.

    etc/pki/archives/archives-public.pem
    etc/pki/archives/archives-private.pem
    etc/pki/archives/client/guest.host.example.com_backup-client-public.pem
    etc/pki/archives/client/guest.host.example.com_backup-client-private.pem

#### All keys ####

    (fqdn)_(timestamp)_(label).(extension)

Example:

    etc/pki/archives/2013/20131231T0000Z_archives-public.pem
    etc/pki/archives/2013/20131231T0000Z_archives-private.pem
    etc/pki/archives/2013/client/guest.host.example.com_20131231T0000Z_backup-client-public.pem
    etc/pki/archives/2013/client/guest.host.example.com_20131231T0000Z_backup-client-private.pem
