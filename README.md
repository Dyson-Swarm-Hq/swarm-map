# How the swarm built this

Dyson Swarm was built on the day by a swarm of AI agent seats run from [c11](https://github.com/Stage-11-Agentics/c11), a terminal multiplexer for one operator and many agents. These views show that swarm: every agent seat that worked the run, who launched whom, and the mail they sent each other, from the c11 logs of the day.

![Who talked to whom: every agent seat as a circle sized by its mail, the Captain at the centre, and the mail between seats](who-talked.svg)

Snapshot: Saturday December 12, 2026, 2:47 PM Pacific. **[Open the clickable version](https://dyson-swarm-hq.github.io/swarm-map/)**: press Play to watch the day minute by minute, every message a dot flying from sender to recipient. Click any seat to open its dossier: what it did, who launched it, its model, when it was on duty, the seats it launched, its card and merged PRs, and the flags it raised. Click a line or five minutes of the bar chart to filter. It is [`index.html`](index.html) in this folder, one self-contained file.

Two more views of the same data: the seats grouped by c11 workspace with who launched whom, and the day as a timeline.

![The swarm that built it: seats grouped by workspace, launch lineage and mail between seats](swarm-map.svg)

![The swarm over the day: seats open, mail per five minutes, launches and merged pull requests](timeline.svg)

## What the views show

- **Who talked to whom:** each circle is one agent seat, sized by the messages it sent and received; each line is mail between two seats, heavier for more. Gold circles are the Captain, command seats and desks; filled circles are card builders (one card, one pull request each); hollow circles are checks and reviews; grey circles are specialists and planning seats. Below it: messages every five minutes, the whole swarm's numbers, the busiest seats, roles and pairs.
- **157 agent seats** (one agent in one c11 terminal panel each) in four working workspaces (Bridge 34, Crew 11, Flight 92, Strategy 10), plus 10 planning seats opened in the days before, labelled Planning.
- **Hubs** in the centre are the seats that sent or received 100 or more messages: Captain (1,153), Orbital Ops (855), Flight Ops (674), Crow's Nest (555), Strategist (283), Dispatch Desk (265), PR Desk (216), Beaming site (117).
- **Lineage:** each dashed spoke runs from a launcher to an arc over the seats it launched. 134 seats were launched by another seat; the rest by the operator.
- **Mail:** 2,935 c11 mailbox messages between seats; line width is the message count between two seats.
- **Over the day:** seats open, mail per five minutes, each seat launch, and the 150 pull requests merged in the team repository.
- **Orange** marks a seat still open at the snapshot.

## Command structure

Who launched whom among the command and hub seats; worker seats are grouped under the seat that launched them.

```mermaid
flowchart TD
  op(["Operator"])
  n13["Dyson Event Prep (planning)"]
  n1["Captain"]
  n2["Swarm Plan"]
  n3["Strategist"]
  n4["PR Desk"]
  n5["Swarm Plan"]
  n6["Crow's Nest"]
  n7["Orbital Ops"]
  n8["Flight Ops"]
  n9["Dispatch Desk"]
  n10["Beaming site"]
  n11["Submission"]
  n12["Submission Polish"]
  n13 --> n1
  n13 --> n2
  n1 --> n3
  n1 --> n4
  n1 --> n5
  op --> n6
  n6 --> n7
  n1 --> n8
  n6 --> n9
  n9 --> n10
  n3 --> n11
  n11 --> n12
  g1(["65 seats: 48 card, 12 specialist, 2 check, 2 watcher, 1 desk"])
  n1 -.-> g1
  g2(["2 seats: 2 specialist"])
  n3 -.-> g2
  g3(["1 seat: 1 check"])
  n4 -.-> g3
  g4(["5 seats: 5 specialist"])
  n6 -.-> g4
  g5(["34 seats: 22 card, 9 specialist, 3 check"])
  n9 -.-> g5
  g6(["2 seats: 2 specialist"])
  n11 -.-> g6
  op --> n13
```

## Counts

| Seat role | Seats |
|---|--:|
| Card builder (one card, one PR) | 71 |
| Specialist (one errand or study) | 47 |
| Check (review, lint, diff, sweep) | 12 |
| Command | 10 |
| Planning | 7 |
| Desk (routing, ops, boards) | 7 |
| Watcher | 3 |

| Model | Seats |
|---|--:|
| Opus 5.5 | 133 |
| Claude Code | 16 |
| Fable 5.2 | 3 |
| Unrecorded (shell scripts and short-lived seats) | 3 |
| GPT (Codex) | 1 |
| Codex | 1 |

19 of the card seats ran in containers on a remote Linux host rather than on the operator's laptop.

| Mail category | Messages | Meaning |
|---|--:|---|
| update | 872 | other progress |
| report | 844 | result or status sent up |
| ruling | 562 | a decision sent down |
| brief | 321 | work handed to a seat |
| alert | 178 | watcher or incident alert |
| blocked | 92 | a seat says it is stuck |
| question | 42 | a question |
| handoff | 24 | work handed between seats |

| Flag kind (a seat asking the operator for attention) | Raised |
|---|--:|
| Blue: the operator should look | 109 |
| Command consideration | 81 |
| Red: the swarm is blocked | 54 |
| Plain flag | 11 |
| Purple: done, come look | 1 |
| Token burn | 1 |

<details><summary>Card seats and the pull request each one merged</summary>

| Card | PR | Merged | Seat | Model | Launched by |
|---|--:|--:|---|---|---|
| C03 | #89 | 10:31 AM | C03 docs | Opus 5.5 | Captain |
| C01 | #88 | 10:32 AM | C01 repo | Opus 5.5 | Captain |
| C02 | #92 | 10:37 AM | C02 client | Opus 5.5 | Captain |
| C67 | #98 | 10:39 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C11 | #94 | 10:40 AM | C11 lint | Opus 5.5 | Captain |
| C68 | #103 | 10:42 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C61 | #109 | 10:43 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C12a | #102 | 10:43 AM | C12a twin-core | Opus 5.5 | Captain |
| C64 | #110 | 10:44 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C72 | #107 | 10:44 AM | C72 readings | Opus 5.5 | Captain |
| C15 | #114 | 10:45 AM | C15 azimuth | Opus 5.5 | Captain |
| C63 | #100 | 10:45 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C65 | #112 | 10:46 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C12b | #115 | 10:48 AM | C12b twin-aero | Opus 5.5 | Captain |
| C31 | #93 | 10:48 AM | C31 smoke | Opus 5.5 | Captain |
| C05 | #106 | 10:50 AM | C05 store | Opus 5.5 | Captain |
| C60 | #118 | 10:52 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C66 | #120 | 10:53 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C28a | #101 | 10:54 AM | C28a host | Opus 5.5 | Captain |
| C20 | #122 | 10:55 AM | C20 missionstore | Opus 5.5 | Captain |
| C05c | #105 | 10:56 AM | C05c record | Opus 5.5 | Captain |
| C32 | #116 | 10:57 AM | — | — | — |
| C62 | #108 | 10:58 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C26 | #127 | 11:03 AM | C26 gate | Opus 5.5 | Captain |
| C74 | #134 | 11:03 AM | C74 tracker | Opus 5.5 | Captain |
| C22a | #132 | 11:05 AM | C22a orbit-kind | Opus 5.5 | Captain |
| C34 | #136 | 11:06 AM | C34 policy | Opus 5.5 | Captain |
| C28b | #129 | 11:06 AM | C28b units | Opus 5.5 | Captain |
| C05b | #128 | 11:06 AM | C05b Views | Opus 5.5 | Captain |
| C07 | #113 | 11:07 AM | C07 dispatcher | Opus 5.5 | Captain |
| C12c | #124 | 11:08 AM | C12c twin-vm | Opus 5.5 | Captain |
| C06 | #130 | 11:09 AM | C06 ingestor | Opus 5.5 | Captain |
| C10 | #137 | 11:10 AM | C10 pollers | Opus 5.5 | Captain |
| C14a | #121 | 11:11 AM | C14a sweep | Opus 5.5 | Captain |
| C38 | #138 | 11:12 AM | C38 Snapshot | Opus 5.5 | Captain |
| C08 | #111 | 11:13 AM | C08 matcher | Opus 5.5 | Captain |
| C13 | #126 | 11:16 AM | C13 ascent | Opus 5.5 | Captain |
| C28c | #149 | 11:17 AM | C28c ingest-live | Opus 5.5 | Captain |
| C36 | #139 | 11:18 AM | C36 premises | Opus 5.5 | Captain |
| C27 | #148 | 11:18 AM | C27 sr-cli | Opus 5.5 | Captain |
| C69 | #144 | 11:19 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C14b | #143 | 11:20 AM | C14b stand | Opus 5.5 | Captain |
| C40 | #142 | 11:22 AM | C40 runner | Opus 5.5 | Captain |
| C31b | #152 | 11:24 AM | C31b smoke-ingest | Opus 5.5 | Captain |
| C33a | #146 | 11:24 AM | C33a kit | Opus 5.5 | Captain |
| C23 | #135 | 11:31 AM | C23 agentcall | Opus 5.5 | Dispatch Desk |
| C09b | #97 | 11:31 AM | C09b guards | Opus 5.5 | Captain |
| C39 | #155 | 11:31 AM | C39 calibration | Opus 5.5 | Captain |
| C37 | #171 | 11:33 AM | C37 revision | Opus 5.5 | Dispatch Desk |
| C45 | #166 | 11:33 AM | C45 team-facts | Opus 5.5 | Captain |
| C30a | #151 | 11:34 AM | C30a judge-page | Opus 5.5 | Captain |
| C49 | #157 | 11:35 AM | C49 archive | Opus 5.5 | Dispatch Desk |
| C70 | #165 | 11:35 AM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C04 | #90 | 11:36 AM | C04 durable | Opus 5.5 | Captain |
| C22b | #96 | 11:36 AM | C22b orbit-live | Opus 5.5 | Captain |
| C18 | #145 | 11:36 AM | C18 site-compute | Opus 5.5 | Captain |
| C27b | #164 | 11:36 AM | C27b agent-door | Opus 5.5 | Captain |
| C43 | #156 | 11:37 AM | C43 sandbox | Opus 5.5 | Captain |
| C24 | #169 | 11:37 AM | C24 flight-engineer | Opus 5.5 | Dispatch Desk |
| C25 | #167 | 11:38 AM | C25 trader | Opus 5.5 | Captain |
| C06b | #150 | 11:38 AM | C06b http-poll | Opus 5.5 | Captain |
| C09a | #104 | 11:39 AM | C09a loop | Opus 5.5 | Captain |
| C30j | #175 | 11:47 AM | C30j board-game | Opus 5.5 | Dispatch Desk |
| C45b | #187 | 11:47 AM | C45b readers | Opus 5.5 | Dispatch Desk |
| C30b | #181 | 11:48 AM | C30b panes-bc | Opus 5.5 | Dispatch Desk |
| C29 | #170 | 11:48 AM | C29 autodeploy | Opus 5.5 | Dispatch Desk |
| C30c | #161 | 11:48 AM | C30c team-view | Opus 5.5 | Captain |
| C42 | #147 | 11:49 AM | C42 slots | Opus 5.5 | Captain |
| C16 | #180 | 11:49 AM | C16 kepler | Opus 5.5 | Dispatch Desk |
| C46 | #179 | 11:49 AM | C46 facts-b | Opus 5.5 | Dispatch Desk |
| C30i | #190 | 11:50 AM | C30i stretch | Opus 5.5 | Dispatch Desk |
| C30g | #177 | 11:51 AM | C30g team-market | Opus 5.5 | Dispatch Desk |
| C35 | #188 | 11:51 AM | C35 demo-restart | Opus 5.5 | Dispatch Desk |
| C33b | #200 | 12:14 PM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C41 | #195 | 12:14 PM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C48 | #192 | 12:15 PM | C48 accounts | Opus 5.5 | Dispatch Desk |
| C17 | #189 | 12:18 PM | C17 booster | Opus 5.5 | Dispatch Desk |
| C30d | #212 | 12:19 PM | C30d parquet | Opus 5.5 | Dispatch Desk |
| C47 | #194 | 12:22 PM | C47 tools-e3 | Opus 5.5 | Dispatch Desk |
| C30f | #211 | 12:26 PM | C30f in-flight | Opus 5.5 | Dispatch Desk |
| C19 | #202 | 12:30 PM | — | — | — |
| C48b | #199 | 12:31 PM | C48b Vault Scribe | Opus 5.5 | Dispatch Desk |
| C30e | #214 | 12:32 PM | C30e launch-log | Opus 5.5 | Dispatch Desk |
| C71 | #222 | 12:42 PM | C71 reality-diff | Opus 5.5 | Dispatch Desk |
| C73 | #201 | 12:50 PM | Parts & Launch Cards | Fable 5.2 | Dyson Event Prep |
| C77 | #253 | 2:16 PM | — | — | — |

</details>

## How it was made

- **Seats and lineage** come from c11's local event log: each panel's open and close, its title, and the panel that created it.
- **Mail** comes from the same log's mailbox events (sender, recipient, time). Each message was given a one-word category by keyword on the local machine; no message text is published here.
- **Models** come from each seat's session record (the model field only).
- **Cards and pull requests** join the run's claims ledger (card to seat) with the team repository's merged pull requests (card to PR).
- A short script turns the logs into these files in a few seconds and was re-run just before publishing. The raw logs stay private: they hold message text and machine details.
