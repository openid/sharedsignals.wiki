## Agenda
- Interop profile review
- Conformance Testsuite Update
- Device compliance and management

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Thomas Darimont (OIDF)
- John Marchesini (Jamf)
- Mike Kiser (SailPoint)
- Sachin Mamoru (DIAF Awardee)
- Jen Schreiber (Crowdstrike)
- Sahil Mukhija (CVS Health)
- Martin Gallo (Independent | AuthMind)

## Notes
### Interop profile update
- (Jen) Spoke to Apoorva, but we need an email chain
    - OPRM should be used for scope discovery more than AS discovery
- (Atul) In OPRM, if an AS is specified, is the client required to use that AS?
- (Atul) Do we want to require OPRM?
- (Thomas) I spoke to Joesph about it, and based on the experience in the VCI group, if the OPRM is present, there should be no issue in using it in the tests
- (Yair) Scopes are completely optional in OPRM. It's an optional discovery mechanism.
- (Jen) Then we should just remove it from the Interop Profile
- (Atul) The certification tests can still use OPRM to discover the and pre-populate required fields
- (Thomas) Does that mean we will require the specific scopes?
- (Yair) That will be a regression (if we remove scopes)
- (Thomas) Most implementations aren't using OPRM but they're using the predefined scope names.

### Conformance test suite update
- (Thomas) We just updated the demo system with the latest changes for the SSF tests, which addresses all known issues
    - I just sent out an email to the mailing list
- (Thomas) This brings us to the finalization of this test suite. We need positive feedback from at least 3 different vendors in order to call the tests complete and make it available as certification tests
- Mike, Atul and Yair are interested in testing their implementations

### Device Management Event
- (Yair) Do we define a new event for device management change?
- (Yair) I think having a new event for device management than combining it with the existing device compliance change is better, but I'm open to the option of reusing the device compliance event.
- (Yair, Atul) We just need to add a "not-managed" state to the DCC event, because "compliant" and "non-compliant" imply that the device is managed.
- (Atul) Is there a possibility that when we say "compliant" or "not-compliant" we are talking about something other than management?
- (Sahil) The compliance is defined based on policy
- (Atul) An Endpoint Protection company might want to define "compliance" differently from "management"
- (Yair) Okta too defines compliance outside the scope of management.
- (Atul) Wouldn't that mean we need a separate event?
- (Atul) Is there a way to express "not managed", which would mean something broader than just device management
- (Yair) As Thomas said, the status of a device can be complicated. "Managed" and "Compliant" are very well defined terms.
- (Atul) What about something like "unknown"
- (Yair) What should I tell the receiver in that case?
- (Atul) Yeah, I see "unknown" won't work
- (Yair) For my purposes, adding a "not-managed" value is enough, but it might not work for others
- (Atul) If you have two events - management and compliance, then it would be an error to receive a compliance event for a device which is "not managed"?
- (Yair) Not necessarily, only if the timestamp is after the "not managed" event.
- (Yair) In our case, the device Id will change after it comes back into management.
- (Atul) do we just need to find a word that works for Device Management, Endpoint Protection, and others.
- (Atul) We could use the word "not managed", but clarify that this just means that the policies do not apply to the device anymore, without commenting on what the policies are.
- (Yair) We could say "decommissioned", "retired", "untracked", or "unmanaged".
- (Atul) Let's propose "unmanaged"?


## Action Items
* Jen to send out the email below

> Suggestion:
We will be dropping any reference to OPRM. We will require ssf.read and ssf.manage
> Asking for feedback or objections

* Yair to create PR for adding "unmanaged" state to DCC event.