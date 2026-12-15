## Agenda
- Note well
- Welcome new attendees
- Start CAEP 1.0 interop profile final WG notice period
- SSF 1.1 PRs review
- ITU-T liaison
- New issues and proposals:
    - Non-human actors on behalf of humans
    - Receiver metadata (298, 370)
    - AMEP
    - Identity recovery outcome events
    - Mandate Lifecycle Event Profile

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Sean O'Dell (CVSH)
- Mike Kiser (SailPoint)
- Ashmita Chakraborty (Independent)
- Apoorva Deshpande (Okta)
- Tom Sato (MyAuberge KK)
- Yair Sarig (Omnissa)
- Uzondu Enudeme (Trustaige)
- Debayan Basu (Independent)
- David McNeely (Delinea)

## Notes
### Start CAEP 1.0 interop profile notice period
- (Thomas) Based on previous discussion, we need to finalize SSF 1.1 with CAEP 1.0 interop

### SSF 1.1 PRs
- Joseph's PR for SET signature algorithm ([#355](https://github.com/openid/sharedsignals/pull/355))
- (Thomas) A few clarifications are required. ( Null handling [#369](https://github.com/openid/sharedsignals/pull/369))
- (Apoorva) Represent agents as workloads ([#362](https://github.com/openid/sharedsignals/pull/362))
(starting notetaking)
- (Atul) is this all that is required? With an agent or a workload then we're talking about two principals. that will lead to some discussion.
- (Thomas) just adding the workload member to this complex subject as an optional component (uri to identify workload). Just citing that it exists and that this is the name...
- (Atul) right, this is not an interop issue. Secsion 3.3 makes it more difficult to just incude
- (Approva) this is similar to device + user cases. Device and user can be used at the same time.
- (Atul) yes , but that identifies a single user on a particular device at that time. If you have a simple subject with an issuer sub does that solve the problem?
- (approva) somehwat. how woudl the receiver know if this was coming for a receiver vs a workload?
- (Atul) the issue for workloads might be different the issuer for everything else
- (approva) but we dont' have that for anything else 
- (atul) why woudln 't you have a different issuer string for different principals?
- (Approva) not sure why that's an arguemnt for not adding new principals..
- (Atul) it may cause problems that might delay the launch of certification. 
- (Thomas) additional names may be used in complex subjects, so implementations could possibly already define it
- (atul) why not define it in the wise spec?
- (Approva) i'm more interested in the CAEP events impacting workloads
- (sean) the uri in complex subjects is being used for SPIFFE / WIMSE / etc already . What if we just give examples?
-  (Atul) giving advice / examples is fine, as long as it doesn't conflict with 3.3.1
-  (Atul) can wise specify why they can't use CAEP events for what they're doing?
-  (Apporva) I'm interested in getting CAEP workload-aware
-  (Sean) what is the use case for that?
- (Approva) you can do it now silently, w/o the receiver knowing.
- (Thomas) you wouldn't know where to look for it within the complex subject
- (Atul) again, though, what is the use case? 
- (Apporva) essentially, the transmitter wants to transmit the security events about the workload as well as about the user. The receiver likely has different policies for user vs workload.
- (Atul) you can do a lot of that today - when you use a simple subject, you're not specifying what kind it is...
- (Apporva) curent setup doesn't fully support the use case
- (Sean) do you want to kill an agent, or an assistive tool? Is it "sean's agent" or is it "atul's atonomous agent"?
- (Thomas) 3.3.1 - the single principal requirement; tenant, workload, etc is context, perhaps...
- (Yair) a workload *could* be it's own subject, though, b/c you want to kill the workload itself
- (Atul) you can do that today
- (Thoams) I disagree - you can't specify a subj / issuer to ident a workload (today)
- (Atul) stopping the human or the agent can e done by simple subject. When you want to do both.... the relationship between them gets more complicated
- (Thomas) the complext subject can support that variety, in my opinion
- (Thomas) raising risk level for the user and the agent
- (Atul) in that view, the user and the agent are two different principals
- The group explored the difference between user / agent and user / device models
- (atul) it is not a bad topic, but it would delay the progression of the current standard (1.1)
- (atul) the view of wise events as totally separate events may or may not be the right one

### Other items
- (Uzondu) How should I prepare for presenting my identity recovery outcome events.
    - (Atul) Welcome the contribution, and a few slides to explain the concept will help, but we won't probably get to it before we resolve the certification issue.
- Call terminated because the host left the meeting
