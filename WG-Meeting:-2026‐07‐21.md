## Agenda
* Administrative:
    * [Contribution agreement](https://openid.net/intellectual-property/openid-foundation-contribution-agreements/)
    * [Note Well](https://openid.net/wp-content/uploads/2025/06/OIDF_Groups-Activities-Events-Note-Well_Final_2025-06-12.pdf)
- Interop profile update
    - https://github.com/openid/sharedsignals/pull/343
    - https://github.com/openid/publication/pull/202
- OpenID Conference
- Vittorio Bertocci award
- [WISE](https://identitymonk.github.io/openid-wise/) proposal
- [Joseph's feedback](https://github.com/openid/sharedsignals/pull/329/changes#r3586354147) on event versioning

## Attendees
- Yair Sarig (Omnissa)
- Atul Tulshibagwale (CrowdStrike)
- Sahil Mukhija (CVS health)
- Jen Schreiber (CrowdStrike)
- Martin Gallo (Independent)
- Vatsal Gupta
- Apoorva Deshpande (Okta)
- Matt Topper (UberEther)
- Debayan Basu (Independent)

## Notes
### Interop profile
- (Jen) Please review [PR #202](https://github.com/openid/publication/pull/202)
- (Apoorva) What is [PR #310](https://github.com/openid/sharedsignals/pull/310)
    - (Jen) That's for the 1.1 of SSF, RISC and CAEP

### OIDF Conference
- (Elizabeth) OIDF is hosting it's first conference in Feb 2027 in London!
    - Targeted at helping ecosystems, e.g. Open Banking, National ID, Enterprise
- Day 1 will be mostly Keynotes
- Day 2 & 3 will be mostly hands on - hackathons, interoperability, etc.
- I'd encourage the SSWG to participate
- (Atul) We haven't done an in-person meeting, but it would be amazing to be able to do so.
- (Elizabeth) If you have keynote topics, please let me know. There will be a formal CFP out soon.
- Elizabeth's email address: Elizabeth.garber@oidf.org

### Vittorio Bertocci Award
- (Elizabeth) We already have two winners on this call - Jen and Apoorva!
- (Elizabeth) link here: https://diaf.org/awards-and-grants/vittorio/the-2026-vittorio-bertocci-award-is-now-open/

### WISE proposal
- (Sean) Atul and Sean talked about this with Dag a while ago. The blog that Sean wrote got things going: ["You Already Have the Pieces. Now Build It."](https://www.theidentityunderground.com/post/you-already-have-the-pieces-now-build-it)
- (Sean) Things that are in SBOMS, workload identities, how can be leverage SSF to communicate events regarding those
- (Sean) This might have overlaps with IITP that we discussed a few weeks ago in SSWG.
- (Sean) We could merge them into one if required
- (Sean) It has an interesting intersection with WIMSE
- (Jen) Have we adopted it?
- (Sean/Atul) Not yet
- (Sean) Looking at the [IITP charter](https://docs.google.com/document/d/1vyZBFspaUaTwKieEEVQkiu-j7RK6g0uaYQRQR1D0pEk/edit?usp=drivesdk), we are open to joining forces with them.
- (Atul) We should review the draft, and determine whether this is an activity that SSWG should work on, probably through a vote.
- (Apoorva) Two questions:
    - Is IITP the same as what Mike Kiser mentioned? (yes)
    - What are the charters for the profiles, and how do we decide to organize them?
- (Atul) We chartered IITP like it is a separate WG, but we left it open to interpretation
- (Apoorva) Is there a synergy with [OCSF](https://ocsf.io/) and WISE?
    - (Sean) OCSF is verbose at certain things. We haven't looked at it closely yet.
    - (Atul) There was a proposal a while ago to bring OCSF to use SSF.
- (Apoorva) IAM profile within OCSF: https://schema.ocsf.io/1.8.0/categories/iam
- (Apoorva) Is there an ETA on IITP? It would help to review WISE and IITP together
- (Apoorva) Is WISE a part of IETF? Is it going to be developed there or here
    - (Atul) The authors would like the work to be done in SSWG.
- [WISE proposal is here](https://identitymonk.github.io/openid-wise/)
- (Atul) Everyone please review the WISE proposal, create issues in GitHub for any questions or feedback. Let's have a vote in the next call or over email about whether this work can be adopted by the SSWG.
    - A few agreement "thumbs up" on chat


### Joseph's feedback on event versioning
- (Atul) The comment is [here](https://github.com/openid/sharedsignals/pull/329/changes#r3586354147)
- (Atul) The concern is whether the events that are in 1.0, and not in 1.1, are "gone" (i.e. no longer supported)
    - (Yair) I'm not sure I understand the issue because if someone already supports 1.0, they can continue to do so (and use the existing base URL for those events)
- (Atul) How about adding language in the 1.1 spec that says something like: "The 1.1 spec does not deprecate 1.0 events, you can continue to use those."



## Action Items
- ~~Create Workload Identity label for tagging WISE related issues.~~ [Workload Identity](https://github.com/openid/sharedsignals/issues?q=state%3Aopen%20label%3A%22Workload%20identity%22)
- ~~Yair to respond to Joseph's feedback~~ [Response](https://github.com/openid/sharedsignals/pull/329/changes#r3624385829)
- Everyone to review the [WISE proposal](https://identitymonk.github.io/openid-wise/) and create issues to ask questions / provide feedback using the [Workload identity](https://github.com/openid/sharedsignals/issues?q=state%3Aopen%20label%3A%22Workload%20identity%22) label
