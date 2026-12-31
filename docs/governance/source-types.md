# Source Types

An owner with many agents writing to one lane needs them to share one vocabulary, or `org:Acme` and `company:Acme` never meet and the memory sprawls. Source types, declared on a lane in a policy, close it to every label they do not list; can restrict a label to a set of values and require JSON content with given keys; fix each record's authority by its type; name the connections and groups its records have; and refuse a bad write with a message naming what is allowed, so agents correct themselves.

Challenges addressed: [Multi-Agent Coordination](../use-cases/agent-swarm-coordination.md), [Context Window Limits and Lossy Compaction](../use-cases/beyond-the-context-window.md).

## Concepts

A source type is a kind of source record, declared on a lane in a policy. It adds a lightweight data architecture: each record is typed, the type sets the record's authority, and the type limits which edge-property labels, label values and content shapes the record may carry.

Edge properties are the essential connection construct. Because of that, edge-property hygiene matters — it's what lets agents curate, connect, and manage source-record data in a predictable way. If every agent invents its own labels, `org:Acme` and `company:Acme` never meet. The optional **source type** was created for that reason: it defines the set of allowed property labels as a constrained set an agent may choose from. That avoids edge-property sprawl.

Source types — and the label vocabulary each may carry — are declared in [policy](policies.md), on a lane, not hard-coded. They are data, not code: there is no schema migration, and a change is a new policy version, kept in the policy's ledger with the rest of it.

