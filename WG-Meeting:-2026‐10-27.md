## Agenda
- [Apoorva's question](https://github.com/openid/sharedsignals/pull/310#issuecomment-6154420347) on [310](https://github.com/openid/sharedsignals/pull/310)
- Restarting CAEP Interop Profile finalization

## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Thomas Darimont (OIDF)
- John Marchesini (Jamf)
- Matt Topper (UberEther)
- Sahil Mukhija (CVS Health)
- George Fletcher (Practical Identity LLC)
- Uzondu Enudeme (Trustaige)
- Apoorva Deshpane (Okta)
- Sean O'Dell (CVS Health)
- Mike Kiser (SailPoint)

## Notes
### Spec versioning
- (Apoorva) Will it require unncessary manual work? Could using git tags / branches be easier?
    - (Mike) FAPI and OID4VP don't use tags for their versioning. This follows practices that are working in other groups
    - (Thomas, via chat) The versioning in Mikes PR is inspired by 
        - https://github.com/openid/OpenID4VCI 

        - https://github.com/openid/OpenID4VP
OpenID4VP/VCI use the folder version approach.
    - (Apoorva) This PR is very big, and the same thing will repeat for future versions
    - (Atul) The version change is a big event, and creating a new set of files when the version changes is a reasonable cost.
    - (Thomas) Instead of juggling with branches, other WGs have gone to a "folder based" versioning strategy. It might be better to keep these in a separate folder
    - (Atul) Why would we need to keep the older folder around?
    - (Thomas) For historical reasons
    - (Atul) We can get that from the Git history
    - (Thomas) Other groups have settled on the folder-based approach, which they said was easier in the long run.
    - (Atul) I'd like to go ahead with our current strategy because I haven't heard "I can't do X with this strategy", for any X
    - (Thomas) We have multiple specs - CAEP, RISC, SSF, and if we create one folder, does it affact only SSF, or CAEP or RISC?
    - (Mike) I support the current approach, and we can add tags for past versions. I don't hearing anyone saying this is a terrible idea.
    - (Thomas) I think this is a terrible idea
    - (Thomas) What about errata to the older versions?
    - (Thomas) It also makes it easier to create PRs for older versions (e.g. typo-fixes) 
    - (Atul) Could we move old files to an "archived" directory?
    - (Thomas) AuthZen does something similar, although the archived directory doesn't have the main API spec there
    - (Thomas) I'm OK with merging the PR, but I have reservations
    - (Atul) We could create a top-level folder called "archived", and then create folders within that for specific version numbers.
    - (Atul) I also don't want there to be an assumption that versions of various specs somehow have to correlate with each other.
    - (Thomas, via chat) Folder names could be like: SSF_1.0, SSF_1.1, CAEP_1.0, CAEP_1.1, etc.
    - (Atul) I'm good with that proposal
    - (Thomas) Calling it "archived" might convey the wrong impression
    - (Atul) Archived means this is no longer being worked on, as this directory is the "working group" directory.
    - (Uzondu via chat) GitHub has a similar idea for repositories where get archiving a repository no longer in development it can still be read but it sends a message no one maintains the project
    - (Mike) It sounds like we need to create folders specific to each version. I can rework and put that into the PR.

- (Apoorva) What happens to the older version files?
    - (Atul) The published specs will be in the OpenID Specs repository.
    - (Apoorva) We have lost ID-1
    - (Atul) We should resurrect it, that was a mistake
- (Mike) We're simply copying the FAPI and OID4VP practices here

### Restarting the CAEP Interop Profile finalization
- (Atul) We need to restart this work
- (Atul) We need to wrap up 310 quickly so that we can progress on this.
- (Apoorva) What happened to: https://github.com/openid/sharedsignals/pull/356
- (Atul) We were going to add the algo to the Transmitter Configuration Metadata
- (Apoorva) Are we aligned on that?
- (Atul) We discussed it in ap revious meeting
- (Thomas) Discussion here: https://github.com/openid/sharedsignals/issues/350#top
- (Apporva) Need to add comments to demonstrate previous discussion results
- (Thomas) - Joseph made a suggestion of how to adjust this : https://github.com/openid/sharedsignals/pull/355
- (Approva) is there any other spec that makes this singing dependency this strong? This is relevant to the SET spec rather than SSF (So I disagree with this approach)
- (Thomas) please make these comments on #350/#355 so we can track it and discuss
    - Suggestion by Joseph: https://github.com/openid/sharedsignals/pull/355 
    - example here: https://openid.net/specs/openid-connect-core-1_0.html#SigEnc

- (Apporva) https://github.com/openid/sharedsignals/pull/362 // subject for workloads and agents - please review and then we can discuss in the PR
- (Thomas) - is the format mandatory? 
- (Approva) - just as examples (for now); should be URI centric
- (Thomas) this allows us to identify workloads, are there any other classification attributes necessary ? e.g. is it a batch, is it a one-shot job, etc? with the other subject formats, there are additional specific claims—so asking if thre are any other claims needed?
- (Apporva) that's a follow on discussion, similar to device claims

- (Approva) WISE profile update? we need updates / discussion in this call (at least a sub group)
- 

## Action Items
- (Kiser) add in past comments / discussion on #350
- (Kiser) to track down the relationship between WISE and this working group 