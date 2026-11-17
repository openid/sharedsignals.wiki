## Agenda
- [PR to add complex subjects in CAEP Interop Profile](https://github.com/openid/sharedsignals/pull/366)
- [PR to remove RS256 from CAEP Interop Profile](https://github.com/openid/sharedsignals/pull/368)
- [Updates to SSF and CAEP spec to represent agent, workload as subject, principal](https://github.com/openid/sharedsignals/pull/362)
- [Add SET signing algorithm negotiation to SSF](https://github.com/openid/sharedsignals/pull/355)
- [Clarify handling of JSON null for OPTIONAL stream configuration properties](https://github.com/openid/sharedsignals/pull/369)


## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Mike Kiser (SailPoint)
- Thomas Darimont (OIDF)
- Apoorva Deshpande (Okta)
- Sahil Mukhija (CVS Health)
- Victor Ajayi (Fideby)
- David McNeely (Delinea)
- Vatsal Gupta
- Yair Sarig (Omnissa)
- Debayan Basu (Independent)
- Sean O'Dell (CVS Health(At))

## Notes
### Complex Subjects PR
- (Atul) Did we discuss adding Opaque as a required subject type? (outside the verification event)
- (Yair) It wasn't required outside of verification, but they need it for "session revoked". I don't need it, but everyone understand that it is required for verification (see: https://openid.net/specs/openid-sharedsignals-framework-1_0-final.html#section-8.1.4.1).
- (Atul) Concerned that this will require every implementer to implement Opaque
- (Yair) Everyone already supports Opaque because of the Verification event requirement
- (Apoorva) That's not a fair assumption
- (Yair) I'd just like to recognize the [comment here](https://github.com/openid/sharedsignals/issues/351#issuecomment-6898704873), which mentioned their use of Opaque 
- (Thomas) In the SSF spec, the subject matching example, opaque is used there (see: [8.1.3.1. Subject Matching](https://openid.net/specs/openid-sharedsignals-framework-1_0-final.html#section-8.1.3.1).
- (Atul) I'm uncomfortable making this a requirement for everyone, fearing that people won't adopt the certification program if they haven't implemented stuff in it.
- (Yair) I'm OK to make the change such that only the complex subject with an email and an iss_sub member.

### SET signing algorithm negotiation
- (Atul) Didn't we decide in the last call to not require the change to SSF right now, but implement it in the conformance test?
- (Atul) You should be prepared to accept certain alg
- (Thomas) what about what can I send?
- (Thomas) Joseph will join
- (Atul) We don't do the negotiation right now, conformance tests would have config outside to decide which algo to be chosen
- (Joseph) If the WG is agreed that we need to have a choice of algorithms, then the WG needs to decide which ones should be supported in the conformance tests
- (Thomas) We are suggesting to add it back to the interop profile?
- (Thomas) My assumption in approving the PR was that it would only be used with SSF 1.1 (which has the algorithm negotiation to be added). I'm surprised that we are not changing SSF now.
- (Apoorva) We have also punted all other negotiation aspects from the SSF spec. I'm suggesting that we should not add any negotation right now to the SSF spec.
- (Atul) So Thomas is not OK with approving Apoorva's PR if we are not going to SSF 1.1 (with the negotiation in it)
- (Atul) Which algorithms are supported by FAPI?
- (Joseph) PS256, ES256, ED-DSA right now. (See: [ FAPI 2.0 SP 5.4. Cryptography and secrets](https://openid.net/specs/fapi-security-profile-2_0-final.html#section-5.4.1-2.1.1))
- (Atul) RS256 is excluded?
- (Joseph) Yes, due to the implementation quality issues, that we have discussed before.
- (Atul) We either require all implementers to support the set of algorithms we agree on (say, RS256, PS256, ES256, and ED-DSA), or we require SSF 1.1, which will have negotiation in it.
- (Yair) We need to be clear what this means (to implement an algorithm). Is it sufficient for a transmitter to support only one of the algorithms?
- (Atul) Yes, that's my understanding: Transmitters can support a subset, but receivers need to support everything.
- (Thomas) Why is adding the negotation so complicated - we already have the PR for it. It gives a lot of benefits - crypto agility and PQC readiness.
- (Atul) Let's do that - we should do a 1.1 version of the spec, since I don't see a way around it.
- (Atul) We can do 1.1 in a way that is backward compatible (SSF 1.0 transmitters are assumed to be RS256)
- (Apoorva) If we do this, then we need to understand the impact on streams - streams will need to be re-created.
- (Yair) So if a future transmitter needs to drop RS256, then what is the process of switching the existing streams to the new algorithms?
- (Thomas) You can use the version indicator in the metadata to determine the capabilities of the transmitter.
- (Yair) If a transmitter decides to drop RS256, what is the process to upgrade the streams?
- (Apoorva) I don't like the way of indirectly communicating the capabilties based on the version. Perhaps we can reduce this PR to only specify what the Transmitter is capable of, and not have negotiation
- (Thomas) To answer Yair's point: If you had RS256 streams, and the Tx decides to drop it later, existing streams should work just as before (with RS256), but new streams would use the other algorithm(s)
- (Atul) - we wanted to be clear on the Tx declaring the algos and the receiver may not be able to accept those. So it was a race condition. This is why we wanted to include the negotiation - Reply to Apoorva. The other way is the Rx opens a stream to the Tx IF it supports all algos the Tx supports.
- (Apoorva) - Just like the Rx needs to know about the well-known endpoint and use that?
- (Atul) What if the Rx does not support one of the algos? Apoorva agrees
- (Yair) When the Rx asks for a stream it needs to be responded to all those algos that are supported. The Tx needs to be aware that it cannot signed existing SET's for the stream that is using an outdated algo or revoked algo.
- (Atul) 1st choice - we define a set of required algos in the IOP. 2nd Choice - we include the negotiation part in the SSF profile and make the IOP dependent on it. 
- (Thomas) - Even if we support FAPI and other algos he needs a way to have those to state that it is certified for 256, as an example.
- (Atul) The Conformance tests need to support all algo
- (Thomas) then the tests must show that maybe a receiver does NOT support all the supported algos? What happens if its on push vs pull? What is the error?
- (Sean) When we rolled this out at Disney, we chose one algorithm. It's more work for a Receiver to support an algorithm than it is for the Transmitter to support a particular receiver. It's going to be a lot of work for the conformance test to test all of the algorithms.
- (Thomas) It's difficult if you cannot tell what you support
- (Sean) For every new algo we had to support, it became an NxN problem. The test suite exploded. Just pick one.
- (Sean) Having done it once, I won't certify if I have to support all algorithms.
- (Sean) When I did the OIDC testing, they didn't have me do various algorithms.
- (Thomas) Can we make this backward compatible such that it is optional to choose which algorithm. There is no way around negotiation to do that.
- (Apoorva) There is optionality in the current conformance tests - push vs. poll. You could be certified, but not compatible in that way.
    - (Atul) I am not happy with that outcome
- (Thomas) We need to restrict the scope of 1.1 to be just crytpo agility



## Action Items