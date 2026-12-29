%%%
title = "Delegate SD-JWT"
ipr = "trust200902"
area = "Security"
workgroup = "Web Authorization Protocol"
keyword = ["sd-jwt", "delegate sd-jwt"]

[seriesInfo]
name = "Internet-Draft"
value = "draft-ietf-oauth-delegate-sd-jwt-latest"
stream = "IETF"
status = "standard"


[[author]]
initials="G."
surname="Oliver"
fullname="Gareth Oliver"
organization="Google"
    [author.address]
    email = "gco@google.com"

[[author]]
initials="C."
surname="Bormann"
fullname="Christian Bormann"
organization="SPRIND"
    [author.address]
    email = "chris.bormann@gmx.de"

%%%

.# abstract

This document specifies an extension to Selective Disclosure JSON Web Tokens [@!RFC9901] to support further delegation from the Holder to a Delegate Holder. This is done by allowing the Key Binding JWT to also be an SD-JWT, optionally with its own Key Binding. This has particular applicability to Agentic systems.

{mainmatter}

# Introduction

This is an extension to SD-JWTs [@!RFC9901], to allow for the creation and delegation of new credentials using an existing SD-JWT+KB.

SD-JWT provides a mechanism for ensuring minimal disclosure in a three party model. This allows an intermediary party (the Holder) to choose to remove claims when only a subset is needed by a verifier. Additionally SD-JWT+KB allows for proof of possession by the Holder using the `cnf` claim. The Verifier need only trust the Issuer and its policy regarding the `cnf` key to trust the resulting presentation.

This is achieved using a composite structure of an Issuer-Signed JWT containing salted hashes and associated optional disclosures that can be omitted by the Holder. An optional KB-JWT containing transaction-specific data and signed by the private key `cnf` key is used to provide cryptographic key binding.

While it is possible for a Verifier to forward and further down-scope a SD-JWT, it is not able to prove that it was the recipient of the original SD-JWT+KB presentation, nor is it able to downscope parts of the transaction data, which may be relevant for privacy reasons.

This capability is useful for a ‘delegation’ model, where the Holder delegates further presentations of the SD-JWT+KB to a Delegate Holder. Additionally, the Holder should be able to provide additional (optionally disclosable) claims as part of the Delegation.

One example use-case is to delegate to an AI agent the ability to perform purchases on the user's behalf, along with constraints on valid fulfillment conditions. The AI Agent can then prove to a merchant that it has been authorized to perform a purchase at this merchant on the Holder's behalf, without revealing what other merchants may have been able to fulfill this purchase.

The approach taken here is to extend the KB-JWT so that it can be used as the start of a new SD-JWT or SD-JWT+KB, linking the resulting SD-JWT to the original one.


## Feature Summary

This specification defines extensions to the SD-JWT and SD-JWT+KB formats:

1. dSD-JWT which is a composite structure consisting of an SD-JWT and a Key Binding SD-JWT. The KB-SD-JWT signs over a delegate JSON Payload with zero or more disclosures.
   * This includes an alternative format for a KB-JWT (called a KB-SD-JWT) to secure a nested, selectively disclosable JSON object. This is achieved by making the KB-JWT an SD-JWT.
   * A format for extending the SD-JWT+KB Compact Serialization to include a KB-SD-JWT.
   * An alternative format to do the same for the SD-JWT JSON Serialization format.
2. dSD-JWT+KB which extends dSD-JWT to include Key Binding, allowing the Delegate Holder to demonstrate proof of possession.
   * This re-uses the KB-JWT mechanism specified by SD-JWT+KB for associating and presenting a proof of possession of a key pair.
   * This also allows for further delegation of the dSD-JWT+KB with the use of additional KB-SD-JWTs.

# Conventions and Definitions


## Requirements Notation and Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in RFC 2119 [@!RFC2119].

## Terms and Definitions

This specification uses the terms "Disclosure", "Selectively Disclosable JWT (SD-JWT)", "Key Binding",
"Key Binding JWT (KB-JWT)", "Selectively Disclosable JWT with Key Binding (SD-JWT+KB)" defined by
[@!RFC9901].

*Delegated SD-JWT(dSD-JWT)*: A composite structure consisting of an SD-JWT and a Key Binding SD-JWT (KB-SD-JWT). It acts as a chain of SD-JWTs where the Key Binding of the previous SD-JWT is used to sign the new one, allowing the Verifier to link presentations back to the initial Issuer.

