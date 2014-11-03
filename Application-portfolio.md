(Work in progress) An exhaustive catalog of applied technologies
to manage throughout their life cycle as a part of the service platform

See also the service catalog (coming).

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

## Glossary

The terms and their definitions are given in the scope of the service
management process. All of them are, however, generally recognized.
Some of the acronyms may have additional meanings in other contexts.

### Organizations

Acronym  | Description                                        | URI
---------|----------------------------------------------------|---------------------------------
ANSI     | The American National Standards Institute          | https://www.ansi.org/
ASF      | The Apache Software Foundation                     | https://www.apache.org/
fd.o     | freedesktop.org community                          | http://www.freedesktop.org/wiki/
FSF      | The Free Software Foundation                       | https://www.fsf.org/
GNOME    | The GNOME Project                                  | https://www.gnome.org/
GNU      | The GNU Project, GNU's Not Unix                    | https://www.gnu.org/
IANA     | Internet Assigned Numbers Authority                | https://www.iana.org/
IEC      | International Electrotechnical Commission          | http://www.iec.ch/
IEEE     | Institute of Electrical and Electronics Engineers  | https://www.ieee.org/
IETF     | The Internet Engineering Task Force                | https://www.ietf.org/
IS       | The Internet Society                               | https://www.internetsociety.org/
ISO      | The International Organization for Standardization | https://www.iso.org/
ITU      | International Telecommunication Union              | https://www.itu.int
ITU-T    | ITU Telecommunication Standardization Sector       | https://www.itu.int/ITU-T/
NIST     | National Institute of Standards and Technology     | https://www.nist.gov/
OG       | The Open Group                                     | https://www.opengroup.org/
RIPE NCC | Réseaux IP Européens Network Coordination Centre   | https://www.ripe.net/
SFC      | Software Freedom Conservancy                       | https://sfconservancy.org/
W3C      | The World Wide Web Consortium                      | https://www.w3.org/
XDG      | (X Desktop Group) freedesktop.org mailing list     | http://www.freedesktop.org/wiki/
X.Org    | X.Org Foundation                                   | http://www.x.org/wiki/

### Acronyms

