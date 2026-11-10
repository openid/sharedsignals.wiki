## Agenda
- In-person meeting during /.well-known
- New drafts [PR 310](https://github.com/openid/sharedsignals/pull/310)
- Updating a receiver on a change to a stream events_supported/events_delivered by a transmitter ([issue 364](https://github.com/openid/sharedsignals/issues/364))
- (Apoorva) https://github.com/openid/sharedsignals/pull/356
-  (Apoorva) https://github.com/openid/sharedsignals/pull/362
-  ITU / ISO requirement
-  default_subjects per stream (Takas proposal) 
    -  https://github.com/openid/sharedsignals/issues/326

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Mike Kiser (SailPoint)
- Thomas Darimont (OIDF)
- Victor Ajayi (Fideby)
- Apoorva Deshpande (Okta)
- Matt Topper (UberEther)

## Notes
### PR 310 Needs review
- Kiser made changes on (nov 10), so additional reviews will be needed

### Updating a receiver on a change to a stream
- events_supported/events_delivered by a transmitter ([issue 364](https://github.com/openid/sharedsignals/issues/364))
- (Yair) There's no way to change the events that the stream wants / etc. 
- (Apoorva) My approach would be to drop and recreate the stream
- (Atul) I agree - create a new stream from the receiver side. Transmitter can deactivate the stream and the receiver would make a new stream. Maybe what is needed is that the transmitter should be given a way to tell the receiver that the stream is no longer valid.
- (Yair) you can put it in the reason for a disabled event. . . 
- (Atul) But I think it's better to decide on a structured approach. There might be a new status that we include that tells the receiver that they need to drop this receiver and add a new one.

###  (Apoorva) https://github.com/openid/sharedsignals/pull/356
- (Atul) (see action items)
- (Thomas) - we should make notes of these comments
- (Approva) the algortihm is for dictation, not negotiation, correct?
- (Atul) it says "these are the ones that are supported" and then the interop profile is the place that would say "this is what you have to use"
- (Approva) are we ok with RS256, since that's not completely secure?
- (Atul) yes, the attack on R256 is not current - it's a vulnerability but not a critical one
- (Apporva) then why do we even fix it?
- (Atul) becuase if we do then we're stuck being incompatible with other standards.
- (Approva) then the PR I proposed would match those needs
- (Approva) I feel like this ties SSF too strongly into the mechanisms, - the standard isn't about this...
- (Thomas) Josephs PR Add SET signing algorithm negotiation to SSF
https://github.com/openid/sharedsignals/pull/355 discovery AND negotiation (selection) via Stream Configuration request
- (Yair) as long as no one was worried about it, it was fine - but the report was that there was some pushback from the financial industry
- (Atul) we've talked about it several times. 
- (Approva) not sure I support this, but we should only add these kinds of things in the transmitter metadata and not elsewhere
- (Yair) but how does the transmitter decide what algorithm per receiver - why wouldn't it choose what it wants?
- (Apporva) that's my point - the transmitter has to sign everything, etc.
- (Thomas) - but if the receiver has needs, then the transmitter would have the obligation to update itself
- (Atul) let's say I update my transmitter with new algs? what's stopping the transmitter from adding it to the metadata and doing it?
- (Thomas) but the transmitter needs to know which one the receiver picked, no? 
- (Atul) the header should show what algorithm was chosen...
- (Yair) if there are two algortihms, one is faster and one is slower - some may want the more secure , slower alg. But the transmitter wouldn't know which one to send
- (approva) is this practially needed at this point? 
- (Atul) if we had receiver metadata, then there could be a choice, but the transmitter dictates what's used; maybe we just change the receiver configuration to include what alg it wants to use, and then the transmitter won't create that stream if it doesn't support it
- (Yair) but there might be a decision to be made - if we want to do this, we need to do this in both sides
- (Atul) which brings us back to Joseph's pr
- (Apporva) no other spec spends time on negotiations that happen out of band
- (Atul) how does an openidConnect relying party know which algs it should use?
- (Thomas) there's a client configuration where it is listed (which is the equivalent of a stream creation). And as for the metadata - we need the supported alg for inventory purposes - not just negotiation
- (Atul) first step - get 310 through, and then we can tackle this and the others...
- (Yair) if we just drop this from the interop spec, are there any issues? if not then we might be able to just drop it from the interop spec. 
- (Atul) what if you were starting now?
- (Thomas) I'd hardcode RS256 and then move to a modular approach . It makes both ends more complicated, of course. A lack of specification here makes thing more difficult for implementors
- (Atul) we can drop it from the interop spec, but we'll have to have reasonable defaults for those using 1.0. If we drop the line, then the interop profile can continue 
 
###   (Apoorva) https://github.com/openid/sharedsignals/pull/362
- (Apporva) This is a pr to declare agents and workloads as the subject of the events
- (Atul) right now it doesn't give a concrete subject - what does this give that the current spec doesn't?
- (Approva) it's user -centric
- (Atul) but isn't there an "etc" which could specify the rest?
- (Thomas) this is adding things to the complex subject to support workload / agents, correct?
- (Atul) I would like to make this a part of the 1.1 spec (too late for 1.0)
- (Approva) does that we merge to main here? 
- (Atul) we need to merge 310, and then we can merge where it makes sense
- (Thomas) this would make complex subjects more explicit. 
- (Atul) even if this is in 1.1, the interop spec doesn't have to mention it - Yair is already going to address what is needed for certs and complex subject
- 

### https://github.com/openid/sharedsignals/issues/326
Description: Add default_subjects to the Stream Configuration as Receiver-Supplied, OPTIONAL, "ALL" or "NONE", inheriting the transmitter’s value when omitted. Then both cases are one call: create with ALL for everything, or create with NONE and add the few you want.

- (Atul) 1.1 should be an incremental build that fixes issues, but leaves off the more drastic changes 
- (Approva) which subjects to send is always the transmitter's prerogative
- 

### ITU / ISO Request
- (Atul) ITU wants to investigate the adoption of SSF so that goverments can utilize / adopt them
- Bjorn is the liason for this; we should support him on this
- Tom Sato is working to move this forward


## Action Items
- Think through the discrepancy between the meeting notes and the issue commentary
- Kiser changed 310 - needs review and general sanity check
- Atul to review PR 356 and add notes about algorithm requirements in SSF 1.1
- Apporva to put in a PR to drop the line that picks an algorithm
- Yair to create a pr for the complex subject additions
- Atul will work on the pr for the events within the interop