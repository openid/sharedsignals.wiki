## Agenda
- Inclusions for CAEP Interop Profile update
- Outreach to major implementers re: RS256
- Algorithm negotiation
- WISE would like to know the process to move the WISE proposal under OpenID Foundation Github org


## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Joseph Heenan (OIDF)
- Thomas Darimont (OIDF)
- Jeff Lombardo (AWS)
- Mike Kiser (SailPoint)
- Ashmita Chakraborty (Independent)
- Sean O'Dell (CVS Health)
- Sahil Mukhija (CVS Health)
- John Marchesini (Jamf)
- Uzondu Enudeme (Trustaige)
- Tom Sato (MyAuberge)
- Apoorva Deshpande (Okta)
- Debayan Basu (Independent)

## Notes
###  Inclusions for CAEP Interop Profile update
(Atul) - complex subjects,(any events that are valid, at least one caep event)
(Atul to reach out to Jen / Apporva to update the interop profile)
(Approva joined and will take this up)
###  Outreach to major implementers re: RS256
* (Atul) haven't reached out just yet, in part because of an unclear motivation (why do we need to move away from RS256?) Need more support to think about this change...
* (Joseph) I put my commentary on the github issue
* (Thomas) it isn't to move away from RS256, but also allow other signing algs
* https://github.com/openid/sharedsignals/issues/350
* (Joseph) summary is that there were enough issues discovered in RS256 (19 different ,  because it is difficult to implement)
* (Atul) the idea is that "your partners may have a weak implementation adn so your security might be compromised"
* (Jeff) every signing scheme has those sorts of issues
* (Jeff) ECDSA has signature that are smaller so reducing the size of the payload , and JOSE has moved on to QC resistant signature algorithms - https://www.rfc-editor.org/rfc/rfc9964.html
* (Atul) If we allow multiple algo we need ways to maybe negotiate them? We might have to change the framework to allow the negotiation and maybe restrict them in the CAEP interop profile. If we havce to do it we have to do it. Not totally convinced yet if we need to do it. Will depend highly on the providers for support.
* (Jeff) Is RS256 the best minimum for the interaction allow it but also allow for higher level algos that are QC resilient and look at it as a use case standpoint. 
* (Atul) the CAEPIP may have to allow other algos so how would the Tx/Rx allow this? THis might need a change in the SSF SPec an the effort might not be warranted. So, reaching out to the major implementers might be the requirement to see if the juice is worth the squeeze.
* (Joseph) Extend vs Change is SSF might be better stated due to PQC and a good security story. If we keep RS256 as mandatory it might/will stop openBanking ecosystem from using SSF and might cause more fragmentation and less interoperability.
* (Atul) Maybe start changing and amending the spec (updates to SSF and CAEPIP specs) to get them ready and gather responses from providers regarding RS256 - might be more expedient to parallelize this.
* (Jeff) - in chat - SET have header with
```
{
  "typ": "secevent+jwt",
  "alg": "HS256"
}
```

receiver can know the algorithm protecting the SET

###  Reason Admin Discussion
* (Atul) CAEP interop profile requires the reason admin to be present - is that something that we want to revisit?
* (Apporva) we require it, because it's hard to build confidence if the reason is not present
* (Sean) I think we need to have it
* ### SLA for verification ? 
* (Atul) should this be included in the update as well?
* (Apporva) every implementation should have their own SLA, additng it to the spec would cause potential difficulty - we've have to add SLA for all events, not just verification
* (Thomas) I think instead of defining a fixed SLA… we should allow a transmitter to expose this in the SSF metadata.
* (Sean) I'm in favor of Thomas' idea.
* (Thomas) we chose one minute as a default for the interop, but if it was in the metadata, then we could configure the tests that way for the transmitter
* (Atul) if we add it to the metatdata, should we have any kind of upper bound?
* (Yair) Declaring an SLA is enough without a hard enforcement
* (Atul) - then we can put this as a metadata parameter , and the tests can work as they do now
* (Sean) so the SLA for verification - it sounds like it's going into metadata? 
* (Apporva) there could be a guidance section (like on the ideal implementation for instance) What happens if it's five minutes for a verification event? does that mean that the receiver will rerequest it after that timeframe?
* (sean) the verification will say, is it working? and if you don't respond back within that window, then there could have been events that were not transmitted but should have been, and the receiver would need to sync up what else was missed
* If I as the transmitter can't honor the SLA then I'm making an implementer's assertion— then there may be missing events. . . Are you asking what's the line here?
* (Approva) Yes, there is already language in the spec about "transmitters should publish an SLA" . . .
* (Yair) - SLA - there is usually money involved; if you violate an SLA, there maybe financial consequences. The transmitter is incentivized to choose a much larger than expected window. It also works in the other direction - customers / clients can pay to get a better SLA . . .
* (Apporva) also, would there be a legal angle here? we should check for that too...
* (Sean) so you're thinking from a vendor point of view rather than an implementer's point of view. With a vendor it's contractural . . . internally it's different
* So if we want to make it easier, call it an SLO instead... ? But that's not belonging to the spec.... was atul wanting this?
* (Apporva) should we check data before we fix a potentially non-existing issue?
* (Thomas) From the conformance test point of view, most of the implementations meet the one minute timeframe as a general experience. Are verification events different than "normal" events? It's basically a probe . . . 
* (thomas) Just looked up some spec text from oauth auth code flow how the authorization code time is handled. 

* In FAPI 2.0 SP https://openid.net/specs/fapi-security-profile-2_0-final.html#section-5.3.2.1-2.11. says "shall issue authorization codes with a maximum lifetime of 60 seconds;"

* Can't we have something like "shall confirm a verification request within 5 minutes". -> which might require SSF implementations to prioritize verification requests/events - which IMHO makes sense as it tests essential stream communication.
* (Yair) this is the only event that is direclty between the transmitter and the receiver. everything else is dependent on systems on each side, potentially, so it's not really possible to measure SLA
* (Sean) We're *only* talking about the verified stream ... We had to implement a throttle on the verification endpoint , and we had teams hitting it every second (it gets expensive). 
* (Jeff) MUST would signify an SLA (?)
* (Kiser) is "shall" vs "must" any different?
* (Apporva) I would argue that we should stay away from this  . . . 
* (Thomas) The verification timeout was selected because that is what seemed to work well (to clarify)
* (Sean) maybe the response to apple is to ask "why do we need an SLA for this?"
* (Apporva) if we put it into the metadata , then it's optional, and it makes things wider 
* (Jeff) - RFC 2119 MUST = SHALL = REQUIRED
* (Sean) - go ask apple about the details here
* Current issue: https://github.com/openid/sharedsignals/issues/339

### WISE would like to know the process to move the WISE proposal under OpenID Foundation Github org
* (Jeff) just looking for guidance from OpenID on how to shift things over. . . .

## Action Items
* (Sean) - go ask apple about the details here about the "SLA" - Issue 339
* (Jeff / Sean / Mike / Atul) just looking for guidance from OpenID on how to shift things over