Acronym  | Meaning
---------|----------------------------------------------------
7z       | An archive file format with LZMA compression
ABNF     | Augmented Backus–Naur Form
ACPI     | Advanced Configuration and Power Interface
AGPL     | Affero General Public License
API      | Application Programming Interface
ASCII    | American Standard Code for Information Interchange
ASL      | Apache Software License
AV       | Anti-Virus
Base64   | A binary-to-text encoding scheme
BIND     | Berkeley Internet Name Domain
BNF      | Backus-Naur Form
BSD      | Berkeley Software Distribution
BWT      | Burrows–Wheeler transform, a block-sorting data compression algorithm
bzip2    | A data compression program and file format with BWT and Huffman coding
CentOS   | Community Enterprise Operating System
CA       | Certificate Authority
CI       | Configuration Item
CI       | Continuous Integration
CIDR     | Classless Inter-Domain Routing
CLI      | Command-Line Interface
CMDB     | Configuration Management Database
CMS      | Configuration Management System
CSS      | Cascading Style Sheets
DBMS     | Database Management System
D-Bus    | A message bus system for interprocess communication
DKIM     | Domain Keys Identified Mail
DNS      | Domain Name System
DNSKEY   | DNSSEC key record
DNSSEC   | Domain Name System Security Extensions
DOM      | Document Object Model
DS       | DNSSEC Delegation Signer record
DSA      | Digital Signature Algorithm
DTP      | Distributed Transaction Processing
EAR      | Java Enterprise Archive
EJB      | Enterprise JavaBeans
FTP      | File Transfer Protocol
GNOME    | (GNU Network Object Model Environment) A desktop environment
GnuPG    | GNU Privacy Guard
GPG      | GNU Privacy Guard
GPL      | GNU General Public License
GPLv2    | GNU General Public License version 2
GPLv3    | GNU General Public License version 3
GRUB     | GNU Grand Unified Bootloader
GZIP     | GNU data compression program and file format
HAVEGE   | Hardware Volatile Entropy Gathering and Expansion
HDD      | Hard Disk Drive
HTML     | HyperText Markup Language
HTTP     | Hypertext Transfer Protocol
IMF      | Internet Message Format
IP       | Internet Protocol
IPv4     | Internet Protocol version 4
IPv6     | Internet Protocol version 6
IPC      | Interprocess Communication
JAR      | Java Archive
JAX-RS   | Java API for RESTful Services
JCL      | Java Class Library
JCP      | Java Community Process
JDBC     | Java Database Connectivity
JDK      | Java Development Kit 
JEE      | Java Platform, Enterprise Edition
JRE      | Java Runtime Environment 
JS       | JavaScript
JSON     | JavaScript Object Notation
JSR      | Java Specification Request
JVM      | Java Virtual Machine
KSK      | DNSSEC Key Signing Key
KVM      | Linux Kernel-based Virtual Machine
LAN      | Local Area Network
LDAP     | Lightweight Directory Access Protocol
LFTP     | Lukyanov's File Transfer Program
LGPL     | GNU Lesser General Public License
LUKS     | Linux Unified Key Setup
LVM      | Logical Volume Management
LZMA     | Lempel–Ziv–Markov chain algorithm
MAC      | Media Access Control
MIME     | Multi-Purpose Internet Mail Extensions
MSA      | Mail Submission Agent
MTA      | Mail Transfer Agent
NIC      | Network Interface Controller
*NIX     | UNIX-like operating systems
NSEC     | DNSSEC next secure record
NTP      | Network Time Protocol
OS       | Operating System
OSGi     | Java Open Services Gateway initiative
OSS      | Open Source Software
PAM      | Pluggable Authentication Modules
PD       | Public Domain
PEM      | Privacy Enhanced Mail Base64-encoded container format
PGSQL    | PostgreSQL
PSQL     | PostgreSQL interactive terminal 
PKI      | Public Key Infrastructure
PMI      | Privilege Management Infrastructure
PNG      | Portable Network Graphics
POJO     | Plain Old Java Object
POSIX    | Portable Operating System Interface
RDBMS    | Relational Database Management System
REST     | Representational State Transfer
RFC      | Request for Comments
RGB      | RGB color model (Red, Green, Blue)
RHEL     | Red Hat Enterprise Linux
RIR      | Regional Internet Registry
RPM      | Red Hat Package Manager
RRSIG    | DNSSEC record set signature
RSA      | Rivest–Shamir–Adleman algorithm
SCM      | Source Code Management
SCTP     | Stream Control Transmission Protocol
SD       | Secure Digital memory card
SELinux  | Security-Enhanced Linux
SFTP     | Secure File Transfer Protocol
SGML     | Standard Generalized Markup Language
SHA      | Secure Hash Algorithm
SKMS     | Service Knowledge Management System
SMTP     | Simple Mail Transfer Protocol
SQL      | Structured Query Language
SPF      | Sender Policy Framework
sRGB     | Standard RGB color space
SKMS     | Service Knowledge Management System
SSH      | Secure Shell
SSL      | Secure Sockets Layer
SVG      | Scalable Vector Graphics
SysV     | System V
TAR      | (Tape Archive) GNU file archiving program and file format
TCP      | Transmission Control Protocol
TLS      | Transport Layer Security
TTY      | Teletype (text terminal)
TXT      | Doman Name System Text record
UCS      | Universal Character Set
UDP      | User Datagram Protocol
UNIX     | Uniplexed Information and Computing Service
US-ASCII | IANA preferred name for ASCII
USB      | Universal Serial Bus
URI      | Uniform Resource Identifier
URL      | Uniform Resource Locator
UTC      | Coordinated Universal Time
UTF-8    | Universal Character Set Transformation Format 8-bit
UX       | User Experience
VM       | Virtual Machine
VPN      | Virtual Private Network
WAN      | Wide Area Network
WAR      | Java Web application Archive
WWW      | World Wide Web
X        | X Window System
X11      | X Window System protocol version 11
X.500    | An ITU-T directory services standard
X.509    | An ITU-T PKI and PMI standard
XA       | Extended Architecture, a distributed transaction processing standard
XML      | Extensible Markup Language
XSL      | Extensible Stylesheet Language
XSLT     | Extensible Stylesheet Language Transformations
YAML     | Yet Another Markup Language
YUM      | Yellowdog Updater, Modified
ZIP      | (Refers to speed) An archive file format with lossless compression 
ZSK      | DNSSEC Zone Signing Key

