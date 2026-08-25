## Agenda
- Versioning PR resolution ([#310](https://github.com/openid/sharedsignals/pull/310))
- Risk Level Change as a qualifying use case in the CAEP Interop Profile ([#347](https://github.com/openid/sharedsignals/issues/347) / [PR #349](https://github.com/openid/sharedsignals/pull/349))
- Complex Subjects in the CAEP Interop Profile — normative language and scope ([#351](https://github.com/openid/sharedsignals/issues/351))
- WISE and IITP Events (General Discussion)
https://derrumbe.github.io/openid-iitp/openid-iitp-wise-comparison.html

- Multi push draft updates https://datatracker.ietf.org/doc/draft-deshpande-secevent-http-multi-set-push/03/
- AOB


## Attendees
- Mike Kiser (SailPoint)
- John Marchesini (Jamf)
- Thomas Darimont (OIDF)
- Yair Sarig (Omnissa)
- Sahil Mukhija (CVS Health)
- Apoorva Deshpande (Okta)
- Jeff Lombardo (AWS)
- Jen Schreiber (CrowdStrike)
- Ashmita Chakraborty (Independent)
- Debayan Basu (Independent)


## Notes

### Versioning PR resolution
[PR #310](https://github.com/openid/sharedsignals/pull/310) — "Create 1.1 draft documents from 1.0, retaining 1.0"

Carried over from [2026-08-18](https://github.com/openid/sharedsignals/wiki/WG-Meeting:-2026%E2%80%9008%E2%80%9018).
Approach follows the OpenID4VCI/OpenID4VP sequence per the [2026-08-11](https://github.com/openid/sharedsignals/wiki/WG-Meeting:-2026%E2%80%9008%E2%80%9011) discussion.
Related: [#338](https://github.com/openid/sharedsignals/issues/338) (event profile versioning), [#340](https://github.com/openid/sharedsignals/issues/340) (base URI for SSF event types).

Note (Thomas, 08-18): 1.1 changes would require updates in the conformance suitex.

- (Mike) This PR copies over the current docs into a 1.0 version for posterity, and then renames the current to 1.1
- This needs two reviewers...


### Risk Level Change as a qualifying use case
[#347](https://github.com/openid/sharedsignals/issues/347) — [PR #349](https://github.com/openid/sharedsignals/pull/349)

For adoption. One drafting point to settle: PR #349 enumerates the risk levels inline as
"(LOW, MEDIUM, HIGH)". [#330](https://github.com/openid/sharedsignals/issues/330) proposes
adding `UNKNOWN` to that enum in CAEP, which would leave the profile carrying a stale list.
§3.1–§3.3 defer to CAEP rather than enumerating; §3.4 should match.

- (Thomas) Pull request is sent and awaiting review. 
- (Mike) Do we need to thikn about the idea mentioned in  330? 
- (Yair) I'll recreate this on the 1.1 
- (Approva) - the risk level pr (supportive) - did we discuss including all the events in the interop profile? 
- (Thomas) we discussed this, but the discussion settled around the minimum for now . . .I'm in favor of allowing all caep level events into the interop . . .but we'd need the writeup for that. Interop tests can already support all the event types, and so we could do that in the interop tests as well.
- (Apporva) Did we decide to take all of these changes, given that the clock is ticking (60 days?)
- (Thomas) - it's fine to do changes as long as it's based on community feedback and the WG agrees to do it. If we adopt all events now - what happends to the existing use cases? 
- (Apporva)- the bigger question after 1.0 if we decide to get all events, how does that impact thing?
- (Yair) the question is about what is optional and what is mandatory? if someone used one of the events that is not there is it allowed for 1.0?
- (Thomas) - the current langauge is that we have to support at least one event 
- (Thomas) - i'm in favor of risk level approval now, and then all events later on . . . we could move the adoption of all events for a later version. all may be too broad. (reviews on this PR and then move forward with the others as well as we agree on them)


### Complex Subjects in the CAEP Interop Profile
[#351](https://github.com/openid/sharedsignals/issues/351)

Raised by Yair on [2026-08-18](https://github.com/openid/sharedsignals/wiki/WG-Meeting:-2026%E2%80%9008%E2%80%9018).
Full analysis and the four decisions below are on the issue — summary here for the call:

1. **Normative language and scope** — MUST or MAY, profile-wide (§2.5) or per-event (§3.x).
2. **Where the text lives** — §2.5 already governs subjects; §3.x currently governs only
   event-specific claims.
3. **How much interpretation to require** — full interpretation of all SSF §3.3 member names,
   or a minimal "MUST NOT reject, MUST extract `user`" bar.
4. **The `opaque` carve-out** — §2.5 restricts `opaque` to the Verification event, but CAEP
   §3.5.2 identifies the device as `opaque` inside a Complex Subject.

- (Mike) - this is just a proposal
- (Yair) - one option is to add complex (MUST) in the list of interop. Another option is to say "MAY" - you'd have to adopt it to an OR rather than "ALL" - per se. . 
- (Apporva) - this was post 1.0, right?
- (Yair) - no, this is already in play from our perspective. . . so it's more about aligning the spec with what is already in play
- (Apporva) - are then we going to restrict it to particular event types? your proposal is to add user and device ? or is it only about formats?
- (Yair) - It's about formats . . .
- (Yair) - maybe it's "you must support these three, and additional subject types".  (the other option is to carve out for particular events)
- All to read the issue and discussed

## WISE and IITP Events (General Discussion)

https://derrumbe.github.io/openid-iitp/openid-iitp-wise-comparison.html

IITP: https://derrumbe.github.io/openid-iitp

WISE: https://github.com/identitymonk/openid-wise


- (Mike) - summary -  post the links to both repos
- (Thomas) - nice comparison - have you looked at the structural differences as well? Common metadata / structure as well would be good to examine.... that would show equivalence vs other options to shift them
- (Apporva) - I raised a couple of PRs on WISE to provide feedback... we should talk about them here. 
- (Jeff) coming back to Thomas's comment - not sure that we're lookig at which one is the best ; the overlap will be examined in more detail. Core structure of CAEP was the goal to comply with (thanks Approva for the assistance on this front). Version 3 is currently being worked on. I'll be here to get feedback and from reviewers on WISE. The authors will meet and discuss how to progress from the feedback. We'll come back into this meeting for discussion.
- (Mike) Lots of cross over from various people, and we'll have the key discussions here.


## Multi push draft updates 
https://datatracker.ietf.org/doc/draft-deshpande-secevent-http-multi-set-push/03/

- (Appora) now that we're adopting more mechanisms and events, push will have limits on pushing sets. This is in the draft that sends multiple events in a single push call. Additional feedback welcome, and we'll progress this spec forward in IETF.
- (Apporva) - no working group in IETF (secevents was the original group, and now is taking the AD route)
- (Thomas) Question - when we are allowed to send multiple SETs with one push request, is there an ordering within the SETs object ? because with deserialization, the order may not be preserved
- (Apporva) - the ordering is not important, is not expected to be preserved.
- (Thomas) - so it's a set rather than an array , per se
- (Thomas) - maybe we should make this more explicit - that order can not be relied upon... 
- (Approva) - so you're calling for explicit language?
- (Thomas) before we send one object, but it's not an array, it's an object
- (Apporva) good thought. we'll consider that.
- (Apoorva) Section 6.1 clarifies the ordering aspect of SETs




## Action Items


## Misc