*Delegated SD-JWT with Key Binding (dSD-JWT+KB)*: An extension of the dSD-JWT that includes a final Key Binding JWT (KB-JWT). This allows the Delegate Holder to demonstrate proof of possession of the dSD-JWT.

*Key Binding SD-JWT (KB-SD-JWT)*: An alternative format for a KB-JWT used to secure a nested, selectively disclosable JSON object (the Delegate Payload). It serves as the KB-JWT for the preceding SD-JWT in a chain.

*Key Binding SD-JWT+KB (KB-SD-JWT+KB)*: A specific type of KB-SD-JWT where the `typ` parameter is set to "kb-sd-jwt+kb". This type requires the KB-SD-JWT payload to include a `cnf` claim.

*Delegate Payload*: A JSON object (which may be nested and selectively disclosable) contained in the `delegate_payload` claim of a KB-SD-JWT.

*Issuer*: An entity that creates the initial SD-JWT.

*Holder*: An entity that receives the initial SD-JWT from the Issuer and has control of it. They may present the SD-JWT to a Verifier directly or delegate it to a Delegate Holder.

*Delegate Holder*: An intermediary entity to whom the original Holder delegates the SD-JWT. The Delegate Holder can perform further presentations or delegations of the SD-JWT.

*Verifier*: An entity that requests, checks and extracts the claims of the SD-JWT or dSD-JWT.

*Delegation*: The process by which a Holder or Delegate Holder creates and provides a dSD-JWT (with or without Key Binding for the Delegate Holder) from an existing SD-JWT+KB or dSD-JWT+KB to a Delegate Holder for the purpose of further presentation or delegation.

# Flow Diagram

~~~ ascii-art
+----------------------------------------+
|                                        |
|                Issuer                  |
|                                        |
+----------------------------------------+
                  |
          Issues SD-JWT+KB and
             all Disclosures
                  |
                  v
+----------------------------------------+
|                                        |
|                Holder                  |
|                                        |
+----------------------------------------+
                  |
          Delegates SD-JWT+KB,
        selected Disclosures and
          Payload to create a
         dSD-JWT or dSD-JWT+KB,
      including all new disclosures
                  |
                  v
+----------------------------------------+
|                                        |
|         Delegate Holder(s)             |
|                                        |
+--+-------------------------------------+
   |   |          |
   +---+---+-----------------------------+
       |          |
       +---+-----------------------------+
                  |
           Presents dSD-JWT or
        dSD-JWT+KB and selected
            Disclosures
                  |
                  v
+----------------------------------------+
|                                        |
|              Verifier(s)               |
|                                        |
+--+-------------------------------------+
   |   |   |
   +---+---+-----------------------------+
       |   |
       +---+-----------------------------+
~~~
Figure: Delegate SD-JWT Issuance, Delegation and Presentation.

# Concepts

At a high level, a dSD-JWT acts as a chain of SD-JWTs where the KB-JWT in the preceding SD-JWT+KB fulfills the role of the Issuer-JWT for the next. This allows the Verifier to know the full chain that the dSD-JWT went through and link the presentations back to the initial Issuer while preserving the principles of Data Minimization.

## Selective Disclosure

An dSD-JWT has two different sets of Selective Disclosures:

* Selective Disclosures from the original SD-JWT
* Selective Disclosures from the new Delegate Payload

A Delegate Holder may always choose to include or omit selective disclosures from the Delegate Payload. If the Holder wishes to allow the Delegate Holder to omit selective disclosures from the preceding SD-JWT it MUST omit the `sd_hash` claim from the KB-JWT and include the `issuer_jwt_hash` claim instead.

## Optional Key Binding

Key Binding is required for the initial SD-JWTs and all KB-SD-JWTs except the final one. It is optional for Key Binding to be used for the final KB-SD-JWT. When it is used, the Delegate Holder’s public key information is included in the KB-SD-JWT payload of the final KB-SD-JWT. This allows the Delegate Holder to create a KB-JWT in future presentations using the private key associated with the included public key, demonstrating proof of possession.

## Verification {#concepts-verification}

At a high level verification works as follows:

* The Verifier receives a dSD-JWT or dSD-JWT+KB from the Delegate Holder.
* The Verifier splits the dSD-JWT into a chain with an SD-JWT, one or more KB-SD-JWT and (in the case of a dSD-JWT+KB) a final KB-JWT.
* The Verifier verifies the first SD-JWT+KB using the Issuer key, using the KB-SD-JWT that immediately follows it as the KB-JWT.
* For each KB-SD-JWT, the Verifier verifies it as an SD-JWT+KB. The key from the `cnf` claim of the previous SD-JWT is used.
* If required by policy, the final KB-SD-JWT MUST also be validated as an SD-JWT+KB, along with the transaction binding data included there.

# Formats

## dSD-JWT and dSD-JWT+KB Data Formats

A dSD-JWT with a single delegation is composed of:

* A SD-JWT
  * i.e. An issuer-signed JWT
  * zero or more disclosures
* A KB-SD-JWT
  * Serves as the KB-JWT for the preceding SD-JWT
  * This is also the SD-JWT containing the Delegated Payload.

A dSD-JWT+KB with a single delegation is composed of:

* A dSD-JWT whose KB-SD-JWT is a KB-SD-JWT+KB
* A KB-JWT

A dSD-JWT or dSD-JWT+KB with multiple delegations is composed of:

* A SD-JWT
* Two or more KB-SD-JWTs
* When the format is dSD-JWT+KB, a KB-JWT.

### Compact Serialization

The dSD-JWT format extends the SD-JWT format defined in [@!RFC9901] Section 4 by appending a tilde character followed by a KB-SD-JWT:

```example
<SD-JWT>~~<KB-JWT>~<Delegated Disclosure 1>~...~<Delegated Disclosure M>~
```

The \<KB-JWT\> along with its disclosures is called a KB-SD-JWT. In the examples in this section, \<SD-JWT\> and \<KB-SD-JWT\> denote the respective structure without its trailing tilde character.

The dSD-JWT+KB format further extends the dSD-JWT format by appending a delegate KB-JWT:

```example
<SD-JWT>~~<KB-SD-JWT>~<delegate KB-JWT>
```

This can be chained by replacing the KB-JWT with another KB-SD-JWT instead:

```example
<SD-JWT>~~<KB-SD-JWT 1>~~...~~<KB-SD-JWT n>~<delegate KB-JWT>
```

To process a dSD-JWT or a dSD-JWT+KB, the string is split on \~ as usual. The resulting array of components MUST have exactly one empty component between the last component of each SD-JWT or KB-SD-JWT and the following KB-SD-JWT. The following KB-SD-JWT is then used as the KB-JWT for the preceding SD-JWT.

dSD-JWT+KB and dSD-JWT formats are differentiated by a trailing \~ for dSD-JWT.

### JSON Serialization

For both the General and Flattened JSON Serialization, the dSD-JWT or dSD-JWT+KB is represented as a JSON object. The only change in encoding is to the format of the `kb_jwt` unprotected header parameter ([@!RFC9901] Section 8.1), whose value now MUST conform to the General or Flattened JSON Serialization of an SD-JWT. The `sd_hash` and `issuer_jwt_hash` digests MUST be computed over the equivalent Compact Serialization as defined in [@!RFC9901, section 8.1].

### Delegate Payload Disclosure

The delegate payload disclosure is an Array disclosure, which is the base64url encoding of `[salt, JSON Object Payload]`.

The Delegate Disclosures are created as per [@!RFC9901] Section 4.2.

The Delegate KB-JWT is a KB-JWT as per [@!RFC9901] Section 4.3 except that the REQUIRED `sd_hash` is calculated over the preceding KB-SD-JWT and its associated disclosures.

### KB-SD-JWT and KB-SD-JWT+KB {#kb-sd-jwt}

This specifies two new extensions to the KB-JWT. The following additional claims are included:

* “*delegate\_payload*”: An array of JSON Objects. If it contains more than one element then they MUST all be replaced with disclosures. During the presentation of a dSD-JWT from a Delegate Holder to a Verifier, exactly one of these MUST be disclosed.
  * When delegating from a Holder to a new Delegate Holder, multiple values being present allows for multiple dSD-JWTs to be delegated with a single signature, which can be convenient when using a signing key that requires a user action per signing event. All elements in `delegate_payload` share the security claims of the base KB-SD-JWT payload.

KB-SD-JWTs MUST conform to all the requirements of a KB-JWT and an SD-JWT except as listed below:

KB-JWT changes:

