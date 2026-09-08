## Agenda
- CAEP interop event changes
- PRs needing review ([#310](https://github.com/openid/sharedsignals/pull/310), [#353](https://github.com/openid/sharedsignals/pull/353))
- Event Signature Algorithm — RS256 vs FAPI ([#350](https://github.com/openid/sharedsignals/issues/350))
- Complex Subjects in the CAEP Interop Profile — decision ([#351](https://github.com/openid/sharedsignals/issues/351))
- Interop Profile scope: all CAEP events, or the current minimum?
- Conformance / Interop testers
- WISE and IITP Events (General Discussion)
- AOB
    - Jeff: Process to have WISE draft ported to OpenID repo + list on OpenID WG page

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Mike Kiser (SailPoint)
- Thomas Darimont (OIDF)
- Yair Sarig (Omnissa)
- Jeff Lombardo (AWS)
- Tom Sato (MyAuberge)
- Sahil Mukhija (CVS Health)
- Debayan Basu (Independent)
- Sean O'Dell (CVS Health)

## Notes

### CAEP Interop Profile changes
- (Thomas) Discussed with Joseph that it's OK to make change to the draft doc, if the working group agrees to the changes.
- (Atul) I want to clarify what the actual process is; we need to consider the alternatives and make sure that we shouldn't officially revise the interop and push the timeframe out
- (Yair) But I thought that we could just push the timeline?
- (Atul) Actually, it depends - we can't have a certification program that refers to an older version of the doc, correct?
- (Thomas) First, the fact that we can changes within the 60 day period without a restart - that comes from Joseph. But the changes need to be properly documented. We found an issue in the documentation process; the current state would not allow for the launching of the certification program, but work since then has closed most of the gaps, etc. There are some issues with the versioning, however...

    #### Draft Bookkeeping
    In the team meeting, we also discussed the versioning of the CAEP Interop Profile (CAEPIOP) to date.
 
    The ‘latest’ CAEPIOP document at 
https://openid.net/specs/openid-caep-interoperability-profile-1_0.html is identical in content to:
https://openid.net/specs/openid-caep-interoperability-profile-1_0-01.html
 
    The current draft document at https://openid.github.io/sharedsignals/openid-caep-interoperability-profile-1_0.html still has “CAEP Interoperability Profile 1.0 – draft 01” in its title – but it should now be Draft 02 or 03. Unfortunately, these intermediate versions were not published on openid.net/specs.
In “Draft 02”, section 2.4.5.2. Stream Control was added.
In “Draft 03”, section 3.4, “Risk Level Change”, was added.

    Proposal:
Create the Draft 02 and 03 documents and update the “Appendix C. Document History” for each. Then send an email to the mailing list noting that the “interim” documents have now been filed accordingly.

- (Atul) Three things here: 
    - (1) changes to the conformance testing (which is ok)
    - (2) changes to the interop spec 
    - (3) changes to the draft spec
    - I'm not sure that you can make changes to #2 right now. (you can only change non-normatively)

- (Thomas) The document is not final yet, and this depends on the change. The complex subject change is perhaps a bigger change to the interop spec. Whether or not the working group agrees to apply the change is necessary.
- (Atul)  . . . the one you're seeing on the screen is the working group draft. The one that is getting voted on now is the final version.  Risk level, for instance, would restart the clock (60 days), I think. Is what we've changed is important enough, then we should restart the clock. If not, we should use what's already approved. - and actually, it's 15 days for review + 60 days for the clock. That would be a 75 day restart. We just need to decide on what is best.
- (Atul) Current issues to consider (spec:Interop labeled):
- https://github.com/openid/sharedsignals/issues/347 (already closed)
- https://github.com/openid/sharedsignals/issues/351
- https://github.com/openid/sharedsignals/issues/350
- https://github.com/openid/sharedsignals/issues/339

- (Atul) for these , we'd have to restart the 75 day clock, essentially.
- (Yair) We also need to consider what would happen if we *don't* do the changes.
- (Atul) yes, that's kind of the question - is it worth it / better to go through with the current round and then wait for the next year for certification
- (Atul) I'm of the opinion that we should make these changes. I'm wary of the complex subject issue - I feel like it might should be only for specific events
- (Yair) almost any event, though, might need the complex subject . . . 
- (Atul) I don't doubt that it's useful, I'm wondering if it is required.
- (Atul) the goal is interoperability , so not sure we can do halfway measures - but if we lock it into specific events, that's more useful from an interop perspective
- (Atul) - I'll discuss with Gail and think of the way forward here.
 - (Thomas) also not having the intermediate drafts ? can we fix that/
 - (Atul) yes, we can fix those and update them as per process. we just need a follow up PR to adjust them.
 - (Thomas) Do we just need to update the working copy of the document? 
 - (Atul) we'll just call it draft 2 . . . but it's separate from what the OpenID reviews / considers official.
 - (Mike) I'll hunt down the PR changes 

### - Interop Profile scope: all CAEP events, or the current minimum?
- (Atul) I'd hate to miss a window if we need to talk about this... the certification program makes things a bit complicated.
- (Atul) if the events don't match up between interop participants , then that wouldn't be helpful. . .
- (Thomas) currently it would check for a transmitter / receiver and the interop profile support... there was a suggestion for documenting the actual events.... but we usually don't list those
- (Atul) what if I have an implementation that supports session revoked, and then I add another event, would I have to pay again? 
- (Thomas) if we listed the events, likely yes - but that would be unusual for us to document...
- (Atul) Three changes for review and time clock restarting:
    - (1) changes to the conformance testing (which is ok)
    - (2) changes to the interop spec (non normative changes only)
    - (3) changes to the draft spec
- (Joseph) Changes to #1 can be made, as long as they're documented /  related to the final document.
- (joseph) - other groups have made normative changes during the review period. Has to happen before voting starts (because it has to be clear what is being voted on) . we're still in the prephase at this point, but it's a narrow window
- (joseph) the working group has to agree (pointedly) to not extend the review period
- (Atul) this was the main issue that I was worried about. We have general aggreement on these issues, so maybe we could extend the deadline slightly or something. 
- (Atul) should we document which / how many events each org supports? Maybe we should have the requirement that it support at least one CAEP event. And in the testing we specify which one we're testing... that way we're not bound to only a few events - any legit event would qualify. (let's not name the events specfically)
- (Jeff) Can we have some claim so that orgs could say "I've been certified for this event with this spec?" Do we need versioning to show what was passed?
- (Thomas) The CAEP interop profile already lists "supported usecases and events". We can assert that the transmitter or receiver supported at least one of the events listed:
    - session revoked
    - risk level change
    - device compliance change 
    - credential change
    
- (Thomas) therefore the logs will show what is already passed / certified , but it's not part ofthe profile name. The logs would be the place to look for that detail.
- (Atul) so the relying party can verify what support they can expect by looking at the logs in the certification. 
- (Atul) I don't think we're talking about versioning yet
- (Jeff) yes, that was a comment for the future state

### Interop Review
- (Thomas) there were some gaps in coverage, and more strict validation is needed. Most of the enhancements are already in place. Several of the SSF transmitters fail those tests now (but passed before) - for instance, there's a stricter SSF version check. (has to be 1_0, for instance). The required fields as described in the caep spec must be populated. Finally - the interop profile requires the transmitter to be an OAuth resource server; this means things like error responses generate the proper headers (www-authenicate headers, etc).  TL;DR - you may need to check your transmitter conformance if you previously passed. 
