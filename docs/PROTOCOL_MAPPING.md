# Village Network protocol mapping

Village Radio is a consumer of the [Village Network event protocol](https://github.com/pjm4github/village-network/blob/main/docs/EVENT_PROTOCOL.md).

| Network field | Radio use | Restriction |
| --- | --- | --- |
| `actor` | Attribute a contributor, editor, or service. | Do not expose private identifiers publicly. |
| `intent` | Distinguish submission, review, publication, and correction. | Do not infer consent from intent alone. |
| `policy` | Record classification and review outcome. | Public distribution requires an explicit allow decision. |
| `evidence` | Link controlled source, rights, and approval records. | References must be access-controlled where sensitive. |
| `outcome` | Record quality feedback or incident result. | Avoid proxy metrics being treated as value. |

Protocol evolution belongs to Village Network and requires a compatible version and documented review.