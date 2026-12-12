---
title: "AI Preferences for Real-Time Protocol Bindings"
abbrev: "AI Pref RT Bindings"
category: std

docname: draft-altanai-aipref-realtime-protocol-bindings-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "AI Preferences"
keyword:
 - AI preferences
 - realtime communications
 - SIP
 - media control
venue:
  group: "AI Preferences"
  type: "Working Group"
  mail: "ai-control@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/ai-control/"
  github: "altanai/aipref-realtime-protocol-bindings"
  latest: "https://altanai.github.io/aipref-realtime-protocol-bindings/draft-altanai-aipref-realtime-protocol-bindings.html"

author:
 -
    fullname: "Altanai Bisht"
    organization: "Cisco Systems"
    email: "albisht@cisco.com"

normative:
  RFC2119:
  RFC3261:
  RFC3264:
  RFC3311:
  RFC6665:
  RFC8174:
  RFC8830:
  I-D.ietf-aipref-vocab:

informative:
  RFC3265:
  RFC4566:
  RFC5888:
  RFC7587:
  RFC8831:
  RFC8866:
  I-D.ietf-aipref-attach:

...

--- abstract

This document describes how to associate explicitly stated AI usage preferences with content in a real-time Session Initiation Protocol (SIP) session. The initial use case is an endpoint conveying a preference for the media it sends in a particular Session Description Protocol (SDP) media description. The binding reuses the AI Preferences (AIPREF) vocabulary and describes how preferences can be conveyed and updated without making preference acceptance part of call establishment. It does not define new usage categories or enforce the preferences it conveys.

--- middle

# Introduction

When one application controls a call and its AI features, a local setting or application API can make preferences available to the processor. That setting may not reach another service that receives and processes the media. This document examines the case where independently operated SIP systems need to associate an explicit usage preference with the media exchanged on a call leg and have no shared application interface to convey it.

The AIPREF vocabulary {{I-D.ietf-aipref-vocab}} defines the meaning and serialization of usage preferences. Its HTTP attachment companion {{I-D.ietf-aipref-attach}} defines a `Content-Usage` field for HTTP messages and a `Content-Usage` rule for `robots.txt`. This document associates preferences with live media described by SDP, not with an HTTP representation. It does not change either HTTP attachment mechanism. Appendix A compares SIP signaling with application configuration and attachment to a recording.

## Goals

- Convey a statement and identify the media it applies to without requiring peer support to establish the call.
- Let the recipient distinguish an existing statement from its replacement or withdrawal in a mid-dialog update.
- Keep receiving a preference separate from deciding whether to honor it.

## Scope

The initial use case is the media sent by one endpoint in one SDP media description on a SIP call leg. The SIP/SDP mechanisms below describe how to convey a statement or its reference and associate it with the covered media. For this use case, the attachment is scoped to the sending endpoint's media, not to both directions of the media description or to all participants in the call.

This document does not infer intent, define AI usage categories, establish consent or authorization, or specify how to enforce a preference. A successful SIP transaction is not acceptance of a preference. This document does not standardize a policy repository API, PASSporT attestations, or attachment to recordings or transcripts.

## Requirements Language

{::boilerplate bcp14-tagged}

# Terminology

The SIP and SDP offer/answer terminology of {{RFC3261}} and {{RFC3264}} applies. The terms Asset, Declaring Party, and Statement of Preference are used as in {{I-D.ietf-aipref-vocab}}.

- **Media Scope**: The SIP call leg, the SDP media description, and the sending endpoint together identify the covered media. A media identification tag (MID; {{RFC5888}}), when present, identifies the media description, not a participant or direction.
- **Preference Attachment**: The association of a Statement of Preference with the content it covers. An attachment does not by itself establish the declaring party's authority or show that the recipient honored the statement.
- **AI Preference Token (APT)**: A representation of one or more AIPREF statements that this binding can carry inline or reference. An APT does not define additional usage categories.
- **Preference Attacher**: The signaling entity that conveys a preference attachment. It can act on behalf of a declaring party without being that party.
- **Preference Recipient**: The entity that obtains the attachment and identifies the scope of the statement.

# Binding Requirements

The following requirements guide bindings for SIP and related RTC protocols:

- **Visibility**: APTs SHOULD be available to their intended recipients. Hop-by-hop protection (e.g., TLS) does not establish the declaring party's identity across intermediary trust boundaries.
- **Integrity**: APTs SHOULD be signed or integrity-protected when transported across untrusted proxies to prevent unauthorized downgrades.
- **Idempotency**: Repeated delivery of identical APTs MUST NOT cause state divergence. A replacement for a declaration does not replace another party's declaration or a declaration for another scope.
- **Granularity**: Bindings MUST allow preferences scoped to dialogs, media sections, or individual features (e.g., telemetry streams, AI feature lists). APTs therefore include `target` metadata identifying the scope (dialog-id, media mid, or subscription identifier).
- **Fallback**: Absence of a recognized preference attachment does not change baseline call establishment and does not imply permission for any use.

# Binding Model

The model in {{fig-binding-flow}} illustrates how preferences flow through RTC signaling.

~~~
  +----------------+   APT    +----------------+   APT    +----------------+
  | Preference     |--------->| SIP / SDP      |--------->| Preference     |
  | Originator     |          | Binding        |          | Recipient      |
  +----------------+          +----------------+          +----------------+
           ^                         |                            |
           | Publish / Fetch         | Dialog signaling           | Media / Data
           +-------------------------+----------------------------+