* The `typ` parameter value MUST be replaced with "kb+sd-jwt" for a KB-SD-JWT, and "kb-sd-jwt+kb" for a KB-SD-JWT+KB.
  * If the `typ` is KB-SD-JWT+KB then the base KB-SD-JWT payload MUST include a `cnf` claim.
* The `sd_hash` parameter is OPTIONAL. If it is not present it MUST instead include a `issuer_jwt_hash` parameter that hashes over only the preceding Issuer-signed jwt or KB-SD-JWT+KB and not any disclosures.

When present, the `sd_hash` is calculated over the preceding SD-JWT or KB-SD-JWT, including its disclosures, as described in [@!RFC9901,Section 4.3.1]. Both `sd_hash` and `issuer_jwt_hash` use the hash algorithm of the preceding Issuer-signed JWT or KB-SD-JWT+KB, as defined in [@!RFC9901] Section 4.3.1.

### Security Claim Semantics {#claim-semantics}

A dSD-JWT contains security claims in each KB-SD-JWT. When delegated to a new Delegate Holder, the claims in the KB-SD-JWT mean the following:

* `cnf`: The public key of the new Delegate Holder receiving the delegation. For future Delegate Holders and Verifiers, this is the public key used to verify the signature of the next component in the chain.
* `iat`: The time at which the delegator created this delegation. For future Delegate Holders and Verifiers, this records when this link in the chain was issued.
* `exp`: The expiration time of this delegation. Future Delegate Holders cannot use or further delegate the credential past this time, and the validity window MUST monotonically narrow across the chain (`exp` MUST NOT be later than any preceding `exp`). For Verifiers, the presentation is invalid if any component in the chain has expired.
* `nbf`: The earliest time at which this delegation is valid. Future Delegate Holders cannot use the credential before this time, and the validity window MUST monotonically narrow across the chain (`nbf` MUST NOT be earlier than any preceding `nbf`). For Verifiers, the presentation is invalid if the current time is before `nbf` of any component in the chain.
* `aud`: The intended recipient of this delegation step (the new Delegate Holder). For future Delegate Holders and Verifiers, this identifies the recipient of that prior delegation step rather than the audience of subsequent delegations or the final presentation (audience binding to a final Verifier is provided by `aud` in the final KB-JWT).
* `nonce`: The challenge provided by the receiving Delegate Holder for this delegation step. For future Delegate Holders and Verifiers, this value pertains only to that prior delegation step (challenge binding to a final Verifier is provided by `nonce` in the final KB-JWT).
* `sd_hash` and `issuer_jwt_hash`: The digest binding this KB-SD-JWT to the preceding component in the chain. `sd_hash` binds to the preceding component and its disclosures, preventing the new and future Delegate Holders from omitting those disclosures. `issuer_jwt_hash` binds only to the preceding JWT, allowing the new and future Delegate Holders to omit disclosures from the preceding component. Future Delegate Holders and Verifiers use this digest to verify the binding to the preceding component.

# Verification {#verification}

To perform verification of an dSD-JWT or dSD-JWT+KB the following steps must be followed.

1. Split the dSD-JWT into its component SD-JWTs
   1. For a dSD-JWT this will be:
      * A SD-JWT
      * zero or more KB-SD-JWTs with `typ` "kb-sd-jwt+kb"
      * one KB-SD-JWT with `typ` "kb+sd-jwt" or "kb-sd-jwt+kb"
   2. For a dSD-JWT+KB this will be:
      * A SD-JWT
      * One or  more KB-SD-JWTs with `typ` "kb-sd-jwt+kb"
      * One KB-JWT
2. Validate and process the initial SD-JWT according to [@!RFC9901] Section 7.1.
3. For each KB-SD-JWT except the final one:
   1. Validate and process it according to [@!RFC9901] Section 7.1
      * The `cnf` claim of the preceding component is used as the Issuer public key.
      * Because `aud` and `nonce` on a KB-SD-JWT apply to the delegation step to its Delegate Holder, the Verifier MUST NOT require them to match the Verifier's own identifier or challenge.
   2. Verify that there is exactly one disclosed element in the `delegate_payload` array.
   3. If the `sd_hash` claim is present, calculate the digest over the preceding SD-JWT or KB-SD-JWT and its disclosures, as described in [@!RFC9901, Section 4.3.1], and verify that it matches the value of the `sd_hash` claim.
   4. Otherwise, verify that the `issuer_jwt_hash` is present and matches the base64url encoded digest of the preceding Issuer-signed JWT or KB-SD-JWT+KB.
   5. Verify the `typ` in the JOSE header is "kb-sd-jwt+kb"
