---
title: "DNS Client Algorithm Support Signaling"
abbrev: "DNS Client Algorithm Support Signaling"
category: standard

docname: draft-hardaker-dnsop-client-alg-signaling
submissiontype: IETF
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - DNS
 - DNSSEC
 - DoT
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "https://github.com/account/draft-..."

author:
  -
    fullname: Wes Hardaker 
    organization: Google, Inc.
    email: ietf@hardakers.net
  -
    fullname: Roy Arends
    organization: ICANN
    email: roy.arends@icann.org
  -
    fullname: Sophie Schmieg
    organization: Google, Inc.
    email: sschmieg@google.com

normative:

informative:

--- abstract

DNSSEC validating resolvers have no secured mechanism for signaling
which signing algorithms it can verify.  Thus, DNSSEC authoritative
zones are left to sign with and transmit signatures for potentially
multiple algorithms at once.  This is creates wasteful bandwidth even
when using DNSSEC algorithms with small keys and signatures,
frequently causing fallback to more latent transport protocols.  This
will become even more problematic when Post Quantum Cryptography (PQC)
algorithms are in use, especially with clients that are unable to
verify PQC signatures yet.  This document proposes a mechanism for
secure signaling of supported algorithms when delivered over a secured
transport, such as DNS over TLS (DoT). Implementations not sending
this signal can be assumed to not having implemented PQC algorithms
and only smaller keys and algorithms need be responded with. 

--- middle

# Introduction

(ed: this matches the abstract exactly at this point)

DNSSEC validating resolvers have no secured mechanism for signaling
which signing algorithms it can verify.  Thus, DNSSEC authoritative
zones are left to sign with and transmit signatures for potentially
multiple algorithms at once.  This is creates wasteful bandwidth even
when using DNSSEC algorithms with small keys and signatures,
frequently causing fallback to more latent transport protocols.  This
will become even more problematic when Post Quantum Cryptography (PQC)
algorithms are in use, especially with clients that are unable to
verify PQC signatures yet.

This document proposes a mechanism for secure signaling of supported
algorithms when delivered over a secured transport, such as DNS over
TLS (DoT). Implementations not sending this signal can be assumed to
not having implemented PQC algorithms and only smaller keys and
algorithms need be responded with.

# Terminology

## Document terminology

- DoX: DNS can be sent over a number of secured transports that
  provide integrity protection and thus properly protect against
  modification by a machine-in-the-middle.  These transports include
  DNS over TLS, DNS over DTLS, DNS over QUIC, and DNS over HTTPS.
  Collectively they are referred to as DoX in this document.
  
- PQC: Post Quantum Cryptography is a branch of cryptography being
  developed that is not subject to attacks by quantum computers.  A
  significant disadvantage with them is the required significant
  increase in both key size and signature sizes.

## Requirements notation

   The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
   "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY",
   and "OPTIONAL" in this document are to be interpreted as described
   in BCP 14 {{RFC2119}} {{?RFC8174}} when, and only when, they appear
   in all capitals, as shown here.

# Assumptions

The necessity of this specification depends on a number of assumptions.

1. PQC and potentially other algorithms will generate large signatures
   and are unlikely to decrease anytime soon, if ever.
2. Most DNSSEC validating resolvers will need significant updates in
   order to support new PQC or other algorithms.
3. Resolvers can now, or will soon, be able to support DoX to
   authoritative servers {{?RFC9539}}.
4. Eventually there may be multiple PQC algorithms, each requiring
   large keys and signatures, which compounds this problem further.
5. Some authoritative servers, at least, can support sending different
   responses containing different algorithms.
   
# Signaling algorithm support

When a validating resolver actually supports PQC algorithms and also
supports DoX, they can use DoX to transmit requests to an
authoritative resolver.  If DNSSEC support has been signaled with the
DO bit, then the parent will need to return significantly more bytes
when transmitting PQC DNSSEC keys and signatures.

Because this overhead is expensive for both the client and the server,
this specification defines a EDNS0 extension that allows a client to
indicate which DNSSEC algorithms they support and can verified.  The
server may then choose to send only DNSKEYs and signatures for those
algorithms, thus reducing the required bandwidth.

Servers supporting this specification MAY choose to only send DNSSEC
protected records with PQC based algorithms when requests are received
over a DoX channel.

## EDNS0 option definition

TBD

ordering???

# Effects On Caching

This 

# Examples

Consider a zone Z being served by an authoritative server A.  Assume
zone A is being signed by multiple algorithms: ECDSAP256SHA256 and
ML-DSA-44.

## Without this specification

Without this specification, the server would not know whether a client
could validate ML-DSA-44 signatures and would be forced to send answers
containing both signatures in all responses.

## Servers supporting this specification and clients not supporting this specification

For clients transmitting requests over unprotected DNS channels (DNS
over UDP or DNS over TCP), or even protected channels (DoX), but not
including this EDNS0 extension, the authoritative server can choose to
return zone data, keys and signatures for only the ECDSAP256SHA256
algorithm.  This greatly decreases the operational bandwidth burden of
the client and the server if we assume clients not supporting this
specification also do not support PQC algorithms.

## Both clients and servers supporting this specification

If a client transmits its requests over DoX and includes this EDNS0
extension with algorithms RSASHA256, ECDSAP256SHA256, MTL-ML-DSA-44, and
ML-DSA-44 indicated, the authoritative server may now choose to send zone
data signed by only ML-DSA-44 rather than all available keys and signatures.

# Operational Considerations

Because DoX channels themselves have significant overhead, especially
when they are also using PQC algorithms, bandwidth usage will actually
increase without ensuring session resumption is in use.  Thus, using
the techniques in this document for sending a single request and then
closing the connection is NOT RECOMMENDED.

 

# Security Considerations



# IANA Considerations

TBD

--- back

# appendix if needed

TBD

# Acknowledgments
{:numbered="false"}

TBD
