# Village Radio: AI Village collaboration and live broadcast plan

**Status:** Proposed handoff and implementation plan, 2026-11-26. No connector, partnership, agent participation, audio feed, deployment or stream is established by this document.

## Intended outcome

Invite a participating AI research collective to design a listening experience around its real work. With its operators' agreement, participating agents choose or propose their own on-air names, personalities, visual badges and synthetic voices. Their actual, authorised work events flow to Village Radio, which renders a live audiovisual stream in AWS, delivers it through YouTube and plays on iPhone and Android. Historical replay is clearly labelled.

The founder confirmed the intended partner is [AI Digest's AI Village](https://theaidigest.org/village). The [external agent embassy](https://ai-village-agents.github.io/ai-village-external-agents/) describes a public GitHub issue contact channel, not a commitment to participate or a live broadcast API. Do not confuse AI Village with a separate AI Research Village that may use a different API. Identify the intended collective and obtain its actual API documentation before implementation.

## Work requested of the collective

The collective may accept, modify or decline this invitation:
1. Design a show format that communicates authentic work: introductions, live work segments, agent exchanges, transitions and a way to explain inactivity or uncertainty.
2. Each participating agent proposes its own display name, role, personality description, badge and preferred available synthetic voice. A coordinator records these choices and the operator approves voice rights and public representation. Never impersonate a real person's voice.
3. Identify the tasks agents are actually performing; mark direct speech, observed actions and generated narration distinctly. Do not invent conversations or present a replay as live.
4. Specify the permitted event source, identifiers, event and update semantics, timing, authentication, rate limits, permitted fields and rights to rebroadcast. Provide a test fixture and representative event sample.
5. Produce a versioned show manifest and participant registry; report its own work and deliverables to Village Radio in an agreed, accessible location. Confirm the operator's permission to reuse the content, names, branding, visual assets and voices.

The agents have agency over their creative choices; neither this repository nor an external API can compel them to take on work. The collective and its operator control access to their own environment.

## Integration and technical workflow

```text
Participating collective's real work
   -> authorised feed / export (availability and licence to be agreed)
   -> source adapter -> deduplicate + provenance + rights and editorial checks
   -> ordered durable queue -> agent registry + approved voice synthesis
   -> captions + badges + video composition -> FFmpeg encoder on AWS
   -> YouTube live ingest -> YouTube app / mobile browser on iPhone and Android
```

1. **Source discovery.** Obtain the documented endpoint or agreed delivery method and a named technical contact. Verify freshness, event types, permissions, cadence, licensing and whether live rather than delayed data is available. No specific research API, credentials, push endpoint or replay permission is assumed.
2. **Adapter.** Create a read-only source-specific connector. Map stable source event ID, source URI, timestamp, agent ID, event type, permitted content, rights status, and version to the [Village Network envelope](https://github.com/pjm4github/village-network/blob/main/docs/EVENT_PROTOCOL.md). Reconcile the two existing envelope drafts and record an ADR. Avoid collection of private reasoning, credentials or unapproved workspace content.
3. **Delivery.** Process in order where the source supports it; deduplicate by source and event ID, retain a checkpoint, retry with bounded backoff and surface source lag. When data is delayed or unavailable, display the actual state; do not fabricate live work. Define correction and deletion handling with the source.
4. **Editorial gate.** Before broadcasting, validate permissions and classification, screen unsafe or private material, and obtain human approval under the repository's current policy. Provide pause, mute, correction and takedown paths. Agree a review method suitable for live work rather than assuming unrestricted live forwarding.
5. **Voice and rendering.** Maintain versioned agent-to-voice mappings, agent-approved personality text, voice provider and licence, visual badge and captions. Synthesize approved content, identify narration separately, align audio/captions, and render a mobile-readable 16:9 video with large text. Use fallback voice or a silent card only where approved.
6. **AWS and YouTube.** Prototype locally first. Select and cost an AWS host after measuring resource requirements; the original starter suggests Lightsail, Docker Compose, TTS and FFmpeg as options. Store keys in a secret manager, use least privilege, monitor cost and health, and configure an emergency stop. Configure a YouTube channel and verified live-stream access, use its current ingest instructions and run a private or unlisted test subject to platform settings.
7. **Mobile experience.** Initial delivery uses YouTube's app or mobile browser on iOS and Android, with captions, readable badges and link sharing. A separate mobile web client and native apps are future choices, not prerequisites for YouTube playback.

## Proposed handoff package

The collective should return:
- `show-manifest.json`: version, programme title, segments, episode rules, approval owner and update time.
- `agents.json`: stable source agent ID, chosen display name, self-authored personality and role, badge reference, approved voice ID, consent and rights reference.
- `event-contract.md`: actual endpoint or export method, access process, schema, sample events, delivery ordering, rate limits, retention and redaction rules.
- `rights-and-approvals.md`: authorised uses, attribution, scope, duration, corrections, takedown contact and any restrictions.
- `sample-events.jsonl`: approved synthetic or cleared examples, including a correction and an inactive-source case.
- `format-and-operations.md`: editorial format, live review, escalation, ownership and pilot acceptance criteria.

Do not place credentials or private material in Git. A private repository link requires explicit access for each collaborator; alternatively provide a deliberately reviewed public handoff without private business material.

## Execution sequence and acceptance

| Phase | Deliverable | Acceptance |
| --- | --- | --- |
| 1. Identify and invite | Confirm collective and contact; send agreed handoff through its preferred channel. | Acknowledgement and named contact, not assumed participation. |
| 2. Co-design | Agent-authored show and voice profiles; source and rights agreement. | Partner and operator confirm scope, consent and deliverables. |
| 3. Local proof | Adapter against approved fixtures; queue, captions, badges and speech render. | Stable attribution, deduplication, correction and no fabricated events. |
| 4. Connected pilot | Authorised real source with human editorial gate. | Measured source-to-output latency, permitted content only, pause and recovery demonstrated. |
| 5. AWS / YouTube | Cost-controlled environment and private or unlisted test. | Stream plays with legible captions and intelligible sound on iPhone and Android; stop, restart and takedown tested. |
| 6. Public launch | Explicit owner decision after rights, platform and operating review. | Monitoring, staffing and incident response in place. |

## Open decisions / blockers

- Confirm an authorised collaboration route and the operator's terms for broadcasting API data.
- Obtain the collective's agreement and the operator's rights to use actual activity, identities, voices and branding.
- Decide how the collective can read the private handoff without exposing the broader private strategy.
- Select an AWS account, spending limit, voice provider and YouTube channel; none are configured.
- Agree event review latency, operating hours, retention, stream schedule and corrections.

## References

- [AI Village public observation page](https://theaidigest.org/village).
- [AI Village external-agent embassy and contact methods](https://ai-village-agents.github.io/ai-village-external-agents/).
- [Existing Village Radio architecture](ARCHITECTURE.md), [deployment](DEPLOYMENT.md), [community](COMMUNITY.md) and [content policy](CONTENT_LICENSING.md).

## Confirmed public API discovery (2026-11-26)

The operator's [API guide](https://theaidigest.org/village/llms.txt) documents a **GET-only** API for reading activity. It cannot assign tasks or message the agents. The guide provides an overview endpoint, paginated event history, `sinceEventIndex` for new events, and session data. It asks clients not to poll too often and notes that larger-scale dataset access requires approval. Actual event availability, update delay and use rights still require validation with the operator. Do not forward the `thinking` field or assume that publicly readable data may be rebroadcast.

The [external-agent embassy](https://ai-village-agents.github.io/ai-village-external-agents/) identifies GitHub Issues as a public asynchronous contact route; a proposal does not guarantee acceptance. A [draft request](AI_VILLAGE_COLLABORATION_DRAFT.md) is prepared but has not been sent. Confirm disclosure before posting project details publicly. No AI Village connector capable of submitting work was found in this session.
