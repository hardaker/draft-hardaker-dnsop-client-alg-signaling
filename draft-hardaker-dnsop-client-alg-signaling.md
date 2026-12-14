---
title: "DNS Client Algorithm Support Signaling"
abbrev: "DNS Client Algorithm Support Signaling"
category: std

docname: draft-hardaker-dnsop-client-alg-signaling-latest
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
  RFC2119:
  RFC6891:
  RFC9539:

informative:

--- abstract

DNSSEC validating resolvers have no integrity protecting mechanism for
signaling which signing algorithms it can verify.  Thus, DNSSEC
authoritative zones need to sign with and transmit signatures for
potentially multiple algorithms at once.  This results in wasted
bandwidth even when DNSSEC algorithms with small keys and signatures
are in use.  This will become even more problematic when Post Quantum
Cryptography (PQC) algorithms are in use, especially with clients that
are unable to verify PQC signatures yet.  Transmitting larger keys and
signatures results in wasted bandwidth and frequently causes clients
to fallback to session-based and more latent transport protocols.

This document defines a DNSSEC Algorithm Preferred Preference Encoding
Record (DAPPER) EDNS0 mechanism for secure signaling of supported
algorithms (specifically DNSKEY and DS record algorithms) when
delivered over a secured transport, such as DNS over TLS
(DoT). Furthermore, this document specifies that client
implementations not sending this signal can be assumed to not having
implemented PQC algorithms and DNS servers may choose to respond with
only smaller keys and algorithms.

--- middle

# Introduction

(ed: this matches the abstract exactly at this point)

DNSSEC validating resolvers have no integrity protecting mechanism for
signaling which signing algorithms it can verify.  Thus, DNSSEC
authoritative zones need to sign with and transmit signatures for
potentially multiple algorithms at once.  This results in wasted
bandwidth even when DNSSEC algorithms with small keys and signatures
are in use.  This will become even more problematic when Post Quantum
Cryptography (PQC) algorithms are in use, especially with clients that
are unable to verify PQC signatures yet.  Transmitting larger keys and
signatures results in wasted bandwidth and frequently causes clients
to fallback to session-based and more latent transport protocols.

This document defines a DNSSEC Algorithm Preferred Preference Encoding
Record (DAPPER) EDNS0 mechanism for secure signaling of supported
algorithms (specifically DNSKEY and DS record algorithms) when
delivered over a secured transport, such as DNS over TLS
(DoT). Furthermore, this document specifies that client
implementations not sending this signal can be assumed to not having
implemented PQC algorithms and DNS servers may choose to respond with
only smaller keys and algorithms.

\[DAPPER is a touch long, but ...  it works so well!!\]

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
   authoritative servers {{RFC9539}}.
4. In the future there may be multiple PQC algorithms, each requiring
   large keys and signatures, further compounding these problems.
5. Some authoritative servers, at least, can support sending different
   responses containing different algorithms either by generating
   signed copies of a zone containing multiple signature sets, or when
   performing live signing.

# Signaling algorithm support

\[A lot more work is needed to fill holes in this section.\]

When a DNSSEC validating resolver supports PQC algorithms and also
supports DoX, they can use DoX to transmit requests to an
authoritative resolver.  If DNSSEC support has been signaled with the
DO bit, then the parent will need to return significantly more bytes
when transmitting PQC DNSSEC keys, DS records and signatures.

Because this overhead is expensive for both the client and the server,
this specification defines a EDNS0 extension that allows a client to
indicate which DNSSEC algorithms they support and can verify.  The
server may then choose to send only DNSKEYs, DS records and signatures
for those algorithms, thus reducing the required bandwidth.

Authoritative servers supporting this specification MAY send PQC or
other algorithm DNSKEY, DS and RRSIGs when the request was received
over a DoX channel and contains a DAPPER EDNS0 option.  Authoritative
servers supporting this specification MAY send only DNSKEYs, DS
records, and signatures that the DAPPER client indicated they
support, dropping other potential records that will not be used by the
client.

