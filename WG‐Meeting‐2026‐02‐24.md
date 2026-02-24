# Agenda
- Question about verification Event triggers for later
- Action Receipts - doc coming - https://github.com/openid/sharedsignals/issues/322
- Update on mDL / metadata for intent in eKYC


# Attendees
- Mike Kiser (SailPoint)
- Thomas Darimont (OIDF)
- Yair Sarig (Omnissa)
- Kartik Patel (Omnissa)
- Atul Tulshibagwale (Crowdstrike)
- Apoorva Deshpande (Okta)


# Notes
## Open Issues

 ### Verification Event Triggers 
 See: https://openid.net/specs/openid-sharedsignals-framework-1_0-final.html#section-8.1.4.2

The verification event can be triggered in two ways:
- Initiated by the receiver via verification request (state in verification event)
- Initiated by the transmitter, e.g., after stream creation (no state in verification event)

Q: How can a receiver tell the transmitter which verification trigger variant should be used?

* (Atul) receivers should be able to receive any verificaiton events that are sent
* (Thomas) so when a new stream is generated, do you have to send a verification event? 
* (Atul) I don't think it's automatic. Apple implementation is "unusual". 
* (Kiser) Who found this?
* (Apoorva) this was done because of spec v1 (early version)
* (Yair) if you arleady made the call to create the stream, you can make the call for a verification event...
* (Kiser) but apple will fail the conformance test if a verification event is not sent....
* (Thomas) it's only shown in the graphic for the interaction
* (Atul) I think they're going to document it and support the finalized spec.... (and we should impress upon them the need to do this)
* (Apoorva) and the spec allows for a tranmitter - caused verificaiton event
* (Thomas) wanted to make sure that this wasn't more prevalent / widespread
* (Atul) - apple is not on vFinal , so that's probably ok. Conformance test should be the same as it has been (require a request)
* (Yair) let's say they want to switch to a newer version... how does that happen ? (in terms of handshaking)
* (Atul) this is not a terrible idea that an event is assumed to be coming. they just need to call the api
* (Yair) it's an older version of the spec (event format, etc). v1 and vfinal are not compatible, then how do they transition...
* (Apoorva) 1 and 2 are *not* compatible - we had to break some implementations...
* (Atul) Apple (we've heard) has intereset in being on the vfinal version...
* (Yair) do you need to specifiy "all the versions" you support? 
* (Atul) the good news is that v2 and onwards , the version # is in the stream (current apple version doesn't have that)
* (Apoorva) - you mean in the metadata?
* (Atul) yes... 
* (Apoorva) from v1 to v2, we knew it was going to break (it was publicized)
* (Yair) - we support both today. unless you already know what version . . .
* (Atul) right - the endpoints need to be different (along with the metadta)
* (Atul) the conformance test (acting as receiver) will accept "transmitter intiatied" verification events (without state), but will also require requests FOR verification events to be responded to appropriately (with the right state / verification event)
* (Apoorva) The conformance tests will still need to accept the event and then do nothing (it cannot return an error)
* (everyone) agreed.

### Action Receipts
* (Mike) Sean and I have put together an issue for prescriptive events (see issue [here](https://github.com/openid/sharedsignals/issues/322))
* (Apoorva) The current proposal is for a new endpoint for the receiver to push the receipts, instead we should think about another mechanism where the receiver posts an endpoint for the transmitter to check receipts asynchronously. This will help poll receivers which do not send out anything. It could be independent of the delivery mechanism though.
* (Yair) We need to think about authentication of that endpoint. For this new endpoint we will need to be clear about authentication. This will need to be specified.


### MDL / eKYC update
* (Mike) Gail had pointed us to the eKYC group a few weeks ago.
    * Julianna Cafik is working in the eKYC group on this. This is a use case for shared signals. If the credentials change, it will help for the financial institutions to know when things change.
    * Sean and I attended their call and we can guide them on what to do.
    * This might have metadata implications.
    * The FIs want to know why the ID is being presented. That has implications for what information from the ID is needed, etc.
    * This work is in the early stages, and I will provide an update later.


# Action Items
## Action Receipts
* Everyone please loook at [the issue]((https://github.com/openid/sharedsignals/issues/322)) and provide your comments / thoughts.
