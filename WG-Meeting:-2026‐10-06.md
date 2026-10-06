## Agenda
- New spec adoption process
- Review new issues
- Status for the creation of 1.1 draft PR: https://github.com/openid/sharedsignals/pull/310
- WISE Review process
- WISE introduction of an AGENTS.md file

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Apoorva Deshpande (Okta)
- Jeff Lombardo (AWS)
- Debayan Basu (Independent)
- Tom Sato (MyAuberge KK)
- Thomas Darimont (OIDF)
- Uzondu Enudeme (Trustaige)

## Notes
### Spec adoption process
- (Atul) Should adopted specs always live in the SSWG GitHub
- (Jeff) In AuthZen there are a number of profiles being developed, and having everything in the AuthZen repo brings complexity, especially for the HTML rendering, so that it can be shared with all parties. When I looked at the OpenID process, there was no specificaiton.
- (Jeff) I don't mind putting the spec in the SSWG once it's <>, but for the working draft, it could be elsewhere
- (Apoorva) How do we formalize the adoption? Would we change our readme to an outside repo? I raised issues related to WISE in the SSWG GitHub, and also in the other profile. This is being discussed elsewhere too.
- (Jeff) If it's WISE introducing a problem, that's a WISE issue. If it overlaps with other SSWG concerns, it is an SSWG issue.
- (Jeff) This gives more separation. If we are merging everything in the same GitHub, we should tag everything diligently.
- (Atul) There are tags right now
- (Apoorva) Is there a separate workgroup for WISE?
    - (Jeff) No.
- (Atul) I'd argue for putting everything in the SSWG GitHub. If it doesn't work out, we can consider other options.
    - (Jeff) OK

### Review New Issues
- (Atul) Can we get someone to liaise with the ITU?
    - (Tom) I can help. Who can I talk to?
    - (Atul) Start with Bjorn, since he created the issue.
- (Jeff) WISE process:
    - The authors are meeting separately, to review open issues.
    - E.g. [Apoorva's issue](https://github.com/openid/sharedsignals/issues/359) was good feedback from Apoorva. [Related issue](https://github.com/openid/ssf-wise-profile/issues/34)
    - AMR and ACR are similar things in OIDC.
    - OpenBanking then formalizes what AMR values and ACR values can be / mean
    - Similarly, someone can create a trust framework based on the spec.
    - (Apoorva) I was pointing out that the values are multi-dimentsional
        - (Jeff) AMR is multidimensional too
    - (Jeff) OIDC is the vehicle to propagate the info, not what goes into it.
    - (Apoorva) Agreed. Values should always be evaluated with some fixed policy reference. Then this boils down to the receiver deciding whethre it's an upgrade or restore. The transmitter transmitting that value is problematic.
    - (Apoorva) This is a trust level change event, and therefore it should be specified as such. The wording is not aligning.
    - (Jeff) We should break down this issue into multiple issues.
    - (Jeff) We have a Agents.readme file, which gives agents specific instructions
        - (Atul) Just put it in the PR.
- (Yair) [Version handling between Tx and Rx](https://github.com/openid/sharedsignals/issues/358)
    - Only one spec version supported currently. Does it mean that the Tx supports only that version and versions before it?
    - (Atul) When we defined the field, we decided that transmitters can provide different URLs for different versions
    - (Thomas) I have a concern with the default being ID1. There are sufficient differences between ID1 and others, that it is obviously different. In 1.1, we could omit the default to be 1.1, and absence could mean any version (possibly based on endpoint)
    - (Yair) How does a Rx know where the Tx for a particular version is? The Rx needs to know which version the Tx supports.
    - (Yair) The receiver cannot have generic endpoints that can support multiple versions
    - (Yair) Different issuers for different Receivers.
    - (Thomas - in chat) Same endpoint -> easier discovery
    - (Uzondu) I would like to support the last comment about discovery: It's a tradition, that while supporting some spec, it's expected that we use the issuer string to discover the implementation. In OID4VP, this convention was changed. It now specifies a path pattern after the issuer string. So there are benefits even if this is a back up. If the issuer can be used to discover the URLs.
        - (Atul) SSF uses the issuer string to discover the metadata.
    - (Jeff) You could use different issuer strings. Just a suggestion, not a recommendation.


## Action Items