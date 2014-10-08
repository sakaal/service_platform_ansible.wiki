This document details the complete life cycle management (coming)
of access credentials to the application data archives.

Credential | Life&nbsp;span | Management | Used where | Purpose
---|:-:|---|---|---
The backup service public key | Long (archival&nbsp;period) | Distributed to the clients | online on the hosts that produce application data archives | Encrypt the password files used for protecting application data archives.
The backup service private key | Long (archival&nbsp;period) | Generated manually and kept offline by service administrators | offline on a host where password files for the archives are decrypted before restoring application data | Decrypt the password files used for protecting application data archives.
Backup client public keys | Short (client&nbsp;node) | Collected from the clients | offline on a host that has the password files for archives to be restored | Encrypt password files to be sent back to each client for restoring application data from archives.
Backup client private keys | Short (client&nbsp;node) | Generated on each client | online on a host where application data is restored from the archives | Decrypt password files to use for restoring application data from archives.

### File naming convention ###

Note that most of the keys are deployed on different nodes.

#### Current keys ####

    (fqdn)_(label).extension

These may be symbolic links to the time-stamped key files.

    archives/keys/backup-service-public.pem
    archives/keys/backup-service-private.pem
    archives/keys/clients/guest.host.example.com_backup-client-public.pem
    archives/keys/clients/guest.host.example.com_backup-client-private.pem

#### All keys ####

    (fqdn)_(timestamp)_(label).extension

    archives/2013/keys/20131231T0000Z_backup-service-public.pem
    archives/2013/keys/20131231T0000Z_backup-service-private.pem
    archives/2013/keys/clients/guest.host.example.com_20131231T0000Z_backup-client-public.pem
    archives/2013/keys/clients/guest.host.example.com_20131231T0000Z_backup-client-private.pem
