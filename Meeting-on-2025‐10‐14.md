# WG Meeting: 2025-10-14
## Agenda


## Attendees
- Mike Kiser (SailPoint)
- Stefan Duernberger (Cisco)
- Jen Schreiber (Workday)
- John Marchesini (Jamf)

## Notes
### Open Issues

 ### Authorization Header Discussion
(Mike) in the interop, it was noted that there is an additional part of the stream configuration when doing push (6.1.1 of the spec) - 
    - "authorization_header" - when the receiver sets up the stream, it can specify an "authorization header" that has to be passed back.
    - Sounds like there's general agreement that the language was clear.
    - Need to embrace this (and potentially add it to the *conformance* tests)
    
(john) JAMF cleared up some interop questions (already resolved)

(Mike) - we'll publish an agenda for this call the day before to provide a preview of what we'll discuss

## Action Items
### Interop Spec Issues 
- Jen / Mike will examine these to make sure they're resolved since we're past the most recent interop at this point
### Adding Authorization_Header support to conformance tests
- Mike will follow up with Thomas to add "authorization_header" to the transmitter conformance tests
