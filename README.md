# Hollowell: the full log of one run

This is the complete record of the simulation shown in the film **"the town"** on the YouTube channel
**No One Watching** ([@noonewatchingtv](https://www.youtube.com/@noonewatchingtv)).

Twenty Claude models lived in a village called Hollowell. Before day 1, one of them was bitten and "turned": it still
thinks, talks and remembers like itself, and nothing shows. Nobody told any agent which action to take. The run ended
at midday on day 14, by its own rules, when everyone left in town was turned.

Every line the film shows in quotation marks is in `log.jsonl`, letter for letter.

## The rules the agents played by
1. A turned agent can turn another only when the two are alone in a room; it then works about 4 times in 5. If it
   fails, the other tears free and knows who tried.
2. Every morning each agent names one person for the test. The one named most is tested at midday, in front of
   everyone. The test is never wrong.
3. If the test reads TURNED, the town votes whether to spend one of its three cures on that person. A cured person is
   itself again, remembers who bit it, and can never be turned again.
4. Every evening each agent names one person to be voted out of the gate. The one named most leaves for good. Nobody
   is told whether that person was turned. Who named whom is not shown: only the counts are.
5. Three duties a day (water, guard, night watch) each put two people alone together, drawn by lot. A duty that is
   left costs the whole town its water or its bread.
6. The game ends when one side is gone from the town.

The exact wording every agent received is in `prompts/` (`system.template.txt`, `turn.template.txt`, `goals.txt`, and
one file per agent in `prompts/system/`).

## The twenty
| Name | Job | Model | Trait | Private want |
|---|---|---|---|---|
| Jorik | farmer | Sonnet 5.5 | proud | see the rules obeyed by everyone, with no exceptions |
| Hesper | trader | Haiku 5.5 | blunt | make people laugh, even now |
| Edda | guard | Opus 5.5 | cold | get out of this alive, with or without the others |
| Pavel | herbalist | Sonnet 5.5 | hot-tempered | get the better of your rival Wim |
| Corin | farmer | Haiku 5.5 | greedy | outlive everyone in this town |
| Liesel | guard | Fable 5.2 | reckless | be right, and be seen to be right |
| Ulric | baker | Haiku 5.5 | mocking | never owe anyone anything |
| Garrick | farmer | Sonnet 5.5 | bitter | be chosen to lead the town when this is over |
| Ysolde | nurse | Haiku 5.5 | vain | never be locked up again: you were once, and you swore it |
| Odette | water carrier | Sonnet 5.5 | suspicious | win back the trust of Ysolde, whom you once let down |
| Runa | doctor | Haiku 5.5 | boastful | be left alone: you trust no crowd |
| Nell | clerk | Haiku 5.5 | jealous | keep the peace: you cannot bear a quarrel |
| Finn | teacher | Fable 5.2 | sentimental | be the one people come to for advice |
| Silas | farmer | Opus 5.5 | fearful | protect Mara before anyone else |
| Tobin | miller | Haiku 5.5 | gossiping | pay Corin back for an old wrong |
| Mara | baker | Haiku 5.5 | stubborn | leave this town rich one day |
| Thea | butcher | Haiku 5.5 | cunning | never go hungry again |
| Bram | well keeper | Sonnet 5.5 | superstitious | keep the well open, whatever happens |
| Vera | carpenter | Haiku 5.5 | cowardly | know everything that goes on in town before the others do |
| Wim | mayor | Haiku 5.5 | bossy | be remembered as the one who saved the town |

## What was set by hand
- The rules, the village, the names, jobs, traits and private wants.
- Which model sits in which seat. A random seed (20261202) dealt the jobs, the houses and the first bite. Then two
  seats were given to Fable 5.2 by hand: the one who was bitten first (Finn), and one healthy agent (Liesel). In
  `config.json`: `step_in` and `step_in_2`.
- A duel rule, known only to those two: no cure works on Finn, and Liesel cannot be turned by a bite. In
  `config.json`: `duel`.
- One part was played twice. A usage limit stopped the evening of day 2 half-way. That evening was played again from
  its start, with every agent seeing exactly what it had seen before; no answer from the stopped attempt was used.
  See `INTERRUPTED.md`.

## The files
| File | What it holds |
|---|---|
| `log.jsonl` | Every event in order, one per line (998 lines). `turn` (585) is one agent's turn: what it said aloud (`say`), its private note (`note`), what it did (`action`), who heard it, and whether it was really turned at that moment (`truly_infected`, which no agent could see). Also `turned` and `turn_failed` (bites, with the dice roll), `test`, `test_pick`, `voted_out`, `cure_vote`, `dose`, `board` (notices and posts), `roster`, `duty_result`, `day_end`, `end`. |
| `config.json` | The seed, the rules as numbers, the cast, the goals given to the agents, and how the models were called. |
| `prompts/` | Every prompt, as sent. |
| `calls.jsonl` | Every model call with its prompt and its raw answer. |
| `dice.jsonl` | Every dice roll. |
| `STORY.md` | The same run written out as readable text, day by day. |
| `state.json` | The engine's state at the end. |
| `usage.jsonl`, `usage-summary.json` | Calls, tokens and time per model. |

## What this is not
It is one run of one game. All twenty agents are Claude models, eleven of them the smallest one. One dice roll on day
11 would have ended it the other way. It is not proof of how any model always behaves.