4. For the final KB-SD-JWT:
   1. Validate and process it according to 3.1 \- 3.4
   2. If the credential is a dSD-JWT+KB then the `typ` MUST be "kb-sd-jwt+kb", otherwise it MUST be "kb+sd-jwt" or "kb-sd-jwt+kb"
5. If Key Binding is required
   1. If the credential is a dSD-JWT (without Key Binding), the Verifier MUST reject the presentation, as per [@!RFC9901, Section 7.3].
   2. Follow step 5 of [@!RFC9901, Section 7.3] to verify the KB-JWT, using the final KB-SD-JWT to retrieve the Delegate Holder public key.
   3. Calculate the digest over the final KB-SD-JWT+KB and its disclosures as described in [@!RFC9901, Section 4.3.1], and verify that it matches the value of the `sd_hash` claim.

If any of the steps fail then the presentation is invalid and processing MUST be aborted. Otherwise the list of processed SD-JWT and KB-SD-JWT payloads MAY be passed to the application to be used for their intended purpose.

## Verification by a Delegate Holder

When a Delegate Holder receives a delegated credential, it validates the chain using steps 1 through 4 above, except that on the newly created KB-SD-JWT:

* The `delegate_payload` array MAY have more than one disclosed element.
* The Delegate Holder verifies `aud`, `nonce`, and `iat` against the delegation exchange, and (for "kb-sd-jwt+kb") verifies that `cnf` corresponds to its key.

# Delegation Models {#delegation-models}

