## Agenda
- CAEP Interop Profile updates
- Profile process and repo organization (sorry WISE again)
- Spec versioning
- CORS support for Metadata
- Subject identifiers question


## Attendees
- Atul Tulshibagwale (CrowdStrike)
- Yair Sarig (Omnissa)
- Jeff Lombardo (AWS)
- Thomas Darimont (OIDF)
- Matt Topper (UberEther)
- John Marchesini (Jamf)
- Victor Ajayi (Fideby)
- Mike Kiser (SailPoint)
- Ashmita Chakraborty (Independent)
- Debayan Basu (Independent)

## Notes
### Profile process:
- (Atul) Please close WISE issues in the SSWG repo and create similar issues in the WISE repo, and link the closed issues to the newly created issues
- (Jeff) Should we create a SSWG "project"


### CAEP Interop Profile
- (Atul) I can look at the list of things we need to include in the revised CAEP Interop Profile and SSF specs after the Authenticate conference.
- (Atul) Please create issues if you would like to include specific things.
- (Yair) We discussed signing algorithm in the last meeting
- (Yair) We should prioritize merging Mike's PR: https://github.com/openid/sharedsignals/pull/310 
 - (Kiser) don't think it's blocked by anything other than an additional editor's review

### Spec versioning
- (Thomas) I sent a proposal to the SSWG mailing list: https://lists.openid.net/pipermail/openid-specs-risc/Week-of-Mon-20261005/002341.html
    - The proposal addresses the issue of ID-1 metadata being at "sse-configuration"
    - Having the "sse-configuration" means the Transmitter supports the old version, and they can have version specific endpoints
    - We can then advertise the new version specific metadata, and remove ambiguities.

### CORS support for Metadata endpoint
- (Thomas) [Issue #361](https://github.com/openid/sharedsignals/issues/361) proposes that the metadata should have a "CORS allow origin *"
- (Atul) Sounds like a good proposal, comment in issue

### How to target a workload with a subject identifier
- (Thomas) How can we target a specific workload?
    - Use case: A user kicks-off a task, and obtains a `txn` value
    - After this agent work is done, I would like to issue a session-revoked for that specific workload (identified by the `txn` value)
- (Jeff) This falls into the current MLE profile that Tom Sato and Sean O'Dell are working on. It's not submitted to the SSWG as yet.
- (Jeff) You need to have a token - transaction relationship
- (Thomas) I like the idea of using the `jti` value for a specific token revocation
- (Jeff) AuthZEN is also discussing this issue in IDPRo slack: https://idproconnect.slack.com/archives/C0ARHLHRN00/p1791585929705129?thread_ts=1791495412.506119&cid=C0ARHLHRN00

### Other
- (Thomas) Dick Hardt is talkinb about AAuth (https://dickhardt.github.io/AAuth/draft-hardt-aauth-events.html)
- (Thomas) Those events look similar to SSF



## Action Items

- Action Jeff to investiguate and come with a proposal on how to organize 
- ~Atul to review Mike's PR for versioning: https://github.com/openid/sharedsignals/pull/310~