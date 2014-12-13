A comprehensive list of instructions on
how to deploy a new managed service instance.

TODO: Provide links to more detailed instructions on each step
and to the related automation scripts.

### Objectives ###

* Provide an overview to allow for designing and simplifying
  the service transition process itself.
* Provide an assessment of the level of service maturity, step by step. 
* Document decisions on the desired level of automation, step by step.
* Allow resource planning and investment decision support
  for people considering deployment of the service.
* Allow detailed advance planning of the deployment of a service instance
  from the start to launch.

### Legend

Code|Description
----|-----------
 |Unspecified
N|Manual. Not to be automated.
M|Manual
A|Fully automated
P|Partially automated

## Process steps

### Preparatory steps

Status|Task
------|----
M|Establish a configuration management wiki for the service instance. Fork the service instance progenitor wiki.
N|Nominate the people responsible for administering the service. Record the names and contact details of the service administrators in the [administrative access plan](Administrative access plan). A single person can administer a service instance alone, or with a team of peers.
M|Every service administrator must prepare a [document safe](Document safe).
P|Every service administrator must prepare a [secure offline host](Secure offline host).
P|Every service administrator must prepare an [administrative client system](https://github.com/sakaal/admin_client_ansible).
M|Have the service administrators provide strong authentication credentials and sign their commitment to the people who subscribe to the managed service. Signed records of the administrative credentials must be loaded to the service before it can reach initial operational capability.
M|Plan [backup strategy](Data backup plan) first. Disaster recovery begins with the backups.
M|Choose the backup storage providers and record them in the [service&nbsp;catalog](Service catalog).
M|Produce the backup access credentials and keep them secure.
M|Choose the service instance configuration source repository (git) and configuration management (Ansible) nodes.
M|Prepare the service hosting plan and configuration information (answers to this list).
M|Choose a hosting provider.
M|Choose a domain name registrar and managed DNS provider with DNSSEC support.
M|Choose and acquire the [domains](Domains) and plan their subdomains.

### Deployment steps

Status|Task
------|----
M|Register a domain name for the service instance (or reserve a subdomain under an existing domain name). You may use another domain name for configuration management access or set it up under the same domain.
M|Choose a certificate authority and obtain cryptographic certificates for the service instance. You may need separate certificates for configuration management access.
P|Prepare hosting provider networking and infrastructure (private networks, CIDR blocks, etc.).
 |Choose software repository locations (mirrors): Maven, RPM (CentOS, EPEL)
P|Prepare hardware virtualization (hypervisors).
 |Set up forward and reverse DNS for the service hosts.
P|Launch the service host instances.
A|Install and configure host OS's.
A|Set up host networking and static IP addresses.
A|Configure host management access (SSH server, SSHFP).
A|Security harden the hosts and their networking.
A|Configure host updates.
A|Install X.509 certificates.
 |Install PGP / GnuPG keys on the hosts.
A|Install and configure the database server.
A|Install and configure MTA / SMTP services (and DKIM).
A|Install and configure malware scanning and unsolicited mail filtering.
A|Install and configure web application servers.
 |Configure any HTTP reverse proxy and/or load balancing in front of the application servers.
 |Install and configure a serial GSM modem (or SMS API).
 |Obtain the web application distribution packages and verify digital signatures.
 |Set up reCAPTCHA site credentials.
A|Deploy the web applications.
 |Configure backups.
 |Start the web services.
P|Set up offline TRNG secrets (OTP lists) generation devices, secure printing services and stationery.

### Testing steps

Status|Task
------|----
 |Run smoke tests.
 |Configure payment providers integration.
 |Run backup and disaster recovery test procedure.
 |Configure host monitoring.
 |Perform security audit.
 |Run the acceptance test suite.

### Go live steps

Status|Task
------|----
 |Connect with service peers.
 |Advertise to invite people to choose your service instance as one of their providers.﻿
