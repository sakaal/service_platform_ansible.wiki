This document details the complete life cycle management (coming)
of access credentials to the application data archives.

Credential | Life&nbsp;span | Management | Used where; to&nbsp;what&nbsp;purpose
---|:-:|---|---|---
Archives public key | Long (archival period) | Distributed to the clients | Used online on the hosts that produce application data archives; to&nbsp;encrypt the password files used for protecting the archives.
Archives private key | Long (archival period) | Generated manually and kept offline by service administrators | Used offline on a host where password files for the archives are decrypted before restoring application data; to&nbsp;decrypt the password files used for protecting the archives.
Backup client public keys | Short (client&nbsp;node) | Collected from the clients | Used offline on a host that has password files for archives to be restored; to&nbsp;encrypt the password files to be sent back to each client for restoring application data from the archives.
Backup client private keys | Short (client&nbsp;node) | Generated on each client | Used online on a host where application data is restored from archives; to&nbsp;decrypt password files to use for restoring application data from the archives.

### Archival configuration management ###

The service platform has a configuration item for managing the
[archive keys](https://github.com/sakaal/service_platform_ansible/tree/master/roles/archive_keys).

### Archives private key ###

An archives private key is expected to protect long-term retention of personal
data of other people. Even if the intended retention period was limited to only
a few years, the risk of unauthorized access necessitates an assumption of a
longer-than-intended period.

The archives private key is a secret to only be disclosed to the service
administrators (who are usually private individuals).

#### Order for disclosure ####

Always cooperate with authorities and agencies acting within their legal
authority. Any situation requiring official intervention must be managed case
by case. In case of different opinions, seek common ground and, if necessary,
legal advice.

In the event of an official order compelling disclosure, a service administrator
should negotiate the *minimum necessary disclosure* with relevant authorities.
Only the minimum subset of data necessary to satisfy the request should be
handed over. Authorities should not need a key to a blanket collection of data
of several people who may be unrelated to the case.

#### Creating an archives key pair ####

A service administrator generates a new archives key pair on a
[secure offline host](Secure offline host).

Perform the following steps as the `root` user (or using `sudo`)
on the secure offline host.

Make the archival keys directory:

    mkdir -p /etc/pki/archives
    cd /etc/pki/archives

Generate the archives private key:

    openssl genpkey -algorithm RSA\
     -out archives-private.pem -outform PEM\
     -pkeyopt rsa_keygen_bits:15360\
     -pkeyopt rsa_keygen_pubexp:65537

Generating a long RSA private key may take a relatively long time.
Here are some examples to help planning:

Modulus/bits | Device model          |   Time/min   | Year
------------:|-----------------------|:------------:|-----:
       15360 | Lenovo ThinkPad T530  | 84 s – 4 min | 2014
       15360 | Raspberry Pi Model B+ |     86 min   | 2014

Generate the archives public key:

    openssl rsa -in archives-private.pem -out archives-public.pem -outform PEM -pubout

Apply the creation timestamp according to the file naming convention.
The private key file is used as reference for both to get a matching timestamp.

    mv archives-public.pem `date -u +%Y%m%dT%H%MZ -r archives-private.pem`_archives-public.pem
    mv archives-private.pem `date -u +%Y%m%dT%H%MZ -r archives-private.pem`_archives-private.pem

Create a subdirectory for the time-stamped keys according to the file naming
convention:

    mkdir `date -u +%Y`

Move the time-stamped keys to the subdirectory and create the symbolic links
according to the naming convention. 

    sudo ln -s 2014/20141008T1501Z_archives-private.pem archives-private.pem
    sudo ln -s 2014/20141008T1501Z_archives-public.pem archives-public.pem

Copy the public key to the relevant
[configuration item](https://github.com/sakaal/com.example.main_ansible/blob/master/group_vars/all)
in the main configuration repository.

The configuration item for
[key parameter default values](https://github.com/sakaal/service_platform_ansible/blob/master/roles/archive_keys/defaults/main.yml)
is managed under the service platform CMDB.

### File naming convention ###

Note that most of the keys are deployed on different nodes.
The same location and naming conventions are nevertheless used for clarity.

#### Current keys ####

    (fqdn)_(label).(extension)

These may be symbolic links to the time-stamped key files:

    etc/pki/archives/archives-public.pem
    etc/pki/archives/archives-private.pem

Only the current client keys are needed:

    etc/pki/archives/client/guest.host.example.com_backup-client-public.pem
    etc/pki/archives/client/guest.host.example.com_backup-client-private.pem

#### All keys ####

Historical archives keys may be needed for access to old data.

    (fqdn)_(timestamp)_(label).(extension)

Example:

    etc/pki/archives/2013/20131231T0000Z_archives-public.pem
    etc/pki/archives/2013/20131231T0000Z_archives-private.pem

## References ##

* https://www.enisa.europa.eu/activities/identity-and-trust/library/deliverables/algorithms-key-sizes-and-parameters-report