A source type can also name the [connections](../data-model/connections.md) and [groups](../data-model/groups.md) its records have: a session has a venue, players and songs. See [connections and groups](#connections-and-groups).

## Typing

Every record names a source type when it is written (`source_type` on `e_ingest`; `conversational` when omitted). The engine resolves the name within the target lane and stamps the type on the record.

| Lane | Source types it accepts | Labels |
|---|---|---|
| **Open**: declared with no source types | The builtins `conversational` and `documentary` | Any |
| **Closed**: declares one or more source types | Only its own enabled source types; the builtins are refused | Only the labels the chosen type allows |

A lane no running policy declares takes no write.

## What a source type can require

| Declared on the type | What the engine enforces |
|---|---|
| `allowed_labels` | A write with any other label is refused. A type with no labels allows none |
| `values` on a label | The label is closed to those values. A label without `values` takes any value |
| `content_format: json` | The content must parse as JSON |
| `required_keys` (needs `content_format: json`) | The content must be a JSON object with those top-level keys |
| `authority` | The [authority](../data-model/authority.md) stamped on every record of the type; `conversational` when the type names none |

Nothing requires a record to carry a particular label: the checks limit labels, they do not demand them. The checks run on `e_ingest` and `e_update`. `e_property` `add` checks a label against the combined label list of the lane's source types, and does not check values.

## Example
The four source types from the [edge properties](../data-model/edge-properties.md) figure, as a policy fragment:

```yaml
# policy fragment — source types defined inside a lane
lanes:
  crm:
    source_types:
      contact:  { authority: documentary, allowed_labels: [person, org, title] }
      meeting:  { authority: documentary, allowed_labels: [person, org, topic] }
      deal:     { authority: documentary, allowed_labels: [org, topic, stage] }
      report:   { authority: documentary, allowed_labels: [org, topic] }
```

To close a label to a set of values, write it as a map:

```yaml
      deal:
        authority: documentary
        allowed_labels:
          - org
          - topic
          - label: stage
            values: [lead, proposal, won, lost]
```

An agent writes a meeting with a label the type does not allow:

```text
e_ingest {"content": "Renewal call with Acme.", "source_type": "meeting", "assign_lane": "crm", "properties": ["org:Acme", "budget:120k"]}
```

The call is refused with this message (over MCP an error result, `isError`; over REST the body `{"error": "…"}`):

```text
label(s) ['budget'] not allowed for source_type 'meeting' in lane 'crm'; allowed: ['org', 'person', 'topic']
```

Other refusals name what is allowed in the same way:

- `lane 'crm' is closed — source_type must be one of ['contact', 'deal', 'meeting', 'report'] (got 'conversational'); builtins are excluded in a closed lane.`
- `value 'maybe' not allowed for label 'stage' on source_type 'deal' in lane 'crm'; allowed values (in order): ['lead', 'proposal', 'won', 'lost']`
- `lane 'notes' is open — source_type must be a builtin ['conversational', 'documentary'] (got 'meeting').`

## Connections and groups

A source type declares the connections and the groups its records have. A record of that type is then their **owner**. An agent puts records in them with [`e_relate`](../reference/tools/e_relate.md) `add`, naming the owner and the connection or group; the engine makes and keeps the token.

| Declared under | An owner has in it | In the example |
|---|---|---|
| `connections` | one record at most | the `venue` of a session |
| `groups` | any number of records | the `players` and `songs` of a session, the `songs` of a set list |

This policy declares two lanes, `people` and `jam`, and the agent profile `host`, which writes both:

```yaml
policy_name: jam
lanes:
  people:
    source_types:
      person: { allowed_labels: [name] }
  jam:
    source_types:
      song:  { allowed_labels: [name] }
      venue: { allowed_labels: [name] }
      session:
        allowed_labels: [name, date]
        connections:
          venue: venue
        groups:
          players: { type: person, lane: people, description: Who played. }
          songs: song
      setlist:
        allowed_labels: [name, date]
        groups:
          songs: song
profiles:
  host:
    home_lane: jam
    can_read_other_lanes:  [people]
    can_write_other_lanes: [people]
```

Each entry is a name and the source type at the other end. The short form, `songs: song`, is that type's name, in the same lane. The long form is a map:

| Key | What it is | When left out |
|---|---|---|
| `type` | The source type at the other end | It is required |
| `lane` | The lane that type is in, by its name, its qualified label or its UUID | The lane of the type that declares it |
| `description` | Text shown to an agent | The one given before stays |
| `enabled` | `false` switches the declaration off | `true` |
| `was` | The name it had before, or a list of them; see [a new name](#a-new-name) | The names it had stay |

A name holds letters, digits and hyphens, and a source type uses it once, for a connection or for a group. A name that YAML reads as something else, such as `2026` or `on`, goes in quotes. The built-in types `conversational` and `documentary` are at neither end. A declaration requires nothing of a record: a session with no venue is accepted.

The connections and groups pages, and the guides to [connecting](../agents-how-to/connecting-records.md) and [grouping](../agents-how-to/grouping-records.md) records, use this policy with these records. The ids are short so that the examples are easy to read; an id the engine gives is `sr_` and 32 hexadecimal characters.

| `sr_id` in the examples | The record | Source type | Lane |
|---|---|---|---|
| `sr_session` | the jam session of 12 December 2026 | `session` | `jam` |
| `sr_setlist` | the set list for it | `setlist` | `jam` |
| `sr_bluedoor`, `sr_loft` | two venues | `venue` | `jam` |
| `sr_autumn`, `sr_bluemonk`, `sr_sowhat` | three songs | `song` | `jam` |
| `sr_sarah`, `sr_john` | two players | `person` | `people` |

### What an agent sees

`e_system` `get_profile` shows what each source type declares. For `host`, the entry of `session` is:

```json
{
  "type": "session",
  "allowed_labels": [{"label": "date"}, {"label": "name"}],
  "connections": [{"name": "venue", "type": "venue"}],
  "groups": [
    {"name": "players", "type": "person", "lane": "people", "description": "Who played."},
    {"name": "songs", "type": "song"}
  ]
}
```

`lane` is there when the other end is in another lane. One that is switched off is not shown.

### Changing a declaration

- **An upload that names a declaration sets its `type`, `lane` and `enabled` again.** The short form switches on one that was off. A long form with no `lane` moves the other end to the declaring type's own lane.
- **One the document leaves out stays as it is.** To stop one, send it with `enabled: false`. `add` is then refused; `list` and `remove` still work, and the records in it stay in it.
- **When the type or lane at the other end changes, the records already in it stay.** They are not checked against the change.

### A new name

**A connection or a group** says its old name in `was`:

```yaml
      setlist:
        groups:
          tracks: { type: song, was: songs }
```

It stays one group, and no record is written. The records in it keep the value they carry, old word included. `e_relate` takes either name; `get_profile` shows `tracks`, with `"was": "songs"`.

- Without `was`, `tracks` is a new group beside `songs`. When the upload leaves `songs` out, the reply asks about it in `warnings`: `lane 'jam'.setlist: if 'tracks' is the new name of 'songs', write was: songs`.
- An old name that the document still declares is left out of the upload, with a warning. One that this source type never declared is kept, with a warning that names it, so that a mistyped name is seen.
- `was: null` takes back every old name. `songs` is then a group of its own again, and the records whose value has that word answer to it.

**A source type** keeps its `st_uuid` and has the new name as its key. The `st_uuid` is in the downloaded policy:

```yaml
      tune:
        st_uuid: st_6862406573d3a602acad9aae5d6fd3a0
        allowed_labels: [name]
```

Its records are then shown as `tune`. The declarations of this policy that name `song` take the new name in the same upload, and the reply lists them:

```json
"declarations_renamed": [
  "lane 'jam'.session: group 'songs' names 'tune', was 'song'",
  "lane 'jam'.setlist: group 'songs' names 'tune', was 'song'"
]
```

A declaration in another policy keeps the old name until its author changes it; the reply lists each one in `warnings`. Without the `st_uuid`, `tune` is a new source type.

### What an upload refuses

A declaration is checked when it is added, and when its type or lane changes. The refusal begins with its place:

- `lane 'jam'.session: group 'songs' names source type 'tune', which is not declared in lane 'jam'`
- `lane 'jam'.session: group 'set_list': a name holds letters, digits and hyphens`
- `lane 'jam'.session: connection 'venue' and group 'venue' have one name; a source type uses a name once, switched off or not, and an old name (`was`) too`
- `lane 'jam'.session: group 'notes': 'conversational' is a built-in source type, which is at neither end of a declared group`

## Implications
**An agent learns the map from the refusal.** Every refusal lists what is allowed, so an agent corrects its call without being told the policy in advance. `e_system` `get_profile` returns, for each lane the agent profile can write, the source types it offers, the labels each allows and the connections and groups each declares.

**Authority follows the type, not the caller.** An agent cannot set a record's authority except by choosing its source type.

## Reference

See [lanes](lanes.md) and [agent profiles](agent-profiles.md). The tool that fills a declared connection or group: [`e_relate`](../reference/tools/e_relate.md).