### Service management

Acronyms specific to the service management process described in this wiki:

Acronym  | Meaning
---------|-----------------------------------------------------------
ACS      | [Administrative Client System](Administrative access plan)
SECOH    | [Secure Offline Host](Secure offline host)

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
Syntax specification | Augmented Backus-Naur Form (BNF), [RFC&nbsp;5234](http://tools.ietf.org/html/rfc5234) | IS | US-ASCII, Unicode
[Regular expression](http://en.wikipedia.org/wiki/Regular_expression) (regex) | Several (grep, sed, Gnulib, Perl, Python, Tcl, PostgreSQL, Java, JavaScript, ...) | [Regex&nbsp;info](http://www.regular-expressions.info/tools.html) | BNF, Unicode
Human-readable data interchange | JavaScript Object Notation (JSON), RFC&nbsp;4627 | IS | UTF-8
Human friendly data serialization standard | YAML | Oren Ben-Kiki, Clark Evans, Ingy döt Net | UTF-8
Uniform resource identifier | URI, [RFC&nbsp;3986](http://tools.ietf.org/html/rfc3986) | IS | DNS, IP, TCP, UDP, SCTP, UTF-8
Cascading Style Sheets (CSS) | [CSS](http://www.w3.org/Style/CSS/) [Level&nbsp;2](http://www.w3.org/TR/CSS2/) | W3C | HTML, XML, UCS, Unicode, URI, MIME, HTTP, DOM, SGML, sRGB, PNG, SVG, [more...](http://www.w3.org/TR/CSS2/refs.html#normative)
Extensible Markup Language (XML)    | XML           | W3C       | (SGML)
HyperText Markup Language (HTML)    | [HTML5](http://www.w3.org/TR/html5/), [HTML 4.01](http://www.w3.org/TR/html401/), ISO/IEC 15445 | W3C | URI, CSS
Distributed hypermedia application protocol | Hypertext Transfer Protocol (HTTP), RFCs&nbsp;[7230](http://tools.ietf.org/html/rfc7230), [7231](http://tools.ietf.org/html/rfc7231), [7232](http://tools.ietf.org/html/rfc7232), [7233](http://tools.ietf.org/html/rfc7233), [7234](http://tools.ietf.org/html/rfc7234), and [7235](http://tools.ietf.org/html/rfc7235) | W3C | TCP, HTML, URI
Database query language           | SQL, ISO/IEC 9075 | International Standard Organization | SQL
Web API architecture | Representational state transfer (REST) | W3C | HTTP

### ISO References

Reference    | Purpose
-------------|--------------------------
ISO 639      | Language codes
ISO 3166     | Country codes
ISO 4217     | Currency codes
ISO/IEC 8859 | 8-bit character encodings

## Internet protocols

A basic understanding of the following communications protocols is
necessary for the operation and maintenance of a service instance.

### Link layer

Purpose                             | Implementation | Affiliation or provider               | Dependencies
------------------------------------|----------------|---------------------------------------|--------------
Media Access Control (MAC)          | NIC, libvirt |  IEEE 802 |

### Internet layer

Purpose                             | Implementation | Affiliation or provider               | Dependencies
------------------------------------|----------------|---------------------------------------|--------------
Internet Protocol (IP)              | | |

### Transport layer

Purpose                             | Implementation | Affiliation or provider               | Dependencies
------------------------------------|----------------|---------------------------------------|--------------
Transmission Control Protocol (TCP) | | |
Transport Layer Security (TLS)      | OpenSSL        | The OpenSSL Project                   | X.509

### Application layer

Purpose                                         | Implementation | Affiliation or provider        | Dependencies
------------------------------------------------|----------------|--------------------------------|--------------
Domain Name System (DNS)                        | DynECT Managed DNS | Dyn |
Domain Name System Security Extensions (DNSSEC) | DynECT Managed DNS | Dyn |
Dynamic Host Configuration Protocol (DHCP)      | Dnsmasq (libvirt) | Red Hat |
Secure Shell (SSH)                              | OpenSSH | The OpenBSD Foundation | [Specs](http://www.openssh.com/specs.html)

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

#### Domain Name System (DNS)

Reference | Title
----------|-------
[RFC 1034](http://tools.ietf.org/html/rfc1034) | Domain Names - Concepts and Facilities
[RFC 1035](http://tools.ietf.org/html/rfc1035) | Domain Names - Implementation and Specification

#### Domain Name System Security Extensions (DNSSEC)

* http://www.dnssec.net/

Reference | Title
----------|-------
[RFC 2536](http://tools.ietf.org/html/rfc2536) | DSA KEYs and SIGs in the Domain Name System (DNS)
[RFC 2539](http://tools.ietf.org/html/rfc2539) | Storage of Diffie-Hellman Keys in the Domain Name System (DNS)
[RFC 3110](http://tools.ietf.org/html/rfc3110) | RSA/SHA-1 SIGs and RSA KEYs in the Domain Name System (DNS)
[RFC 3225](http://tools.ietf.org/html/rfc3225) | Indicating Resolver Support of DNSSEC
[RFC 3226](http://tools.ietf.org/html/rfc3226) | DNSSEC and IPv6 A6 aware server/resolver message size requirements
[RFC 4033](http://tools.ietf.org/html/rfc4033) | DNS Security Introduction and Requirements
[RFC 4034](http://tools.ietf.org/html/rfc4034) | Resource Records for the DNS Security Extensions
[RFC 4035](http://tools.ietf.org/html/rfc4035) | Protocol Modifications for the DNS Security Extensions
[RFC 4398](http://tools.ietf.org/html/rfc4398) | Storing Certificates in the Domain Name System (DNS)
[RFC 4470](http://tools.ietf.org/html/rfc4470) | Minimally Covering NSEC Records and DNSSEC On-line Signing
[RFC 6014](http://tools.ietf.org/html/rfc6014) | Cryptographic Algorithm Identifier Allocation for DNSSEC
[RFC 5155](http://tools.ietf.org/html/rfc5155) | DNS Security (DNSSEC) Hashed Authenticated Denial of Existence
[RFC 5702](http://tools.ietf.org/html/rfc5702) | Use of SHA-2 Algorithms with RSA in DNSKEY and RRSIG Resource Records for DNSSEC
[RFC 6840](http://tools.ietf.org/html/rfc6840) | Clarifications and Implementation Notes for DNS Security (DNSSEC)
[RFC 6944](http://tools.ietf.org/html/rfc6944) | Applicability Statement: DNS Security (DNSSEC) DNSKEY Algorithm Implementation Status

#### Internet Mail

Reference                                      | Title (and abbreviations)                              | Dependencies
-----------------------------------------------|--------------------------------------------------------|----------------
[RFC 2142](http://tools.ietf.org/html/rfc2142) | Mailbox names for common services, roles and functions | SMTP, DNS, HTTP
[RFC 5321](http://tools.ietf.org/html/rfc5321) | Simple Mail Transfer Protocol (SMTP)                   |
[RFC 5322](http://tools.ietf.org/html/rfc5322) | Internet Message Format (IMF)                          |
[RFC 6376](http://tools.ietf.org/html/rfc6376) | DomainKeys Identified Mail (DKIM)                      | IMF
[RFC 6409](http://tools.ietf.org/html/rfc6409) | Message Submission for Mail                            |
[RFC 7208](http://tools.ietf.org/html/rfc7208) | Sender Policy Framework (SPF)                          |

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
Operating System (OS)                | CentOS         | The CentOS Project (Red Hat)           | Linux, yum
Hardware virtualization (hypervisor) | Linux Kernel-based Virtual Machine (KVM), libvirt | Red Hat | Linux
Virtualization management            | libvirt        | Red Hat                                | Linux

#### IETF References

Reference | Title
----------|-------
[RFC&nbsp;4880](http://tools.ietf.org/html/rfc4880) | OpenPGP Message Format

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
Web server                                    | Apache HTTP Server                   | |
Application Virtual Machine                   | Oracle Java                          | |
Software artifact management                  | Sonatype Nexus OSS                   | |
Continuous Integration (CI)                   | Jenkins CI                           | |
Relational Database Management System (RDBMS) | PostgreSQL                           | |
Application server                            | WildFly                              | |
Release management                            | Apache Maven (coming)                | |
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

        find admin_client bastion_ansible\
         service_infra_ansible service_platform_ansible\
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
