## Agenda
- CAEP interop profile finalization
- Certification testing

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Apoorva Deshpande (Okta)
- Jen Schreiber ()
- John Marchesini (Jamf)
- Mike Kiser (SailPoint)
- Thomas Darimont (OIDF)
- Sachin Mamoru (DIAF Awardee)
- Yair Sarig (Omnissa)
- Tushar Raibhandare (Google)

## Notes
### CAEP Interoperability Profile Update
- Discussion on "Update OAuth Section" in [PR 325](https://github.com/openid/sharedsignals/pull/325)
- (Apoorva) Rather than have lines that describe the OAuth flows, we can keep it abstract (i.e. OAuth handshake happened)
- (Jen) If we just say "OAuth handshake", then the diagram is not very useful
- (Thomas) We should keep diagrams at a high level
- (Atul) Is the AS metadata always with the AS, or could it be somewhere else?
- (Apoorva) OPRM is optional, so we don't need to show those flows
- (Thomas) The CAEP interop spec requires the use of OPRM if it is present.

### Certification testing
- (Atul) Has anyone tested with the certification tests yet?
- (Thomas) Thanks everyone for the feedback, I've updated the tests and fixed some of the issues. It will ready for testing again after the next deployment.
- (Thomas) I will notify on the mailing list when they are ready.
- (Thomas) We introduced a Transmitter testing module for interops, which waits for events to come back from the Transmitter.
- (Thomas) In the certification tests can handle three events:
    - Session revoked
    - Credential changed
    - Device compliance change
- (Thomas) The tests need to be updated to select which tests to expect. I could base that on the "events delivered" value in the stream creation response.
- (Thomas) Maybe the list of events delivered can be listed in the certification results.
- (Apoorva) We haven't shown which events so far in our interops. I want to make sure that putting events in the certification chart would not confuse the audience.
- (Apoorva) There's no precedence to this, but I'm good with saying as a headline "This implementation is certified.", and then in the details saying that the implementation has been tested for these events.
- (Thomas) For example, FAPI has this kind of certification result: https://openid.net/certification/certified-fapi-2-0-op-security-profile-final-message-signing-final/
- (Thomas) We may have to do this differently for SSF to show the delivery mechanism and events
- (Yair) Back to Mike's comment, even if you know the event type, you might have to worry about the specific subject formats, etc. 
- (Atul) We've specified that everyone must support email
- (Apoorva) and issuer-sub
- (Thomas) I accept an event with either one of the two subject formats.
- (Yair) Event types are important to agree on in the interop, but event formats might need work
- (Tushar) the device compliance change or credential change events have event-specific claims. Are we testing for that?
    - (Thomas) Yes. We check required claims for each event type
    - (Apoorva) Are you looking for something specific?
    - (Tushar) It's useful to test for the required claims, that is what I was looking for.
- (Thomas) We should update the interop spec to at least allow the complex subject use cases, because it is not listed there right now.
- (Thomas) For specifically device compliance use case, we could require specific subject types
- (Yair) Pointing out that although Sean is not here, they are using aliases in their implementation
- (Atul) Maybe we should update the interop spec to not specify specific subject formats, but just say that the subjects must be well formatted.
    - (a few people) agree
- (Apoorva) Should we allow other event types to be supported?
    - (Yair) We won't be able to check the required fields in each event type. So what is the expectation from the testing framework
    - (Thomas) If its a question about which event types the test suite sends at "events requested", and whatever comes back as "events delivered", I can expect those to come back. Technically there is no restriction regarding that.
    - (Thomas) You'd need a way to trigger all event types, and I'd have to add event-specific checks.
    - (Atul) Why do we need more event types
    - (Apoorva) How would we recertify when there are more events that transmitters and receivers support them
    - (Yair) Agreeing with Apoorva. If we have certified for 3 events, and now we have to certify a 4th event, do we need to go through the certification testing again (and pay for it)?


## Action Items
- (Jen) Clean up the diagram based on this discussion.