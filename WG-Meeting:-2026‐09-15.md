## Agenda
- Note Well
- Decision to restart review of the CAEP Interop Spec
- 1.1 PR

## Attendees
- Yair Sarig (Omnissa)
- Thomas Darimont (OIDF)
- Joseph Heenan
- Atul Tulshibagwale (CrowdStrike)
- Tom Sato (MyAuberge KK)
- Matt Topper (UberEther)
- John O'Leary (WinMagic)
- John Marchesini (Jamf)

## Notes
### Note Well
- This meeting is under the OpenID Note Well and the Note Really Well policies (https://openid.net/policies/)

### Restarting the review of the CAEP Interop Spec
- (Atul) Everyone agrees that it should be restarted.
- (Mike L) As staff, I've offered guidance on this matter, and there was consensus internally:
    - There's nothing wrong with restarting the review period.
    - The restart is required given the magnitude of the proposed changes.
    - If we extend it, it puts some pressure on the group to get it right quickly, so that we don't have to "re-restart" it.
    - Re-starting on the other hand, gives the WG more time.
- (Atul) I'm in favor of restarting, rather than extending.
    - (Yair and Tom) agree in chat 
    - (Tom) I agree with the co-chairs' recommendation. What is the scheduled end-date?
    - (Atul) Let's discuss the details of the new draft, so that we can arrive at a new timeline
    - (Mike L) I will communicate accordingly to the OpenID Foundation audience.

### Revised Interop Spec details
#### Risk level change event
- (Atul) Removing specific event types from the interop spec.
- (Yair) I'm good with this proposal.

#### RS256 algorithm
- (Joesph) There is a weakness in the RS256 algorithm, but the weakness is only applicable to encryption, whereas we're using it for signing. FAPI decided to discourage it out of caution.
- (Atul) Perhaps we can poll the big implementers and find out existing support for PS256 or other algorithms, and if there's no impact, then we can go with the FAPI recommendation.
- (Yair) It might not be sufficient to check implementation support. The question applies more to Transmitters. How does a Transmitter know which algorithms to use? One option is for the receiver to actually ask for that algorithm (negotiate it), or it could be an out-of-band communication.
- (Joseph) That's an important point. This goes into the PQC readiness question. If the requester doesn't have a way to request a particular signing algorithm, then PQC algorithms also cannot be used. Perhaps we should address this too.
- (Garry) There is urgency to the PQC question, so we need to move quickly.
- (Atul) I feel other parts of crytpography will be affected before CAEP events, so the urgency is a little less.
- (Thomas via chat) Perhaps we could expose the supported signing algs via the SSF Transmitter metadata, e.g.: "set_signing_alg_values_supported”: [“RS256”, “PS256”, “ES256”, ….]


#### Complex Subjects
- (Atul) There was agreement on the proposal sent in my email, but would like to hear opinions about it.
- (Yair) Session revoked might also require complex subjects.
- (Garry) We would like the service provider to specify the specific session rather than all sessions belonging to the user.
- (Atul) Does that mean we need to require complex subjects (at least with email + iss+sub) for transmitters and receivers?
- (Yair) Yes, it might be required.

#### Reason_admin
- (Atul) Reason_admin is required in the interop spec, but not in the CAEP spec, why?
    - (Atul) I checked with Apoorva, and the answer was that when we wrote it, it seemed like the right thing to do.

#### Restarting review
- (Mike L) We need to articulate clearly what changes have been made since the last review period, when we restart the review.

### 1.1 PR
- (Yair) We last looked at it 2-3 weeks ago, but there hasn't been much movement on it.
- PR: https://github.com/openid/sharedsignals/pull/310
- (Atul) Looks straightforward, but I need to review (which will have to come after the CAEP Interop thing is resolved.)
- (Atul) Other editors can review and merge if possible.



## Action Items
- (Atul) Poll the existing implementers for non-RS256 support
