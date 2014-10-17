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

## Specifications

A basic understanding of the following technologies and specifications is
necessary for the design, transition, and operation of a service instance.

Purpose                             | Specification | Affiliation or provider               | Dependencies
------------------------------------|--------------|----------------------------------------|--------------
Character encoding                  | ASCII, ANSI X3.4 | The American National Standards Institute |
Character encoding                  | ISO/IEC 8859 | International Standard Organization    | ASCII
Encoding, representation and handling of text | Unicode | The Unicode Consortium            | ASCII
Universal Character Set (UCS)       | ISO/IEC 10646 | International Standard Organization   | Unicode
UCS Transformation Format 8-bit (UTF-8) | RFC&nbsp;3629 | The Internet Society                   | UCS, Unicode
Syntax specification | Augmented Backus-Naur Form (BNF), [RFC&nbsp;5234](http://tools.ietf.org/html/rfc5234) |The Internet Society | US-ASCII, Unicode
[Regular expression](http://en.wikipedia.org/wiki/Regular_expression) (regex) | Several (grep, sed, Gnulib, Perl, Python, Tcl, PostgreSQL, Java, JavaScript, ...) | [Regex&nbsp;info](http://www.regular-expressions.info/tools.html) | BNF, Unicode
Human-readable data interchange | JavaScript Object Notation (JSON), RFC&nbsp;4627 | The Internet Society | UTF-8
Human friendly data serialization standard | YAML | Oren Ben-Kiki, Clark Evans, Ingy döt Net | UTF-8
Uniform resource identifier | URI, [RFC&nbsp;3986](http://tools.ietf.org/html/rfc3986) | The Internet Society | DNS, IP, TCP, UDP, SCTP, UTF-8
Cascading Style Sheets (CSS) | [CSS](http://www.w3.org/Style/CSS/) [Level&nbsp;2](http://www.w3.org/TR/CSS2/) | World Wide Web Consortium (W3C) | HTML, XML, UCS, Unicode, URI, MIME, HTTP, DOM, SGML, sRGB, PNG, SVG, [more...](http://www.w3.org/TR/CSS2/refs.html#normative)
Extensible Markup Language (XML)    | XML           | World Wide Web Consortium (W3C)       | (SGML)
HyperText Markup Language (HTML)    | [HTML5](http://www.w3.org/TR/html5/), [HTML 4.01](http://www.w3.org/TR/html401/), ISO/IEC 15445 | World Wide Web Consortium (W3C) | URI, CSS
Distributed hypermedia application protocol | Hypertext Transfer Protocol (HTTP), RFCs&nbsp;[7230](http://tools.ietf.org/html/rfc7230), [7231](http://tools.ietf.org/html/rfc7231), [7232](http://tools.ietf.org/html/rfc7232), [7233](http://tools.ietf.org/html/rfc7233), [7234](http://tools.ietf.org/html/rfc7234), and [7235](http://tools.ietf.org/html/rfc7235) | World Wide Web Consortium (W3C) | TCP, HTML, URI
Database query language           | SQL, ISO/IEC 9075 | International Standard Organization | SQL
Web API architecture | Representational state transfer (REST) | World Wide Web Consortium (W3C) | HTTP

## Internet protocols

A basic understanding of the following communications protocols is
necessary for the operation and maintenance of a service instance.

### Link layer

Purpose                             | Implementation | Affiliation or provider               | Dependencies
------------------------------------|----------------|---------------------------------------|--------------
Media Access Control (MAC)          | | |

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

Purpose                                    | Implementation | Affiliation or provider        | Dependencies
-------------------------------------------|----------------|--------------------------------|--------------
Dynamic Host Configuration Protocol (DHCP) | | |
Domain Name System (DNS)                   | | |
DNS Security Extensions (DNSSEC)           | | |
Secure Shell (SSH)                         | OpenSSH | The OpenBSD Foundation | [Specs](http://www.openssh.com/specs.html)

## Applications and components

An operational knowledge of the following technologies is
necessary for the operation and maintenance of a service instance.

### Infrastructure components

Purpose                              | Implementation | Affiliation or provider                | Dependencies
-------------------------------------|----------------|----------------------------------------|--------------
Security and privacy | GNU Privacy Guard (GPG), OpenPGP [RFC&nbsp;4880](http://tools.ietf.org/html/rfc4880) | GNU Project |
Configuration management             | Ansible        | AnsibleWorks                           | SSH, YAML, JSON
Distributed version control          | Git            | Software Freedom Conservancy           | SSH, HTTP
Operating system kernel              | Linux          | The Linux Foundation                   |
Distribution package management      | Yellowdog Updater, Modified (yum) | Seth Vidal          | Python
Operating system (OS)                | CentOS         | The CentOS Project (Red Hat)           | Linux, yum
Hardware virtualization (hypervisor) | Linux KVM, libvirt | Red Hat | Linux

### Platform components

Purpose                             | Implementation | Affiliation or provider            | Dependencies
------------------------------------|----------------|------------------------------------|--------------
Relational database | [PostgreSQL](PostgreSQL), [SQL&nbsp;Commands](www.postgresql.org/docs/devel/static/reference.html) | Software in the Public Interest, Inc. | SQL
Programming language                | [Java](Java)   | Oracle                             |
Software project management, comprehension and build automation | Maven | Apache Software Foundation | Java
Continuous Integration (CI) | Jenkins CI | Software in the Public Interest, Inc. | Java
Java API for RESTful Web Services (JAX-RS) implementation | RESTEasy [Docs](http://docs.jboss.org/resteasy/docs/) [Examples](https://github.com/resteasy/Resteasy/tree/master/jaxrs/examples) | Red Hat | JBoss, JAX-RS

### Web User Experience (UX)

Purpose                               | Implementation | Affiliation or provider          | Dependencies
--------------------------------------|----------------|----------------------------------|--------------
Single-page web application framework | AngularJS      | Google                           | JavaScript
