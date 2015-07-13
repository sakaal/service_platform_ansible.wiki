### Objectives ###

The purpose of an administrative access plan is
to ensure that the people who administer a service instance:

* Know and can contact each other
* Know all the related services and applications
* Know how data is backed up and restored
* Have the relevant access credentials and addresses

## Service administrators ##

The service administrators must have personal PGP/GPG keys.

* The GNU Privacy Handbook:
  [Chapter 1. Getting Started](https://www.gnupg.org/gph/en/manual.html#INTRO)
* Fedora Project Wiki:
  [Creating GPG Keys](https://fedoraproject.org/wiki/Creating_GPG_Keys)

The trusted GPG public keys must be listed in the main configuration inventory
that is private to a service instance. The list of
[trusted GPG keys](https://github.com/sakaal/com.example_main_ansible/blob/master/group_vars/all)
is also the authoritative list of service administrators.

The following details are required for each administrative contact:

* Full name
* Email address
* Phone number (preferably capable of receiving SMS text messages)
* Home location (at least time zone)
* GPG key fingerprint
* GPG key creation date

Both the name and the email address of a service administrator
must appear in the GPG key user ID string.

## Administrative access ##

Administrative access is defined per service or per application.

* [Service catalog](Service catalog)
* [Application portfolio](Application portfolio)

Service administrators ensure that all the required access credentials
are up to date and securely in place.

* The configuration database encryption password is kept in a text file
  in the ACS user home directory.
* Other keys that are shared between service administrators and
  configuration management nodes are kept in the sensitive data file system.
* The naming convention for credential files is designed for
  key management automation and must be followed exactly.

How to obtain access credentials for each purpose is listed here
in the order they are needed in case of disaster recovery:

1. Password manager database access credentials
1. Configuration database encryption password
1. ACS access credentials
1. Secure offline host access credentials
1. Application data [archive keys](Archive keys)
1. X.509 cryptographic certificates (coming) and related passphrases
1. SSH PKI keys
1. Various superuser passwords (coming)

### Password manager database access credentials ###

The current password manager database is kept on the
[ACS](https://github.com/sakaal/admin_client_ansible).

The key file should be kept on removable media that is only connected to the ACS when used.

Backups of the password manager database, its master password, and key file
are kept in the document safe.

### Configuration database encryption password ###

The Ansible Vault password is kept on the
[ACS](https://github.com/sakaal/admin_client_ansible)
as a single line of text in file:

    ~/.vault_pass.txt

This password is shared between service administrators.

### Secure offline host ###

Every service administrator needs a [secure offline host](Secure offline host)
for the safekeeping of cryptographic secrets and processing of confidential data.
Each secure offline host is for the personal use of one person only.

### Sensitive data management ###

Most keys are managed on a small LUKS / AES-256 encrypted file system image
(`sensitive_data.img`) protected with strong random passphrases.
The encrypted volume is backed up in geographically diverse locations
and offline on removable media. It can be quickly deployed on an ACS,
where it is temporarily opened and loop mounted, to serve as the sensitive
data source during secret credentials deployment.﻿

Service administrators may use either personal (recommended)
or shared copies of the sensitive data volume.

* LUKS encrypted volumes may have up to eight passphrases (key-slots).
  At least one slot must be reserved to allow administrators change
  their passphrase.
* The sensitive data volume
  [initialization script](https://github.com/sakaal/admin_client_ansible/blob/master/roles/sensitive_data/templates/init_sensitive_data.j2)
  is managed under the ACS CMDB.

#### Sensitive data file system hierarchy ####

    accounts/                      # Various human readable access credentials and other data
            <account-id>/
    
    archives/restore/              # Archive password files encrypted to backup client public key
            jenkins_ci_guest.host.example.com_2014-10-04T0413Z.pass.client
    
    bastion/                       # SSH keys with read-only access to the bastion configuration repository
            com.example_bastion_deployment-2014-09-27_id_rsa
            com.example_bastion_deployment-2014-09-27_id_rsa.pub
    
    etc/ansible/vars/              # Configuration management access to service infrastructure and platform
            admin_access.yml
            dynect.yml
            hetzner.yml
    
    etc/pki/tls/certs/             # X.509 certificates
            _.example.com-crt.pem  # a symbolic link to the currently valid certificate
            _.example.com-crt_20140830T142931Z.pem
    
    etc/pki/tls/private/           # X.509 private keys
            _.example.com-key.pem  # a symbolic link to the currently valid key
            _.example.com-key_20140830T142931Z.pem
                                    
    etc/ssh/
            ssh_config             # SSH bastion host configuration

### Secret data management ###

Any of the following credentials allows almost unlimited access
to a service instance and/or most of its data.
These must be kept offline in a safe location,
usually on a [secure offline host](Secure offline host)
and/or in a physical safe.

Passphrases of secret keys must be kept separately from the keys that they
are protecting; for example, if a private key is on the secure offline host,
then the passphrase may be kept on paper in a separate
[document safe](Document safe).

* The password manager database, master password, and key file
  (unlimited access to a service instance)
* The configuration database encryption password (unlimited access to
  protected configuration data)
* Bastion configuration signing GPG private keys and their passphrases
  (unlimited access to a service instance)
* The sensitive data file system encryption passphrase (unlimited access
  to a service instance)
* The archives private key (unlimited access to the application data archives
  of a service instance)

Certain highly sensitive data, for example end user passwords
and one-time password (OTP) lists, are further protected by
adaptive one-way functions even in case the secret credentials
of a service administrator were compromised.

### Security protocols ###

#### DNS Security Extensions (DNSSEC) ####

The management DNS zone is DNSSEC-enabled.

* ACS must have their local DNSSEC-validating resolver enabled at all times.

#### SSH access ####

* **Deployment keys** are SSH private keys that may be deployed
  on any managed node for read-only access to a repository.
* Other SSH private keys are kept only on the machines where they are created.
* Authorized SSH public keys are deployed on all managed nodes.

#### SSH host keys ####

* The service infrastructure provisioning process automatically updates
  the relevant DNS SSHFP records to manage the SSH host keys.
* The known host keys of some external services must be manually configured
  in the main configuration inventory.
    * Bastion inventory repository host

#### GnuPG (OpenPGP) ####

GPG keys are currently used for:

* Verifying RPM packages
* Signing bastion configuration changes

### Bastion host configuration ###

* Defines which network source addresses and destination ports are authorized
  to pass through the firewall.

The bastion host configuration is kept in separate repositories, one of which
is for public configuration items and others private to a service instance.
Read-only access to the private bastion repository is granted to a bastion
deployment key that is deployed on all bastion hosts.

Bastion hosts check the repository every few hours for changes. The changes
are applied automatically provided they are GPG-signed with a trusted key.