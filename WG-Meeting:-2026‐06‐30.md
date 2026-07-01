## Agenda
- Certification / conformance update
- [Adding "managed" status to device compliance events](https://github.com/openid/sharedsignals/pull/329).
- [Endpoint telemetry signal](https://github.com/openid/sharedsignals/issues/337) 
- Quick update about IITP (Kiser)

## Attendees
- Yair Sarig (Omnissa)
- Gireesh Kumar (Omnissa)
- Apoorva Deshpande (Okta)
- Atul Tulshibagwale (CrowdStrike)
- Thomas Darimont (OIDF)
- Sahil Mukhija (CVS Health)
- Mike Kiser (SailPoint)
- Martin Gallo (Independent)
- Thi Nguyen-Huu (WinMagic)
- Debayan Basu (Independent)

## Notes
### Certification / conformance update
- (Thomas) Demo system updated to the latest version of the tests. We are now ready for tests.
- (Thomas) Ask to the group: Please run the tests again, and send Thomas the link to the executed test plans.
- (Thomas) We need 3 Receivers and 3 Transmitters to submit test plans before we can launch the certification. Keycloak, caep.dev, and one more.
- (Sahil) Working on testing, and will be done soon.
- (Gail) Wanted to recognize Thomas for his work on developing the tests, and the early testers.
- (Gail) Beyond the first 3, I wanted to mention that our practice is to recognize the initial testers in the launch blog. Does not mean that the testers have passed certification, but it means that those entities have helped with "testing the tests".
- (Gail) Please provide your company name, logo and quote to the OIDF marketing team if you would like to be included in the marketing communication.
- (Atul) We need to confirm if we need to wait until the interop profile is final (60 days after we submit it to the OIDF, which will be after July 8th)

### Managed Status in Device Compliance Change event
- (Yair) Based on feedback from Apoorva and Atul, I propose we change the current status to remain REQUIRED, but add an "unknown" value.
- (Apoorva) Are we changing the existing structure?
- (Yair) The "previous status" field can have an "unknown" value.
- (Apoorva) How do we check the version of the event, since we don't have a version field in the event?
- (Atul) To track versions, can we put a "caep_spec_version" and "risc_spec_version" to the Transmitter Configuration Metadata?
    - (Apoorva) I don't support that because it introduces a new dependency
- (Yair) Adding "unknown" as a value is additive, and not backward incompatible
    - (Atul) I think it is incompatible because existing implementations won't expect the "unknown" value
- (Apoorva) How did we handle the credentials change event?
    - (Atul) That change was made before the spec went final
- (Yair) This has been going on for a few months, we need to bring closure
- (Apoorva) Adding a new event might be duplicative, so versioning the existing one might be better.
- (Apoorva) Do we need to refer to different versions of different events?
    - (Atul) I think the spec version should be considered together
- (Yair) I agree with Apoorva, we could have versioning on each event, but we cannot do that right now. If the receiver doesn't expect the new version, then it will not be looking for that.
- (Approva) what if we use the URN for the event to designate the version of the event?
- (Yair) how is that different than an entirely new event?
- (Atul) like this? "https://schemas.openid.net/secevent/caep/v1.1/event-type/token-claims-change"
- (Apporva) yes, basically that
- (Yair) if we do this, I'll still need multiple sections for each signal
- (Atul) we work on a caep 1.1 spec. . . .then requests can be made from the sets of events, and individual events within each set, perhaps
- (Yair) the receiver should specify what it wants
- (Atul) they already do that in the current approach
- (Yair) do we version every event? 
- (Atul) I think we should version the spec but not individual events. They all roll up into a single spec (which retains the version number)
- (Yair) you could have the same event, but different urns...I'm ok with this overall approach
- (Atul) so we'd need a PR to describe this
- (Yair) I'll create the PR to do this
- (Apporva) How does the trasmitter advertise this?
- (Atul) in the eventssupported part of the metadata, you use the URNs for the specs
- (Thomas) Many implementations will keep using the old URI/URN. 
- (Thomas) we may need a way to parameterize what events are supported - maybe by "release date"
- (Atul) wouldn't that become a custom event, becuase it may not have gone through the standards process?
- (Atul) if the URI is unique to the version number, then that makes things more clear than date-based filters...
- (Thomas) but if you add multiple fields, then you'll end up with different URIs for the same event. (but the event is logically the same, so that's a bit odd). Maybe a URI parameter might fix that?
- (atul) The reason I want to version the spec and not the event is because there is already process to support the ratification on a spec basis, but not an event basis
- (Thomas) it's the transmitter decides what it supports, but the receiver can ask for the older version (or the newer one)
- (Atul) yes, but the version should be the spec number version 
- 

### IITP 
- (Mike) Internet Infrastructure Threat Profile (IITP)
- (Mike) I will have more details next week, but at Identiverse, we talked about an additional group of events
- (Mike) Just like CAEP and RISC, there will be an additional set of events that have to do with infrastrcuture changes (attacks, configurations, etc.)
- (Mike) We are in the process of drafting a charter for this
- (Mike) Nothing is set in stone, the initial draft is just what we are thinking about. Vendors and customers / practitioners are participating.
- (Mike) I'll share the Google Doc with the group before the next call, and we can think through it. It will be a formal looking charter document
- (Mike) The initial discussion will be about categories, not specific events.
- (Mike) It will be a profile on top of SSF.

### New event type
- (Thi) I was thinking more, and the two events (separate for status change, and one for device management) doesn't quite work.
- (Thi) We can talk about this next week.
- (Thi) Do the applications always revoke sessions, or is there something else they can do.
- (Thomas, in chat) Can we address it using "risk score"

### IPSIE SL2/SL3 and SSF
- (George) SSF and IPSIE SL2/SL3: IPSIE SL2/SL3 can be implemented using SSF.

## Action Items
- (Atul) to create an issue to figure out how to track CAEP / RISC spec version changes in SSF.

