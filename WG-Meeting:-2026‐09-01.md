## Agenda
- PRs needing review ([#310](https://github.com/openid/sharedsignals/pull/310), [#353](https://github.com/openid/sharedsignals/pull/353))
- Event Signature Algorithm — RS256 vs FAPI ([#350](https://github.com/openid/sharedsignals/issues/350))
- Complex Subjects in the CAEP Interop Profile — decision ([#351](https://github.com/openid/sharedsignals/issues/351))
- Interop Profile scope: all CAEP events, or the current minimum?
- Conformance / Interop testers
- WISE and IITP Events (General Discussion)
- AOB


## Attendees
- Mike Kiser (SailPoint)


## Notes

### PRs needing review

[PR #310](https://github.com/openid/sharedsignals/pull/310) — "Create 1.1 draft documents from 1.0, retaining 1.0". Blocker stated on 08-25: needs two reviewers. Currently one review, a 2025 comment rather than an approval.

Note: the 08-25 notes record this PR as renaming the current docs to 1.1. That was the earlier approach, which the PR replaced — it now creates 1.1 from 1.0 and retains 1.0.

[PR #353](https://github.com/openid/sharedsignals/pull/353) — editorial follow-up to #349, no normative change. `current_level` defers to CAEP rather than enumerating `(LOW, MEDIUM, HIGH)` inline, which would otherwise go stale if [#330](https://github.com/openid/sharedsignals/issues/330) adds `UNKNOWN`; and the section sign is transliterated under `coding: us-ascii`, so the published page currently reads "1.0 S.3.8.1". Needs a reviewer and a workflow-approval click (fork PR).


### Event Signature Algorithm — RS256 vs FAPI

[#350](https://github.com/openid/sharedsignals/issues/350) — raised by @TakahikoKawasaki, 2026-08-24. Not yet discussed.

Section 2.6 requires all events to be signed with `RS256`. The issue asks whether the profile should also allow `PS256`, `ES256`, and `EdDSA`, per the FAPI 2.0 Security Profile.

Worth noting: the profile already references FAPI normatively (Section 2.7.1, "see FAPI for additional considerations") while mandating an algorithm FAPI-based ecosystems prohibit. As a comment received during the public review period it needs a disposition on the record either way.


### Complex Subjects in the CAEP Interop Profile

[#351](https://github.com/openid/sharedsignals/issues/351)

Last week: all to read the issue and discuss. For decision today.

Comments since:

- (Thomas) The transmitter conformance tests accept any subject listed in Section 2.5; the current implementation warns when a complex subject is observed, and that warning will be removed once complex is officially allowed. The receiver tests will emit an event per subject in the `ssf.subjects.valid` array.
- (Yair) Supportive of Option C and the proposed text. Notes interoperability testing against at least six different receivers, none of which had trouble accepting a device compliance event with a complex format.

The writeup preferred the narrower per-event option (C) over a profile-wide requirement (A) for two reasons: avoiding a breaking change for existing Receivers, and avoiding disruption to the review period. Yair's testing speaks against the first and the review clock is no longer a constraint, so (A) deserves a fairer hearing than the writeup gave it — it is simpler to state, avoids putting subject requirements into a Section 3 that currently constrains only event-specific claims, and is closer to what was floated on 08-25 ("you must support these three, and additional subject types").

Remaining decisions: where the text lives, how much interpretation to require, and the `opaque` carve-out.


### Interop Profile scope: all CAEP events, or the current minimum?

Raised by Apoorva on [2026-08-25](https://github.com/openid/sharedsignals/wiki/WG-Meeting:-2026%E2%80%9008%E2%80%9025).

Thomas was in favour in principle, noted the conformance tests already support all event types, and suggested a writeup and a later version rather than folding it into 1.0. No owner assigned. Apoorva's concern about the review clock no longer applies; Thomas's request for a writeup stands.

If taken up, it interacts with #351 — a broader event set widens the set of events whose CAEP examples use complex subjects.


### Conformance / Interop testers

Carried from [2026-08-18](https://github.com/openid/sharedsignals/wiki/WG-Meeting:-2026%E2%80%9008%E2%80%9018), not picked up on 08-25. Thomas was still looking for one more poll receiver and one more poll transmitter; so far caep.dev and Keycloak. Test logs appreciated.


### WISE and IITP Events (General Discussion)

- IITP: https://derrumbe.github.io/openid-iitp
- WISE: https://github.com/identitymonk/openid-wise
- Comparison: https://derrumbe.github.io/openid-iitp/openid-iitp-wise-comparison.html

Carried from 08-25. Thomas asked for a structural / common-metadata comparison in addition to the event overlap. Apoorva has PRs open against WISE. Jeff reported the authors would meet and return with a way forward.


## Action Items

Carried over and still open:

- [ ] (Kiser) Check and provide feedback on SSF WG interop requirements for H2 2026 — from 08-18
- [ ] (Kiser / Sean) Assess WISE and IITP and propose a way forward — from 08-18
- [ ] (Thomas) Recruit one more poll receiver and one more poll transmitter — from 08-18
- [ ] (All) NIST IR 8587 — final and threat document expected from CISA; consider commenting once published


## Misc

No discussion needed, recorded for the minutes:

- **Review period** — the Interop Profile can be updated during the public review period without restarting the clock. Removes the process blocker previously carried against #350, #351 and #353.
- **Risk Level Change** — [#347](https://github.com/openid/sharedsignals/issues/347) closed; [PR #349](https://github.com/openid/sharedsignals/pull/349) merged 2026-09-01 and published as Section 3.4. [#330](https://github.com/openid/sharedsignals/issues/330) (`UNKNOWN`) deferred to 1.1.
- **Multi push draft** — https://datatracker.ietf.org/doc/draft-deshpande-secevent-http-multi-set-push/03/ — Apoorva to consider Thomas's request for explicit language that ordering within the SETs object cannot be relied upon; Section 6.1 covers ordering. Raise under AOB if there is an update.