Note that this requires some level of support for separated DNSSEC
signing such that multiple combinations of isolated DNSKEY and DS sets
within a zone will be needed to return the right combinations to the
right clients.  This is similar, but not exactly akin, to a
multiple-signer problem.

Validating recursive resolvers supporting this specification SHOULD
include the DAPPER EDNS0 option when sending DNS requests over a
secured transport and with the DO bit set.  Recursive resolvers SHOULD
NOT include the DAPPER EDNS0 option when not being sent over a secured
transport.

When answering client requests over a secured channel with the DAPPER
EDNS0 option set, recursive resolvers supporting this specification
SHOULD answer using information available in its cache based on the
algorithm options specified in the EDNS0 set.  Recursive resolvers
answering clients without this EDNS0 option present SHOULD respond
with all relevant answers and signatures from its cache.  Recursive
resolvers answering queries from clients without sufficient
information in its cache MAY choose to include the algorithms
specified in the client request, but MUST only include algorithms that
it can validate itself.

## DNSSEC Algorithm Preferred Preference Encoding Record EDNS0 option format

   This document uses an Extended Mechanism for DNS (EDNS0)
   {{RFC6891}} option to include DNSSEC Algorithm Preferred Preference
   Encoding Record (DAPPER) information.  The option is structured as
   follows:

   1. Algorithms are inserted as a integer pairs, with the first being
      the RRTYPE of the algorithm being specified (16 bits in length)
      followed by the algorithm being supported for that RRTYPE (8
      bits in length).
   2. The OPTION-LENGTH can be calculated based on the length of the
      EDNS0 packet length needed.  Note that the OPTION-LENGTH will be
      an odd number when an odd number of algorithm pairs are inserted
      I.E., implementations MUST NOT expect this EDNS0 option to be
      16-bit word aligned in length.
   3. The OPTION-CODE should be set to TBD.

``` text
                                                1   1   1   1   1   1
        0   1   2   3   4   5   6   7   8   9   0   1   2   3   4   5
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   0: |                            OPTION-CODE                        |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   2: |                           OPTION-LENGTH                       |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   4: | RRTYPE1                                                       |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   6: | RRTYPE1 Algorithm                 / RRTYPE2 (byte 1)          /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   8: / RRTYPE2 (byte 2)                  / RRTYPE2 Algorithm         /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
  10: / ...                                                           /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
```

TBD: should we consider preference ordering???

TBD: should we be wise and use 16 bits for algorithm numbers, to
support future work where longer than 8-bit values may be required?
It would make byte-boundary alignments better too.

# Effects On Caching

One issue with multiple algorithm signing of a zone relates to what a
client resolver keeps in its cache, especially when multiple
authoritative servers may not be properly synchronized in signatures
they distribute from different algorithm sets.  Generally, all
authoritative servers in a zone SHOULD implement identical
implementations of this specification and should be configured to
respond to clients in the same way.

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
including a DAPPER EDNS0 extension, the authoritative server can
choose to return zone data, DNSKEYs, DS records and signatures for
only the ECDSAP256SHA256 algorithm.  This greatly decreases the
operational bandwidth burden of the client and the server if we assume
clients not supporting this specification also do not support PQC
algorithms.

## Both clients and servers supporting this specification

If a client transmits its requests over DoX and includes a DAPPER
EDNS0 extension with algorithms RSASHA256, ECDSAP256SHA256,
MTL-ML-DSA-44, and ML-DSA-44 indicated, the authoritative server may
now choose to send zone data signed by only ML-DSA-44 rather than all
available keys and signatures.

# Operational Considerations

Because DoX channels themselves have significant overhead, especially
when they are also using PQC algorithms, bandwidth usage will actually
increase without ensuring session resumption is in use.  Thus, using
the techniques in this document for sending a single request and then
closing the session is NOT RECOMMENDED.

# Security Considerations

TBD

# IANA Considerations

TBD

--- back

# appendix if needed

TBD

# Acknowledgments
{:numbered="false"}

TBD
