(Work in progress) An exhaustive catalog of applied technologies
to manage throughout their life cycle as a part of the service platform

See also:

* [Service catalog](Service catalog)
* [Glossary](Glossary)

## Objectives

1. **Scope management:**
   Document the items that are needed to deliver the service
   with the specified features.

1. **Competence management:**
   Support, enable and direct the growth of personal intellectual assets.

1. **Dependency and release management:**
   Understand the layers and life cycle of how the service value is produced. 

1. **Service continuity and risk management**

1. **Intellectual property (IP) and license management**

Dependencies are identified within the immediate scope of the service management
process. This means that the source code contains direct references to all the
items listed in this document.
The graph of transitive dependencies is significantly deeper.

TODO: Currently this page mixes the relevant specifications and their current
implementations a bit. This will be clarified soon.

## Specifications

A basic understanding of the following technologies and specifications is
necessary for the design, transition, and operation of a service instance.

Purpose                             | Specification | Affiliation or provider               | Dependencies
------------------------------------|---------------|---------------------------------------|--------------
Character encoding                  | ASCII, ANSI X3.4 | ANSI |
Character encoding                  | ISO/IEC 8859 | International Standard Organization    | ASCII
Encoding, representation and handling of text | Unicode | The Unicode Consortium            | ASCII
Universal Character Set (UCS)       | ISO/IEC 10646 | International Standard Organization   | Unicode
UCS Transformation Format 8-bit (UTF-8) | RFC&nbsp;3629 | IS                   | UCS, Unicode
Syntax specification                | Augmented Backus-Naur Form (BNF), [RFC&nbsp;5234](http://tools.ietf.org/html/rfc5234) | IS | US-ASCII, Unicode
[Regular expression](http://en.wikipedia.org/wiki/Regular_expression) (regex) | Several (grep, sed, Gnulib, Perl, Python, Tcl, PostgreSQL, Java, JavaScript, ...) | [Regex&nbsp;info](http://www.regular-expressions.info/tools.html) | BNF, Unicode
Human-readable data interchange     | JavaScript Object Notation (JSON), RFC&nbsp;4627 | IS | UTF-8
Human friendly data serialization standard | YAML | Oren Ben-Kiki, Clark Evans, Ingy döt Net | UTF-8
Uniform resource identifier         | URI, [RFC&nbsp;3986](http://tools.ietf.org/html/rfc3986) | IS | DNS, IP, TCP, UDP, SCTP, UTF-8
Cascading Style Sheets (CSS)        | [CSS](http://www.w3.org/Style/CSS/) [Level&nbsp;2](http://www.w3.org/TR/CSS2/) | W3C | HTML, XML, UCS, Unicode, URI, MIME, HTTP, DOM, SGML, sRGB, PNG, SVG, [more...](http://www.w3.org/TR/CSS2/refs.html#normative)
Extensible Markup Language (XML)    | XML           | W3C       | (SGML)
HyperText Markup Language (HTML)    | [HTML5](http://www.w3.org/TR/html5/), [HTML 4.01](http://www.w3.org/TR/html401/), ISO/IEC 15445 | W3C | URI, CSS
Distributed hypermedia application protocol | Hypertext Transfer Protocol (HTTP), RFCs&nbsp;[7230](http://tools.ietf.org/html/rfc7230), [7231](http://tools.ietf.org/html/rfc7231), [7232](http://tools.ietf.org/html/rfc7232), [7233](http://tools.ietf.org/html/rfc7233), [7234](http://tools.ietf.org/html/rfc7234), and [7235](http://tools.ietf.org/html/rfc7235) | W3C | TCP, HTML, URI
Database query language             | SQL, ISO/IEC 9075 | International Standard Organization | SQL
Web API architecture                | Representational state transfer (REST) | W3C | HTTP
Advanced Encryption Standard (AES)  | [FIPS PUB 197](http://csrc.nist.gov/publications/fips/fips197/fips-197.pdf), ISO/IEC 18033-3 | NIST (CRYPTREC, NESSIE, NSA) | Rijndael

### ISO References

Reference    | Purpose
-------------|--------------------------
ISO 639      | Language codes
ISO 3166     | Country codes
ISO 4217     | Currency codes
ISO/IEC 8859 | 8-bit character encodings

## The Internet protocol suite

A basic understanding of the following communications protocols is
necessary for the operation and maintenance of a service instance.

### Physical layer 1

Purpose                           | Implementation | Affiliation
----------------------------------|----------------|------------
Physical Local Area Network (LAN) | Ethernet       | [IEEE 802.3](http://standards.ieee.org/about/get/802/802.3.html)

### Data link layer 2

Purpose                           | Implementation          | Affiliation | Dependencies
----------------------------------|-------------------------|-------------|------------------
Media Access Control (MAC)        | Ethernet NIC, libvirt   | [IEEE 802.3](http://standards.ieee.org/about/get/802/802.3.html) | Ethernet
Logical Link Control (LLC)        | Ethernet NIC            | [IEEE 802.2](http://standards.ieee.org/about/get/802/802.2.html) | MAC
Address Resolution Protocol (ARP) | Linux ARP kernel module | IEEE        | Ethernet, MAC, IP

### Internet layer 3

Purpose                                  | Affiliation | Dependencies
-----------------------------------------|-------------|--------------
Internet Protocol (IP)                   | DARPA, IEEE | ICMP, TCP, UDP
Internet Control Message Protocol (ICMP) | DARPA       | IP

### Transport layer 4

Purpose                             | Implementation | Affiliation         | Dependencies
------------------------------------|----------------|---------------------|-------------
User Datagram Protocol (UDP)        |                | IETF                | IP
Transmission Control Protocol (TCP) |                | IETF                | IP

### Application layer

Purpose                                         | Implementation     | Affiliation or provider | Dependencies
------------------------------------------------|--------------------|-------------------------|--------------
Transport Layer Security (TLS)                  | OpenSSL            | The OpenSSL Project | X.509
Domain Name System (DNS)                        | DynECT Managed DNS | Dyn |
Domain Name System Security Extensions (DNSSEC) | DynECT Managed DNS | Dyn |
Dynamic Host Configuration Protocol (DHCP)      | Dnsmasq (libvirt)  | Red Hat |
Secure Shell (SSH)                              | OpenSSH            | The OpenBSD Foundation | [Specs](http://www.openssh.com/specs.html)

#### Internet Mail

Purpose                                      | Implementation                  | Affiliation or provider | Dependencies
---------------------------------------------|--------------------------------------|-----------------------------|----
Mail submission and transfer (MSA, MTA)      | Postfix                              | Wietse Venema, IBM research |
Electronic mail filtering                    | Amavis                               |                             |
Email virus scanning                         | ClamAV                               |                             |
Sender Policy Framework (SPF)                | DynECT API to manage SPF TXT records |                             |
Domain Keys Identified Mail (DKIM)           | OpenDKIM                             |                             |
Virus definition updates                     | Freshclam (clamav-update)            |                             |
Unsolicited mail filtering                   | Apache SpamAssassin                  | ASF                         |
Email client for administrative and test use | Alpine                               | University of Washington    |

### IETF References

Reference | Title
----------|------
[RFC 826](https://tools.ietf.org/html/rfc826)   | An Ethernet Address Resolution Protocol
[RFC 791](https://tools.ietf.org/html/rfc791)   | Internet Protocol
[RFC 792](https://tools.ietf.org/html/rfc792)   | Internet Control Message Protocol
[RFC 768](https://tools.ietf.org/html/rfc768)   | User Datagram Protocol
[RFC 793](https://tools.ietf.org/html/rfc793)   | Transmission Control Protocol
[RFC 2246](https://tools.ietf.org/html/rfc2246) | The TLS Protocol Version 1.0
[RFC 4346](https://tools.ietf.org/html/rfc4346) | The Transport Layer Security (TLS) Protocol Version 1.1
[RFC 5246](https://tools.ietf.org/html/rfc5246) | The Transport Layer Security (TLS) Protocol Version 1.2
[RFC 6265](https://tools.ietf.org/html/rfc6265) | HTTP State Management Mechanism (HTTP Cookie)

#### Cryptography

Reference | Title
----------|------
[RFC 2104](https://tools.ietf.org/html/rfc2104) | HMAC: Keyed-Hashing for Message Authentication
[RFC 2315](https://tools.ietf.org/html/rfc2315) | PKCS #7: Cryptographic Message Syntax Version 1.5
[RFC 2898](https://tools.ietf.org/html/rfc2898) | PKCS #5: Password-Based Cryptography Specification Version 2.0 (PBKDF2)
[RFC 4880](https://tools.ietf.org/html/rfc4880) | OpenPGP Message Format
[RFC 5869](http://tools.ietf.org/html/rfc5869)  | HMAC-based Extract-and-Expand Key Derivation Function (HKDF)
[RFC 6234](https://tools.ietf.org/html/rfc6234) | US Secure Hash Algorithms (SHA and SHA-based HMAC and HKDF)

#### OAuth 2.0

Reference | Title
----------|------
[RFC 6749](https://tools.ietf.org/html/rfc6749) | The OAuth 2.0 Authorization Framework
[RFC 6750](https://tools.ietf.org/html/rfc6750) | The OAuth 2.0 Authorization Framework: Bearer Token Usage
[RFC 6819](https://tools.ietf.org/html/rfc6819) | OAuth 2.0 Threat Model and Security Considerations

#### Domain Name System (DNS)

Reference | Title
----------|-------
[RFC 1034](http://tools.ietf.org/html/rfc1034) | Domain Names - Concepts and Facilities
[RFC 1035](http://tools.ietf.org/html/rfc1035) | Domain Names - Implementation and Specification

#### Domain Name System Security Extensions (DNSSEC)

* http://www.dnssec.net/

Reference | Title
----------|-------
[RFC 2536](https://tools.ietf.org/html/rfc2536) | DSA KEYs and SIGs in the Domain Name System (DNS)
[RFC 2539](https://tools.ietf.org/html/rfc2539) | Storage of Diffie-Hellman Keys in the Domain Name System (DNS)
[RFC 3110](https://tools.ietf.org/html/rfc3110) | RSA/SHA-1 SIGs and RSA KEYs in the Domain Name System (DNS)
[RFC 3225](https://tools.ietf.org/html/rfc3225) | Indicating Resolver Support of DNSSEC
[RFC 3226](https://tools.ietf.org/html/rfc3226) | DNSSEC and IPv6 A6 aware server/resolver message size requirements
[RFC 4033](https://tools.ietf.org/html/rfc4033) | DNS Security Introduction and Requirements
[RFC 4034](https://tools.ietf.org/html/rfc4034) | Resource Records for the DNS Security Extensions
[RFC 4035](https://tools.ietf.org/html/rfc4035) | Protocol Modifications for the DNS Security Extensions
[RFC 4398](https://tools.ietf.org/html/rfc4398) | Storing Certificates in the Domain Name System (DNS)
[RFC 4470](https://tools.ietf.org/html/rfc4470) | Minimally Covering NSEC Records and DNSSEC On-line Signing
[RFC 6014](https://tools.ietf.org/html/rfc6014) | Cryptographic Algorithm Identifier Allocation for DNSSEC
[RFC 5155](https://tools.ietf.org/html/rfc5155) | DNS Security (DNSSEC) Hashed Authenticated Denial of Existence
[RFC 5702](https://tools.ietf.org/html/rfc5702) | Use of SHA-2 Algorithms with RSA in DNSKEY and RRSIG Resource Records for DNSSEC
[RFC 6698](https://tools.ietf.org/html/rfc6698) | The DNS-Based Authentication of Named Entities (DANE) Transport Layer Security (TLS) Protocol: TLSA
[RFC 6840](https://tools.ietf.org/html/rfc6840) | Clarifications and Implementation Notes for DNS Security (DNSSEC)
[RFC 6891](https://tools.ietf.org/html/rfc6891) | Extension Mechanisms for DNS (EDNS(0))
[RFC 6944](https://tools.ietf.org/html/rfc6944) | Applicability Statement: DNS Security (DNSSEC) DNSKEY Algorithm Implementation Status

#### Internet Mail

Reference                                      | Title (and abbreviations)                              | Dependencies
-----------------------------------------------|--------------------------------------------------------|----------------
[RFC 2142](http://tools.ietf.org/html/rfc2142) | Mailbox names for common services, roles and functions | SMTP, DNS, HTTP
[RFC 5321](http://tools.ietf.org/html/rfc5321) | Simple Mail Transfer Protocol (SMTP)                   |
[RFC 5322](http://tools.ietf.org/html/rfc5322) | Internet Message Format (IMF)                          |
[RFC 6376](http://tools.ietf.org/html/rfc6376) | DomainKeys Identified Mail (DKIM)                      | IMF
[RFC 6409](http://tools.ietf.org/html/rfc6409) | Message Submission for Mail                            |
[RFC 7208](http://tools.ietf.org/html/rfc7208) | Sender Policy Framework (SPF)                          |
[RFC 3369](http://tools.ietf.org/html/rfc3369) | Cryptographic Message Syntax (CMS)                     |
[RFC 3370](http://tools.ietf.org/html/rfc3370) | Cryptographic Message Syntax (CMS) Algorithms          |
[RFC 3850](http://tools.ietf.org/html/rfc3850) | S/MIME Version 3.1 Certificate Handling                |
[RFC 3851](http://tools.ietf.org/html/rfc3851) | S/MIME Version 3.1 Message Specification               |

#### Lightweight Directory Access Protocol (LDAP)

Reference | Title
----------|-------
[RFC 4510](http://tools.ietf.org/html/rfc4510) | LDAP: Technical Specification Road Map
[RFC 4511](http://tools.ietf.org/html/rfc4511) | LDAP: The Protocol
[RFC 4512](http://tools.ietf.org/html/rfc4512) | LDAP: Directory Information Models
[RFC 4513](http://tools.ietf.org/html/rfc4513) | LDAP: Authentication Methods and Security Mechanisms
[RFC 4514](http://tools.ietf.org/html/rfc4514) | LDAP: String Representation of Distinguished Names
[RFC 4515](http://tools.ietf.org/html/rfc4515) | LDAP: String Representation of Search Filters
[RFC 4516](http://tools.ietf.org/html/rfc4516) | LDAP: Uniform Resource Locator
[RFC 4517](http://tools.ietf.org/html/rfc4517) | LDAP: Syntaxes and Matching Rules
[RFC 4518](http://tools.ietf.org/html/rfc4518) | LDAP: Internationalized String Preparation
[RFC 4519](http://tools.ietf.org/html/rfc4519) | LDAP: Schema for User Applications

Reference | Title
----------|-------
[RFC 2830](http://tools.ietf.org/html/rfc2830) | LDAPv3: Extension for Transport Layer Security (TLS)
[RFC 2849](http://tools.ietf.org/html/rfc2849) | The LDAP Data Interchange Format (LDIF) - Technical Specification

Reference | Title
----------|-------
[RFC 2307](https://tools.ietf.org/html/rfc2307) | An Approach for Using LDAP as a Network Information Service
[RFC 2798](https://tools.ietf.org/html/rfc2798) | Definition of the inetOrgPerson LDAP Object Class
[RFC 4524](https://tools.ietf.org/html/rfc4524) | COSINE LDAP/X.500 Schema

## Applications and components

An operational knowledge of the following technologies is
necessary for the operation and maintenance of a service instance.

### Infrastructure components

Purpose                              | Implementation | Affiliation or provider                | Dependencies
-------------------------------------|----------------|----------------------------------------|--------------
Security and privacy | GNU Privacy Guard (GnuPG, GPG), OpenPGP | FSF                           |
Command-line interpreter             | Bash           | FSF                                    | Grep, Sed
Command-line plain-text search       | Grep           | FSF                                    | Bash, Sed
Text stream editing                  | Sed            | FSF                                    | Bash, Grep
Data compression                     | Gzip           | FSF                                    | Bash, Grep, Sed
Configuration management             | Ansible        | AnsibleWorks                           | SSH, YAML, JSON
Distributed revision control, SCM    | Git            | SFC                                    | SSH, HTTP
Operating system kernel              | [Linux](https://www.kernel.org/) | The Linux Foundation |
Data transfer                        | cURL           | Haxx, Daniel Stenberg, Mozilla         |
Distribution package management      | RPM Package Manager (RPM) | Red Hat                     | Bash, cURL
Distribution package management      | Yellowdog Updater, Modified (yum) | Seth Vidal          | Python, RPM, Bash
Automated updates                    | yum-cron       |                                        | yum
Operating System (OS)                | CentOS         | The CentOS Project (Red Hat)           | Linux, yum
Hardware virtualization (hypervisor) | Linux Kernel-based Virtual Machine (KVM), libvirt | Red Hat | Linux
Virtualization management            | libvirt        | Red Hat                                | Linux

### Platform components

Purpose                             | Implementation | Affiliation or provider            | Dependencies
------------------------------------|----------------|------------------------------------|--------------
Relational database | PostgreSQL, [SQL&nbsp;Commands](http://www.postgresql.org/docs/devel/static/reference.html) | Software in the Public Interest, Inc. | SQL
File transfer                       | [LFTP](http://lftp.yar.ru/) |                       | SFTP
Programming language                | Java           | Oracle                             |
Software project management, comprehension and build automation | Maven | ASF | Java
Continuous Integration (CI) | Jenkins CI | Software in the Public Interest, Inc. | Java
Java API for RESTful Web Services (JAX-RS) implementation | RESTEasy [Docs](http://docs.jboss.org/resteasy/docs/) [Examples](https://github.com/resteasy/Resteasy/tree/master/jaxrs/examples) | Red Hat | JBoss, JAX-RS
Job scheduling                                | Systemd Calendar Timers, Cron        | |
File system event monitoring                  | Incron (inotify cron)                | GNU |
Network security                              | FirewallD                            | | D-Bus
Backup data encryption                        | OpenSSL                              | |
Backup data storage, online, on-site          | Hetzner server backup space          | |
Backup data storage, offline, off-site        | Private (service administrators)     | |
Digital certificates                          | ITU-T Recommendation X.509           | |
Certificate Authority (CA)                    | Any                                  | |
Web server                                    | Apache HTTP Server                   | ASF |
Directory service  | OpenLDAP | [The OpenLDAP Foundation](http://www.openldap.org/) | LDAP, X.500, LDIF, TLS
Application Virtual Machine                   | Oracle Java                          | |
Software artifact management                  | Sonatype Nexus OSS                   | |
Continuous Integration (CI)                   | Jenkins CI                           | |
Relational Database Management System (RDBMS) | PostgreSQL                           | |
Application server                            | WildFly                              | |
Release management                            | Apache Maven (coming)                | ASF | Java, XML
Distributed social networking                 | Diaspora (reference/pilot) | https://diasporafoundation.org/ | Ruby

#### Java Specification Requests

Reference                                       | Title
------------------------------------------------|-------------------------------------
[JSR 109](https://jcp.org/en/jsr/detail?id=109) | Implementing Enterprise Web Services
[JSR 221](https://jcp.org/en/jsr/detail?id=221) | JBDC API Specification
[JSR 338](https://jcp.org/en/jsr/detail?id=338) | Java Persistence 2.1
[JSR 919](https://jcp.org/en/jsr/detail?id=919) | JavaMail

### Web User Experience (UX)

Purpose                               | Implementation | Affiliation or provider          | Dependencies
--------------------------------------|----------------|----------------------------------|--------------
Single-page web application framework | AngularJS      | Google                           | JavaScript

## Notes

### Find software packages referenced by the configuration

Run these commands in the parent directory that contains
your local working copies of all the CMDB repositories.

1. The following command line finds references to every word mentioned
   in any text file (except hidden files) in any of the CMDB directories:

        find admin_client_ansible bastion_ansible\
         service_commons_ansible service_infra_ansible service_platform_ansible\
         -not -path "*/.*" -type f -exec grep -ZIl . '{}' \;\
         | xargs -0 cat | sed "s/[^[:alnum:]_-]\+/\n/g"\
         | xargs -n1 | sed -e 's/[^[:space:]_-]\{24,\}//'\
         -e 's/^[^[:alpha:]]*$//g' -e 's/^-[^-].*$//'\
         -e 's/^[_-]\+//' -e 's/[_-]\+$//'\
         | sort -f | uniq -i > words.txt
   * Very long individual words and lines without any letters are dropped.
   * Lines starting with a single hyphen are dropped.
   * Leading and trailing hyphens and underscores are trimmed.

1. The next command creates a list of unique names
   of all available software packages:

        repoquery --qf '%{name}' -a | sort -f | uniq -i > available.txt

1. Now you can find lines that appear in both the above files:

        sort -f words.txt available.txt | uniq -id
   * This gives a short list of references to check manually.
   * Note that the list is likely to contain many false matches.
