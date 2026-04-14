## Agenda
- Certification tests update
- Does adding an event require recertification
- (Yair) Device management / compliance schema
- Interop profile update

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- John Marchesini (Jamf)
- Thomas Darimont (OIDF)
- Sahil Mukhija (CVS Health)
- Martin Gallo (Independent | AuthMind)

## Notes
### Certification tests
- (Thomas) Updated tests to include a few more options:
    - Unsolicitated verification events
- (Atul) How to access the receiver tests?
    - (Thomas) In the selection of the tests, you need to select the Receiver tests
- (Thomas) Within the transmitter tests, there's one module that tests the interop profile. It tests the events mentioned in the interop profile. The tests specified by the transmitter in the "events required" are tested.
- (Thomas) Demonstrated the new tests with the "expected events" feature.
- (Thomas) Everyone - please test your implementations so that we can launch these tests
    - We need feedback from 3 different implementations in order to launch the tests
- (Yair and John) we will try soon
- (Thomas) Most implementations use a static access token, but some implementations use client credentials grant, but that requires some up-front configuration. One official way for testing is, if the transmitter supports OPRM, then the tests could automatically obtain the client credentials grant and access token.
- (Thomas) This is not written down as an official way to obtain the access token in the interop profile.
- (Various) Discussion about OPRM and how it needs to be refined to be clear about which features to use. On the "scopes" part, which scopes are to be used, how to use them, etc. needs to be specified
- (George) Scopes are not required in OPRM, if they are specified, how do we know which ones are SSF-related. It may require that the tester needs to be asked which scopes are SSF related. If they aren't in OPRM, then the tests can warn the user.
- (Atul) Should we scale back the OPRM requirement if it is not helping interoperability (due to the various options)?
- (Thomas) If we generally require all SSF scopes to be prefixed with "ssf." or something, then we can be selective about which scopes to use with OPRM.

### Does adding an event require recertification
- (Yair) Transmitter will list the events supported, but what if the Transmitter wants to certify with additional events. Does it mean that they need to go through the certification again (and pay for certification again)?
- (Thomas) From other certification programs (e.g. FAPI) each implementer runs the tests periodically, but in those cases, they are required to do so. So participants are generally used to recertification.
- (Thomas) The date is also recorded with the certification, so if your product has revved since, you might want to recertify anyway.
- (Atul) I'd like to require re-certification for additional event testing at this time in order to get the certification program off the ground soon.


### Schema for device compliance event
- (Yair) We created an issue a while back regarding this: https://github.com/openid/sharedsignals/issues/131
- If the device stopped being managed, then the receiver doesn't get any event (i.e. the device is no longer under management)
- (Atul) Can you not assume that any device that isn't managed isn't compliant?
- (Yair) The implication of a device not being managed is more severe. It needs to be more explicitly conveyed.
- (Yair) Apoorva suggested in the issue that we could add something to the device compliance change event.
- (Atul) so the issue is with conveying the severity beyond what the DCC event can convey
- (Thomas) Shouldn't these lifecycle events belong in SCIM events? There seems to be a way to do that in SCIM events

### Interop profile update
- (Jen) In the discussion about the PR earlier, we should decide what to do / action items.
- (Atul) We need to decide what to do about OPRM, since it seems to be underspecified right now.
- (Yair) So far we haven't seen other providers require OPRM.
- (Jen) What should we say about the token endpoint? It seems to be too much of an optionality for a practical interop profile.
- (Atul) We should solicit feedback from Apoorva about the OPRM part.
- (Jen) Based on feedback received this week (from Apoorva and others) we will make the appropriate changes next week.


## Action Items
- Yair to reopen the device management / compliance issue.