~~~
{: #fig-binding-flow title="APT flow from originator through SIP/SDP binding to recipient"}

1. An originator (user agent, operator policy engine, or regulator) issues an APT identifier or token.
2. The preference attacher embeds the token using one or more bindings defined in this document.
3. A preference recipient retrieves the statement if needed and identifies the content it covers. The processor decides separately how to use the statement.

Bindings MUST reference the same canonical APT identifier when expressing preferences across signaling and media layers to avoid ambiguity. {{fig-layer-binding}} shows how dialog-scoped and media-scoped bindings share one APT identity.

~~~
                    +--------------------------------------+
                    |           SIP Dialog                 |
                    |  AI-Pref: apt-42;scope=dialog        |
                    +------------------+-------------------+
                                       |
                     same APT identity | apt-42
                                       v
                    +--------------------------------------+
                    |              SDP                     |
                    |  m=audio ...                         |
                    |  a=aipref:mid apt-42 features=...    |
                    |  m=video ...                         |
                    |  a=aipref:mid apt-42 retention=24h   |
                    +--------------------------------------+
~~~
{: #fig-layer-binding title="Shared APT identity across SIP header and SDP attributes"}

# SIP Signaling Binding

## AI-Pref Header Field

This document defines the `AI-Pref` SIP header field. Each instance conveys metadata that allows receivers to retrieve or validate an APT.

```
AI-Pref  = "AI-Pref" HCOLON pref-value *(COMMA pref-value)
pref-value = pref-id *(SEMI pref-param)
pref-id  = token / quoted-string ; identifier or opaque token
pref-param = ("scope" EQUAL token) /
             ("type" EQUAL token) /
             ("version" EQUAL 1*DIGIT) /
             ("integrity" EQUAL token) /
             ("uri" EQUAL LAQUOT absoluteURI RAQUOT)
```

### Usage Rules

{{fig-sip-call-flow}} shows a representative call flow for advertising and confirming `AI-Pref` during dialog establishment and a mid-dialog update.

~~~
   UAC                         Proxy / AS                      UAS / Recipient
   |                              |                              |
   |------- INVITE AI-Pref ------>|------ INVITE AI-Pref ------->|
   |       (scope=dialog)         |                              |
   |                              |<----- 183/200 AI-Pref -------|
   |<------ 183/200 AI-Pref ------|      (domain policies)       |
   |                              |                              |
   |------------- ACK / PRACK (normal SIP procedures) ---------->|
   |                              |                              |
   |================= early / confirmed media ===================|
   |                              |                              |
   |------ UPDATE AI-Pref ------->|------ UPDATE AI-Pref ------->|
   |  (e.g., enable transcription |                              |
   |   scope change)              |<----- 200 OK AI-Pref --------|
   |<----- 200 OK AI-Pref --------|                              |
~~~
{: #fig-sip-call-flow title="SIP call flow with AI-Pref on INVITE, response, and mid-dialog UPDATE"}

1. **Initial INVITE**: The originating user agent client (UAC) SHOULD include an `AI-Pref` header referencing all preferences that govern AI handling of dialog metadata or media diagnostics. The header MAY appear multiple times when different scopes are advertised (e.g., `scope=dialog`, `scope=media`).
2. **Provisional Responses**: Proxies and user agent servers (UAS) MAY add `AI-Pref` headers to convey additional statements. These statements do not change the SIP confirmation procedures.
3. **ACK and PRACK**: A normal SIP acknowledgment does not confirm support for, receipt of, or a commitment to honor an AI usage preference. Absence of `AI-Pref` in an acknowledgment does not imply acceptance.
4. **Mid-Dialog Updates**: Re-INVITE and UPDATE requests MUST include `AI-Pref` whenever the preference scope of any media stream is modified. This allows AI systems that adapt encoders, perform transcription, or modify layouts to obey updated constraints.
5. **SUBSCRIBE/NOTIFY**: Event packages (e.g., dialog package, KPML, presence) MAY carry `AI-Pref` headers so that AI assistants consuming event payloads adhere to the advertised constraints.

### Compact Tokens and URIs

`pref-id` values can represent:

- Inline tokens that encode the full preference statement (e.g., CBOR Web Token referencing vocabulary keys).
- Handles that require dereferencing via HTTPS using the `uri` parameter.
- Versioned identifiers that map to entries in a policy repository.

Receivers MUST treat unknown parameters according to RFC3261 rules (ignore them) and MUST NOT assume that the absence of `AI-Pref` implies permission to process data without AI constraints.

### Error Handling

- An unsupported attachment or a reference that cannot be verified provides no usable preference for the indicated scope. This binding does not require rejecting the call on that basis.
- Gateways that strip `AI-Pref` MUST insert a `History-Info` entry explaining the removal so downstream entities understand why enforcement data is missing.

## SIP Body Considerations

When APTs are too large for header fields, this document RECOMMENDS embedding them inside a multipart body part with media type `application/aipref+json` or `application/aipref+cbor` and referencing that part via `Content-ID`. This allows richer metadata (e.g., signed manifests) without overloading SIP header processing.

# SDP and Media Binding

## `a=aipref` Attribute

An SDP media description MAY include one or more `a=aipref` attributes, each binding a specific media stream to an APT identifier.

```
a=aipref:<scope> <identifier> [<parameter>=<value> ...]
```

Valid scopes include `session`, `group`, and `mid`. The following parameters illustrate binding metadata, not categories or grants defined by the AIPREF vocabulary:

- `features=media-metrics,rtcp-xr`
- `retention=24h`
- `export=aggregated-only`

Endpoints MUST ensure that SDP attributes remain consistent with SIP-level `AI-Pref` headers when both are used. In the initial media-scoped use case, an endpoint's statement concerns the media it sends. If a successful SDP renegotiation removes an attribute, that SDP attachment is no longer present for the updated media scope. Its removal does not imply permission or erase statements received through other applicable mechanisms.

## RTP Control and Telemetry

RTP control protocols such as RTCP, RTCP XR, and RTP/RTCP extensions for feedback may carry AI-relevant telemetry. Implementations SHOULD map telemetry streams to the same APT identifiers declared in SDP by including the identifier in RTCP SDES items or header extensions defined for this purpose. When that is not feasible, implementations MAY rely on the dialog-level `AI-Pref` scope while documenting the implicit association.

# Preference Discovery and Synchronization

## Retrieval via HTTPS

The `uri` parameter in `AI-Pref` identifies an APT that the receiver can retrieve. Preferences referenced via `uri` MUST be retrievable over HTTPS with mutual authentication when sensitive. The receiver checks that the object it retrieves matches the identifier and, when supplied, the version in the SIP reference. The matching SDP attachment and the sending endpoint identify the live media covered by the statement. A successful HTTPS response alone establishes neither the association with that media nor the declaring party's authority.

An HTTP `Content-Usage` field on the retrieval response, if present, applies to the representation in that response, as specified in Section 2 of {{I-D.ietf-aipref-attach}}. It does not attach a statement to the live media. For the retrieval example in Appendix A, the statement for live media is in the response body, inside the APT. If the object is unavailable or does not match the SIP reference, that reference supplies no usable statement; this does not imply permission or require rejecting the call.

## Repository Interaction

Policy repositories MAY expose a REST interface where clients submit dialog metadata (Call-ID, From-tag, To-tag) and receive the authoritative list of applicable APT identifiers. This pattern is especially useful for large conferencing services where centralized policy engines coordinate AI workloads.

## Conflict Resolution {#conflict-resolution}

First determine which statements apply to the same asset. Statements about opposite media directions, different media descriptions, or different call legs are not combined merely because they occur in the same conversation. Copies or superseded versions of a declaration are not independent statements.

When more than one independent statement applies to the same asset and usage category, use the combination rules in Section 5.1 of {{I-D.ietf-aipref-vocab}}. Under the default rule, a disallow takes precedence over an allow, and a category with no explicit statement remains unknown. The binding adds no precedence between usage categories, declaring parties, or sources of local policy. It does not determine whether a use is authorized or whether the recipient must honor a statement.

# Operational Considerations

- **Logging**: Preference attachers SHOULD log emitted APT identifiers alongside Call-ID values to support audits and incident response.
- **Testing**: Interoperability testing MUST verify that dialogs proceed when `AI-Pref` is absent, ensuring that legacy devices remain compatible.
- **Scaling**: Implementations SHOULD compress header fields using SIP over HTTP/3 (RFC9397) or similar transports when large preference sets are common.
- **Federation**: Peering domains MAY translate local preference identifiers into a shared namespace. Translation MUST NOT weaken constraints without explicit consent from the originator.

# Security Considerations

Preferences often contain sensitive information about user intent, regulatory exposure, or organizational policy. Therefore:

- Transport security such as TLS (for SIP over TLS, WebSocket, or HTTP/3) MUST be used whenever an `AI-Pref` header or body carries tokens that could be replayed or tampered with.
- APT signatures SHOULD be validated before AI systems act on the encapsulated instructions. Validation includes issuer authentication, expiration checks, and revocation status.
- Implementations MUST guard against downgrade attacks where a malicious intermediary strips `AI-Pref` headers. Techniques include SIPS-only routing, end-to-end integrity with S/MIME, or redundant signaling through policy repositories.
- Preference tokens SHOULD minimize personally identifiable information. Instead of embedding explicit user identifiers, use pseudonymous handles that map to access-controlled directories.
- Systems MUST treat AI enforcement failures as security incidents when they result in unauthorized data processing. Telemetry SHOULD be rate-limited to avoid revealing preference patterns to attackers probing the signaling fabric.

## Privacy and End‑User Impact Considerations

Real‑time and session‑oriented communication protocols (e.g., SIP, SDP, WebRTC, RTP/RTCP, QUIC‑RTC) directly mediate human‑to‑human interaction. Introducing AI‑usage preference signaling into these protocols therefore has immediate consequences for end users, including creators, participants, accessibility users, researchers, and the general public. This section outlines considerations necessary to ensure that AIPREF signaling in real‑time environments does not unintentionally restrict legitimate uses, undermine user autonomy, or create new privacy risks.

### Impact on User Autonomy and Consent

AI‑usage preferences expressed at the signaling or media layer may be interpreted as binding restrictions by downstream systems. Implementations MUST ensure that:

* Preferences are treated as expressions of intent, not as access‑control mechanisms.
* End users retain the ability to override platform‑imposed defaults when they are the originators of the content.
* Intermediaries (e.g., conferencing platforms, SIP proxies, TURN servers, media mixers) do not silently substitute or modify user‑provided preferences.

Because real‑time sessions often involve multiple participants, systems SHOULD provide clear and accessible mechanisms for users to understand what AI‑related preferences are being signaled on their behalf.

### Avoiding Over‑Restriction of Beneficial Uses

Real‑time communication is frequently used for accessibility (captioning, translation), education, archiving, and research. Overly broad or ambiguous preference categories—particularly those related to “AI Input” or “AI Training”—may unintentionally block beneficial, lawful, or expected uses.

Implementations SHOULD:

* Distinguish between AI‑assisted user features (e.g., live transcription) and model‑building uses (e.g., training).
* Avoid treating a single preference (e.g., `train-ai=n`) as a blanket prohibition on all automated processing.
* Provide clear documentation on how preferences interact with accessibility features.

Interpret usage categories using {{I-D.ietf-aipref-vocab}}. The same-asset combination rules in {{conflict-resolution}} do not classify an operation, introduce an accessibility exception, or turn a training preference into a decision about other uses. Appendix A illustrates what preference information reaches the recipient and which media it covers.

### Transparency to Participants

Real‑time sessions may involve dynamic negotiation (e.g., via SDP offer/answer). When AI‑usage preferences are conveyed:

* Endpoints SHOULD surface these preferences to human participants in a clear and non‑technical manner.
* Systems SHOULD indicate when preferences differ between participants or when intermediaries have applied additional constraints.
* If preferences affect session features (e.g., disabling transcription), participants SHOULD be notified.

Lack of transparency may create a chilling effect, where users avoid lawful or beneficial uses due to uncertainty.

### Intermediary Handling and Privacy Leakage

Signaling AI usage preferences at the session layer may inadvertently reveal information about user preferences or organizational policy. For example, a preference of `train-ai=n` may indicate that the content is proprietary or confidential.

To mitigate this:

* Intermediaries MUST NOT add, remove, or alter AI‑usage preferences unless explicitly authorized by the originating endpoint.
* Preferences SHOULD be encrypted or integrity‑protected when carried in protocols that support such mechanisms (e.g., DTLS‑SRTP, QUIC).
* Implementations SHOULD avoid exposing preferences in logs, analytics, or telemetry unless necessary and with appropriate safeguards.

### Compatibility with Archiving and Research

Real‑time communication is often recorded for compliance, education, or archival purposes. AI‑usage preferences SHOULD NOT be interpreted as prohibiting:

* lawful archiving,
* time‑shifted review,
* accessibility processing, or
* research uses permitted by local law.

This document does not specify how a preference is associated with a stored recording. Where a preference is associated with a recording served over HTTP, {{I-D.ietf-aipref-attach}} defines a mechanism for conveying it with the HTTP representation.

### Avoiding Platform‑Level Overreach

Large communication platforms may be tempted to apply AI‑usage preferences globally on behalf of users. This can undermine user autonomy and distort the intent of AIPREF.

Platforms SHOULD:

* Allow per‑participant and per‑stream preferences.
* Avoid applying organization‑wide defaults without clear user visibility.
* Provide APIs for endpoints to express their own preferences without mediation.

### Interoperability and Open Ecosystem Considerations

Real‑time protocols are used across diverse environments, including open‑source clients, small organizations, and global platforms. To avoid fragmentation:

* Preferences SHOULD be optional and non‑blocking.
* Absence of a preference MUST NOT be interpreted as consent.
* Implementations SHOULD follow the vocabulary and semantics defined in AIPREF drafts to ensure consistent interpretation across ecosystems.

# IANA Considerations

IANA is requested to perform the following actions.

## SIP Header Field Registration

Register the `AI-Pref` header field in the "Header Fields" sub-registry under "Session Initiation Protocol (SIP) Parameters" with the following values:

- Header Name: AI-Pref
- Compact Form: none
- Reference: This document

## SDP Attribute Registration

Register the `aipref` attribute in the "att-field (media level only)" registry defined by RFC4566 with the following values:

- Attribute name: aipref
- Type of attribute: media / session
- Subject to charset: no
- Purpose: Associates SDP media sections with AI preference tokens
- Reference: This document

# Acknowledgments
{:numbered="false"}

This work is informed by AIPREF and SIPCORE discussions, including feedback on when SIP signaling adds value beyond application configuration.

--- back

# Worked Attachment Examples

This appendix is non-normative. The examples show which statement a recipient can associate with which media; they do not define usage categories or determine whether processing can proceed.

## When Signaling Adds Value

An enterprise caller uses a SIP endpoint to call a partner's contact center. The contact center generates a call summary and may separately use incoming audio to train a model. The caller has indicated `train-ai=n` for the audio they send. The caller's local setting is not visible to the contact center, and the systems do not share an application interface for conveying it. An attachment in the SDP offer can associate the statement with the caller's outgoing audio when the receiving system identifies that media. The training preference does not authorize or prohibit the summary.

If one application controls both the call and its AI features, its configuration or API can supply the preference without SIP signaling. If the processor receives only a stored recording, attaching the applicable statement to the recording may be sufficient. SDP carriage is a candidate when the receiving system needs the statement for a particular media stream during the call and does not have another shared interface for that association.

In the live call below, HTTPS retrieves the preference object, not the audio. SIP/SDP associates the statement with the caller's outgoing audio. If the recorder can map that stream to a stored file containing only the covered audio, an HTTP response serving that file can convey `Content-Usage: train-ai=n` (Section 2 of {{I-D.ietf-aipref-attach}}). If the file mixes the caller's audio with the callee's, the caller's statement still applies to the caller's contribution, but it is not a statement about the whole file. The recorder can preserve the original statement with the relevant track or time interval in recording metadata.

## Initial INVITE with a Preference for Outgoing Audio

Alice calls Bob over a direct SIP leg using TLS for signaling. She
attaches a preference to the audio she sends. The offer contains
bidirectional audio and video. Assume Bob can retrieve version 1
of the APT identified by `apt-42` over authenticated HTTPS. The
illustrative JSON response body below puts the statement in the
`statement` member using the serialization in Section 6 of
{{I-D.ietf-aipref-vocab}}. The JSON members around the statement are
not part of the vocabulary.

~~~
{
  "id": "apt-42",
  "version": 1,
  "target": { "mid": "audio", "sender": "offerer" },
  "statement": "train-ai=n"
}
~~~

**1. INVITE.** Alice sends an `AI-Pref` header that references
`apt-42`. The `a=aipref` attribute under the audio `m=` line binds
the same identifier to the media description labeled `audio`. Bob
uses the call leg, the media description, and the sender to identify
Alice's outgoing audio. Alice's video and Bob's audio are outside
that scope.

~~~
INVITE sips:bob@192.0.2.20:5061 SIP/2.0
Via: SIP/2.0/TLS 192.0.2.10:5061;branch=z9hG4bK-a1
Max-Forwards: 70
From: Alice <sips:alice@example.com>;tag=a1
To: Bob <sips:bob@example.net>
Call-ID: example-1@192.0.2.10
CSeq: 1 INVITE
Contact: <sips:alice@192.0.2.10:5061>
AI-Pref: apt-42;scope=media;version=1;
 uri=<https://prefs.example.com/apt-42/v1>
Content-Type: application/sdp
Content-Length: 239

v=0
o=alice 1000 1 IN IP4 192.0.2.10
s=-
c=IN IP4 192.0.2.10
t=0 0
m=audio 40000 RTP/AVP 0
a=rtpmap:0 PCMU/8000
a=mid:audio
a=sendrecv
a=aipref:mid apt-42
m=video 40002 RTP/AVP 96
a=mid:video
a=sendrecv
a=rtpmap:96 VP8/90000
~~~

**2. 200 OK.** Bob accepts the INVITE and includes an SDP answer
accepting both media streams ({{RFC3261}}, {{RFC3264}}).

~~~
SIP/2.0 200 OK
Via: SIP/2.0/TLS 192.0.2.10:5061;branch=z9hG4bK-a1
From: Alice <sips:alice@example.com>;tag=a1
To: Bob <sips:bob@example.net>;tag=b1
Call-ID: example-1@192.0.2.10
CSeq: 1 INVITE
Contact: <sips:bob@192.0.2.20:5061>
Content-Type: application/sdp
Content-Length: 216

v=0
o=bob 2000 1 IN IP4 192.0.2.20
s=-
c=IN IP4 192.0.2.20
t=0 0
m=audio 41000 RTP/AVP 0
a=rtpmap:0 PCMU/8000
a=mid:audio
a=sendrecv
m=video 41002 RTP/AVP 96
a=mid:video
a=sendrecv
a=rtpmap:96 VP8/90000
~~~

**Rejected media.** If Bob accepts audio but rejects video, he sets
the port field of the corresponding video `m=` line in the answer to
`0` (`m=video 0 RTP/AVP 96`). If Bob rejects the entire SDP offer, he
should return `488 Not Acceptable Here` with a `Warning` header
explaining why ({{RFC3264}}, {{RFC3261}}).

A peer that supports AIPREF can resolve the referenced statement and
identify the media it covers. A legacy peer can ignore the unfamiliar
SIP header and SDP attribute and return the same `200 OK` and SDP
answer ({{RFC3261}}, {{RFC8866}}). This binding defines no response
field for rejecting an AIPREF statement. Whether Bob received,
understood, or honored the preference remains unconfirmed.

## Media Scope and Updates

- **Audio and video:** The caller attaches `train-ai=n` to the audio it sends. No preference is implied for the caller's video or for audio sent by the remote endpoint, even if the audio description is bidirectional.
- **Mid-call update:** A successful offer/answer exchange withdraws the caller's SDP attachment for that audio. The updated SDP supplies no training preference for that scope. It supplies neither permission nor a replacement for any other applicable statement. A failed offer/answer exchange does not establish the proposed replacement.
- **Legacy endpoint:** An endpoint that does not recognize the attribute can complete the call. A successful SIP response or ACK does not show that the endpoint understood, accepted, or honored the preference.
- **Multiple statements:** If two independent statements demonstrably apply to the same outgoing audio, apply {{conflict-resolution}} to each relevant category. Do not combine them with a statement for the other endpoint's audio solely because they share a call leg.