This specification defines the dSD-JWT and dSD-JWT+KB data formats, their verification rules, and the requirements a delegation process MUST satisfy in (#delegation-requirements). It does not normatively define a specific wire protocol, transport, or architecture for performing delegation; protocol-specific delegation bindings are left to companion or transport specifications. Subsections (#delegation-through-presentation), (#delegation-through-issuance), and (#delegation-models-comparison) are non-normative.

In multi-hop delegation chains, a Delegate Holder acts in the delegator role when delegating further to a subsequent Delegate Holder; the requirements and models below apply equally to each hop.

## Requirements for a Delegation Process {#delegation-requirements}

Regardless of the protocol or architecture used to perform delegation, a Holder (or delegating Delegate Holder) creating a dSD-JWT MUST be able to determine or obtain the following inputs and satisfy the corresponding requirements from (#formats) and (#verification):

* **Format and key binding:** The Holder MUST determine whether the new KB-SD-JWT will support Key Binding (a KB-SD-JWT+KB with `typ` "kb-sd-jwt+kb", enabling the Delegate Holder to later present a dSD-JWT+KB or delegate further) or not (a KB-SD-JWT with `typ` "kb+sd-jwt"). When producing a KB-SD-JWT+KB, the Holder MUST obtain the Delegate Holder's public key to include in the `cnf` claim; the delegation protocol SHOULD ensure that the Delegate Holder demonstrates proof of possession of the corresponding private key (or provide equivalent assurance of key ownership).
* **Delegated claims and disclosures:** The Holder MUST determine the `delegate_payload` element(s) to include and which claims within them are selectively disclosable (producing the corresponding disclosures as specified in (#kb-sd-jwt) and (#delegate-payload-disclosure)), including whether multiple `delegate_payload` elements are delegated under a single signature.
* **Preceding disclosures and hash binding:** The Holder MUST determine which disclosures from the preceding SD-JWT or KB-SD-JWT to provide to the Delegate Holder and MUST bind the KB-SD-JWT using either `sd_hash` (preventing the Delegate Holder from omitting those disclosures) or `issuer_jwt_hash` (allowing the Delegate Holder to omit them), as specified in (#selective-disclosure) and (#kb-sd-jwt).
* **Security and validity claims:** The Holder MUST populate the outer KB-SD-JWT security claims in accordance with (#claim-semantics), including `iat`, `exp` (and optional `nbf`) subject to monotonic validity narrowing, as well as `aud` identifying the receiving Delegate Holder and `nonce` for the delegation exchange.
* **Delivery for verification:** The Holder MUST provide the resulting dSD-JWT (including all selected disclosures) to the Delegate Holder so that the Delegate Holder can verify the chain as specified in (#verification-by-a-delegate-holder).
* **Revocation metadata (if supported):** If Verifier-checked revocation is used for the delegation, the Holder MUST include the applicable status reference claim in the KB-SD-JWT, and the referenced status information MUST be hosted and made accessible to Verifiers (see (#delegate-sd-jwt-revocation)).

## Delegation through Presentation {#delegation-through-presentation}

This subsection is non-normative.

Delegation through presentation is a one-shot delegation modeled on a credential presentation flow — for example, extending OpenID4VP [@OIDF.OID4VP] by using `transaction_data` in the presentation request to carry delegation parameters alongside the Delegate Holder's key material.

~~~ ascii-art
+------------------+   One-shot delegation   +------------------+
|      Holder      | ----------------------> | Delegate Holder  |
+------------------+        (dSD-JWT)        +------------------+
                                                      |
                                        Presents      |
                                        dSD-JWT /     |
                                        dSD-JWT+KB    v
                                             +------------------+
                                             |   Verifier(s)    |
                                             +------------------+
~~~
Figure: Delegation through Presentation (one-shot flow).

This model is most suitable when the Holder can manually manage the delegation at the Delegate Holder (for instance, inspecting or cancelling it through controls offered by the Delegate Holder) and does not need a long-lived connection between the Holder and the Delegate Holder. Because no persistent channel is maintained, it avoids standing server-side delegation infrastructure on the Holder side for basic delegation.

The main trade-offs of delegation through presentation are:

* **No refresh or updates:** Because there is no ongoing channel, the Holder cannot refresh the credential or update constraints after delegation. The delegation is limited both to the lifespan (`exp`) of the original delegation and to the expiration (`exp`) of the original credential itself (since a delegated credential cannot remain valid past the underlying SD-JWT and cannot be refreshed if the original credential is reissued). Extending or modifying the delegation requires initiating a new delegation flow.
* **No built-in usage visibility:** The flow does not provide a return channel for the Delegate Holder to report presentation or transaction history back to the Holder.
* **Revocation requires hosted infrastructure:** Delegation through presentation can still support revocation (for example, via a revocation or status list referenced in the KB-SD-JWT), but doing so requires some entity to host and distribute the revocation list to Verifiers, similar to the infrastructure needed in the delegation-through-issuance model. Without such an entity, deployments typically rely on short `exp` lifetimes, narrow constraints, or manual management at the Delegate Holder.

An example use case for delegation through presentation is delegating a credential to an agent that the Holder can also directly control and manage, such as a user-operated or user-managed AI agent performing a bounded task.

## Delegation through Issuance {#delegation-through-issuance}

This subsection is non-normative.

Delegation through issuance uses an issuance-style architecture (for example, building on or inspired by credential issuance protocols such as OpenID4VCI [@OIDF.OID4VCI]) in which a long-lived, bi-directional channel is established between the Holder and the Delegate Holder.

~~~ ascii-art
+--------------------+
|       Holder       |
+--------------------+
          ^
          | Bi-directional (manage / sign)
          v
+--------------------+     Optional status check
| Delegation Server  | <-------------------------+
+--------------------+                           |
          ^                                      |
          | Bi-directional                       |
          | (issue / update / history / revoke)  |
          v                                      |
+--------------------+                           |
|  Delegate Holder   |                           |
+--------------------+                           |
          |                                      |
          | Presents dSD-JWT / dSD-JWT+KB        |
          v                                      |
+--------------------+                           |
|    Verifier(s)     | --------------------------+
+--------------------+
~~~
Figure: Delegation through Issuance (long-lived bi-directional channel via a Delegation Server).

This long-lived relationship supports capabilities that one-shot delegation does not:

* **Credential refresh and updates:** The Holder can issue refreshed dSD-JWTs (allowing shorter `exp` lifetimes while supporting ongoing use) or update delegated claims and constraints over time.
* **Transaction history:** The Delegate Holder can report presentation or transaction history back to the Holder for oversight and auditing.
* **Revocation and lifecycle management:** The architecture supports communicating revocations or updates and naturally pairs with server-hosted status or revocation lists checked by Verifiers.

Because Holder wallets typically reside on end-user devices that are not continuously online or directly reachable as servers, delegation through issuance generally requires a delegation server to facilitate the long-lived connection and host status information. The delegation server role can be played by the wallet provider, the credential Issuer, or a trusted third party.

Introducing a delegation server brings additional operational complexity and privacy implications: an intermediary relaying delegated credentials, updates, or transaction history can observe sensitive claims and usage patterns across the Holder's delegations. Preserving privacy therefore requires protections such as end-to-end encryption between the Holder and the Delegate Holder so that the delegation server cannot inspect relayed payloads.

An example use case for delegation through issuance is delegating an ongoing capability to a long-running or autonomous agent that needs periodic credential refresh, usage reporting back to the Holder, and managed revocation.

## Comparison of Delegation Models {#delegation-models-comparison}

This subsection is non-normative.

| Dimension | Delegation through Presentation | Delegation through Issuance |
| :--- | :--- | :--- |
| Interaction pattern | One-shot presentation-style exchange (e.g., OpenID4VP `transaction_data`) | Long-lived, bi-directional issuance-style channel (e.g., OpenID4VCI-style) |
| Holder-side infrastructure | None for basic delegation (unless hosting revocation lists) | Typically requires a delegation server (wallet provider, Issuer, or trusted third party) |
| Refresh and updates | Not supported; bounded by original delegation and original credential lifespan (`exp`) | Supports credential refresh and constraint updates |
| Transaction history | Not provided by the delegation flow | Can be reported back to the Holder over the channel |
| Revocation | Possible if an entity hosts and distributes a revocation list; otherwise short `exp` and manual control | Supports channel updates/revocation and server-hosted revocation lists |
| Privacy considerations | Direct exchange; no delegation server in the path | Delegation server introduces visibility risk; end-to-end encryption between Holder and Delegate Holder is needed to preserve privacy |
| Typical fit | Short-lived tasks or agents the Holder can manually manage at the Delegate Holder | Ongoing delegations requiring refresh, audit history, and managed revocation |
Table: Comparison of Delegation Models.

# Security Considerations

Security Considerations as described in [@!RFC9901] also apply to delegate SD-JWTs. When the Holder is performing a delegation, they are acting as an Issuer of an SD-JWT and so all security considerations of an issuer apply to them.

## Mandatory verification of delegate SD-JWT Chain

It is critical that the Verifier verifies each KB-SD-JWT in the chain and ensures that it is bound to the preceding Issuer JWT or KB-SD-JWT with the `sd_hash` or `issuer_jwt_hash`. Without verifying the binding in both directions a malicious Delegate Holder may mis-match parts of the chain if the Holder `cnf` is reused.

## Delegation Policy

An Issuer or Holder that wishes to limit delegation MAY include such constraints as visible claims in the Issuer signed JWT or KB-SD-JWT+KB.

## Delegate SD-JWT Revocation

While traditional mechanisms of credential revocation can be used with delegate SD-JWTs, they present a practical challenge as, unlike a traditional Issuer, an individual Holder can not easily distribute revocation information to Verifiers.

Having a short `exp` and using claims to constrain the usage of the delegated SD-JWT limits this problem, as do cases where the Holder and the Delegate Holder are managed by the same entity.

As discussed in (#delegation-models), supporting Verifier-checked revocation in either delegation through presentation or delegation through issuance requires an entity (such as a delegation server or wallet backend) to host and distribute revocation information to Verifiers.

# Privacy Considerations

The privacy considerations in [@!RFC9901] Section 10 also apply to Delegate SD-JWTs.

When a delegation server facilitates delegation as described in (#delegation-through-issuance), additional protections such as end-to-end encryption between the Holder and the Delegate Holder may be necessary to prevent the delegation server from observing delegated claims or transaction history.

<reference anchor="OIDF.OID4VCI" target="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html">
      <front>
        <title>OpenID for Verifiable Credential Issuance 1.0</title>
        <author initials="T." surname="Lodderstedt" fullname="Torsten Lodderstedt">
          <organization>SPRIND</organization>
        </author>
        <author initials="K." surname="Yasuda" fullname="Kristina Yasuda">
          <organization>SPRIND</organization>
        </author>
        <author initials="T." surname="Looker" fullname="Tobias Looker">
          <organization>Mattr</organization>
        </author>
        <author initials="P." surname="Bastian" fullname="Paul P. Bastian">
          <organization>Bundesdruckerei</organization>
        </author>
        <date day="16" month="September" year="2025"/>
      </front>
</reference>

<reference anchor="OIDF.OID4VP" target="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html">
      <front>
        <title>OpenID for Verifiable Presentations 1.0</title>
        <author initials="O." surname="Terbu" fullname="Oliver Terbu">
         <organization>Mattr</organization>
        </author>
        <author initials="T." surname="Lodderstedt" fullname="Torsten Lodderstedt">
          <organization>SPRIND</organization>
        </author>
        <author initials="K." surname="Yasuda" fullname="Kristina Yasuda">
          <organization>SPRIND</organization>
        </author>
        <author initials="D." surname="Fett" fullname="Daniel Fett">
          <organization>Authlete</organization>
        </author>
        <author initials="J." surname="Heenan" fullname="Joseph Heenan">
          <organization>Authlete</organization>
        </author>
       <date day="9" month="July" year="2025"/>
      </front>
</reference>

<reference anchor="IANA.JWT" target="https://www.iana.org/assignments/jwt">
 <front>
  <title>JSON Web Token Claims</title>
  <author><organization>IANA</organization></author>
</front>
</reference>

<reference anchor="IANA.MediaTypes" target="https://www.iana.org/assignments/media-types/media-types.xhtml">
  <front>
    <author fullname="IANA"></author>
    <title>Media Types</title>
  </front>
</reference>

{backmatter}

# IANA Considerations

## JSON Web Token Claims Registration

This specification requests registration of the following Claims in the
IANA "JSON Web Token Claims" registry [@IANA.JWT] established by [@!RFC7519].

*  Claim Name: `issuer_jwt_hash`
*  Claim Description: Digest of the Issuer-JWT to which the KB-SD-JWT is tied
*  Change Controller: IETF
*  Specification Document(s):  [[ (#kb-sd-jwt) of this specification ]]

## Media Type Registration

This section requests registration of the following media types [@RFC2046] in
the "Media Types" registry [@IANA.MediaTypes] in the manner described
in [@!RFC6838].

To indicate that the content is a Key Binding SD-JWT:

* Type name: application
* Subtype name: kb+sd-jwt
* Required parameters: n/a
* Optional parameters: n/a
* Encoding considerations: binary; A Key Binding SD-JWT is a SD-JWT; SD-JWT values are a series of base64url-encoded values (some of which may be the empty string) separated by period ('.') and tilde ('~') characters.
* Security considerations: See the Security Considerations section of [[ this specification ]] and [@!RFC9901].
* Interoperability considerations: n/a
* Published specification: [[ this specification ]]
* Applications that use this media type: Applications utilizing a JWT based proof of possession mechanism with further selective disclosure.
* Fragment identifier considerations: n/a
* Additional information:
   * Magic number(s): n/a
   * File extension(s): n/a
   * Macintosh file type code(s): n/a
* Person & email address to contact for further information: Gareth Oliver, gco@google.com
* Intended usage: COMMON
* Restrictions on usage: none
* Author: Gareth Oliver, gco@google.com
* Change Controller: IETF
* Provisional registration?  No

To indicate that the content is a Key Binding SD-JWT+KB:

* Type name: application
* Subtype name: kb-sd-jwt+kb
* Required parameters: n/a
* Optional parameters: n/a
* Encoding considerations: binary; A Key Binding SD-JWT+KB is a SD-JWT+KB; SD-JWT values are a series of base64url-encoded values (some of which may be the empty string) separated by period ('.') and tilde ('~') characters.
* Security considerations: See the Security Considerations section of [[ this specification ]] and [@!RFC9901].
* Interoperability considerations: n/a
* Published specification: [[ this specification ]]
* Applications that use this media type: Applications utilizing a JWT based proof of possession mechanism with further selective disclosure.
* Fragment identifier considerations: n/a
* Additional information:
   * Magic number(s): n/a
   * File extension(s): n/a
   * Macintosh file type code(s): n/a
* Person & email address to contact for further information: Gareth Oliver, gco@google.com
* Intended usage: COMMON
* Restrictions on usage: none
* Author: Gareth Oliver, gco@google.com
* Change Controller: IETF
* Provisional registration?  No

# Acknowledgments

TODO

# Document History

-00

* Initial Working Group Draft (adopted from draft-gco-oauth-delegate-sd-jwt)

[[ pre Working Group Adoption: ]]

-01

* editorial fixes
* change kb+sd-jwt+kb to kb-sd-jwt+kb

-00

* Initial Version
