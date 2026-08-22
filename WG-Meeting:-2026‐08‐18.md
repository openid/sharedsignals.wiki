## Agenda
- Interop Review Period Open: https://openid.net/public-review-period-for-proposed-openid-caep-interoperbility-profile-final-specification/
- Mike's versioning PR Update (or lack therof) ([#310](https://github.com/openid/sharedsignals/pull/310))
- AOB

## Attendees
- Mike Kiser (SailPoint)
- John Marchesini (Jamf)
- Thomas Darimont (OIDF)
- Vatsal Gupta
- Debayan Basu (Independent)
- Yair Sarig (Omnissa)
- Matt Topper (UberEther)
- Sahil Mukhija (CVS Health)

## Notes

### Interop Review Period Open
- (Yair) - there was talk about updating the spec - are we going to do that?
- (Thomas) - we talked about adding risk level change as another event that was possible. (changes are allowed as long as the WG agrees to it), and would not prolong the review content of the spec
- (Yair ) - and the complex format allowed as well
- (Kiser) - I'll formally writeup those changes as an issue that we can formally adopt at the meeting next week


### Versioning PR Update (Brief)
- (Kiser) - Kiser to update this issue and file the pull request this week to settle this issue

### Consider adding Risk Level Changed as use-case in CAEP IOP
- (Thomas) - We got a request to add Risk Level Changed as supported use-case in the CAEP Interop Profile: [Issue 347](https://github.com/openid/sharedsignals/issues/347)
- (Thomas) - I sent a PR for the change to discuss: [PR 349](https://github.com/openid/sharedsignals/pull/349)
- (Yair) - The other requested change was about supporting complex subjects

### Consider adding a unique token identifier to Session Established CAEP Events
https://github.com/openid/sharedsignals/issues/348

- (Debayan) - it only captures the external ID. So you if you have to trace back the session...

"Currently, the only correlation claim can be ext_id that provides the RP session identifier, but it does not provide the exact token or assertion identifier that establishes that session.

Proposal: Update section 3.6.1 to introduce the additional proposed claim to capture a unique token identifier, id for SAML assertion and jti for OIDC token, and update the example event on section 3.6.2. The proposed claim may be used by the IdP to detect token replays on the RP and / or further analysis."

Apporva suggested sub_id, but this may be an issue not as related to sub_id

- (Yair) this is similar to some device change info - not really related to sub_id. 
We decided to add additional details in the payload for device change id. (it was never put into place due to lack of a PR at hist point)
- (Debayan) - or the ext_id which is now a literal, but maybe that can be turned into a complex type
- (Yair) you are suggesting to have another top level claim? ext_id? 
- (Debayan) ext_id is already there - in the session_established event (it's already there). Could also be a standard approach across events. 
- (Yair) so part of the payload was the device change - same with ext_id (part of the payload)
- (Debayan) - we'd have to mod it to be complex or update the field entirely. (it could be generic, and then depending on the event type)
- (Yair) - we had a general filed in device type for more info, but we didn't put it in, because it was not  helpful. How would it help interoperability in this case?
This is not just about the identity, it can be other information.
Let's say we add it to the session presented type, if you don't specify what info it is, it may not be as helpful. (specific then to each event type)
- (Debayan) the intent it to put an extendable complex format? 
- (Yair) - you in your case want to extend the identity.
- (Debayan) - yes, but not sure that every environment needs that level of specficity. Could be treated as optional.


### CISA FYI, I just had an update from CISA ,that the NIST IR 8587 Protecting Tokens and Assertions from Forgery, Theft, and Misuse: Implementation Recommendations for Agencies 
- (Gail) - CISA indicated that the final version should be coming out soon, along with a threat document. 
https://csrc.nist.gov/pubs/ir/8587/ipd
May want to amplify / comment on that once it comes out.

### WISE Proposal
- (Vatsal) - any update on the WISE profile?
Mike  and Sean to assess WISE and IITP (And agentic) and then propose a way forward . . 

### Conformance / Interop
- (Thomas) - pull request filed for risk level change addition . . . 
Limited feedback received from testers, clarifying on those responses and usability in receiver testing (and what the implementer needs to do)
- (Gail) Do you have all the testers you need? There was a gap before...
- (Thomas) one more poll receiver if possible... (test log would be appreciated)
and one more poll transmitter  if possible . . . 
(so far only caep.dev and keycloak)
- (Gail) is that a nice to have or a must have?
- (Thoams) it's an unwritten rule that we need 3 different instances to prove that it works. I'm confident that it *should* work without them, but . . . 
- (Gail) the decision could be made then...

### Are thre any other SSF working group requirements for the second half of 2026?
- (Gail) interop requirements for the rest of the year? (with this is it finalized / verified)
- (Kiser)_ Kiser to check and provide feedback. . . 
- (Thomas) 1.1 changes would cause updates in the confomrance suite. . . 



## Action Items


## Misc
