# Design

Status: draft

The first version's core loop and how its systems fit together. What is wanted and why is in the [outline](outline.md).

## Core loop

```mermaid
flowchart LR
  need[You need something<br/>you can't make] --> deal[Someone sells it,<br/>with strings attached]
  deal --> home[Some groups at home gain,<br/>others are angered]
  home --> answer[You spin it, pay them off<br/>or crack down]
  answer --> need
```

- **A minute:** read an offer, compare it with the alternatives, answer or counter it.
- **An hour:** finish a project, such as a dam or an army, and keep the government standing while paying for it.
- **An evening:** live through a crisis whose causes the players can name afterwards.

A system that doesn't feed this loop has to justify being in the first version.

## Systems

| System | Decides |
|---|---|
| Economy | what each country makes, needs, buys and sells |
| Deals | who gives what to whom, on which terms, and how credible each side is |
| Keys of power | which groups hold up a government, what they demand, who funds them |
| Beliefs | what the public thinks is true, apart from what is true |
| Covert operations | who secretly helps or harms which group, and what evidence is left |
| Transformations | how society slowly changes, which groups rise and fade, and what people come to expect |
| War | who wins, at what cost, from supply, equipment and support at home |

## What feeds what

```mermaid
flowchart TD
  economy[Economy]
  deals[Deals]
  keys[Keys of power]
  beliefs[Beliefs]
  covert[Covert operations]
  war[War]
  change[Transformations]

  economy -->|needs and surpluses| deals
  deals -->|goods, loans, engineers| economy
  economy -->|jobs, prices, shortages| keys
  deals -->|winners and losers| keys
  keys -->|what the government wants and can sign| deals
  beliefs -->|public support| keys
  keys -->|channels to work through| covert
  covert -->|money and arms for a group| keys
  covert -->|exposure| beliefs
  covert -->|broken trust| deals
  economy -->|equipment and supply| war
  deals -->|arms and bases| war
  keys -->|coups and civil wars| war
  war -->|losses| beliefs
  war -->|destruction and occupation| economy
  economy -->|cities, schools, radio and TV| change
  change -->|groups rise and fade| keys
  change -->|rising expectations| beliefs
```

Keys of power is the hub: every other system reaches the player's government through it.

## Transformations

The era's driving idea: **people's expectations rise faster than states can meet them.** Cities, schooling, radio and television show people how others live and who governs them. They come to expect prosperity, a say and dignity, and the blocs sell rival ways of getting there.

- **Slow drivers, caused by play:** the first version has three, which are city growth, schooling and broadcasting.
- **They change who matters.** Landowners and colonial administrations fade; students, unions, the urban middle class and the press rise.
- **Success creates its own opposition.** A dam brings power, factories and cities, and then a generation of students with demands of their own.
- **Ideologies are answers that groups adopt,** not a setting the player picks. Nationalism, communism, liberal democracy and religious politics spread through the same channels as everything else, and change what a group demands.

## Covert operations

An operation goes from one of the sponsor's channels to a group in the target country. There is no single spy service that does everything.

| Channel | Good at | What it costs |
|---|---|---|
| Intelligence services | coups, sabotage, secrets | rival services, and agendas of their own |
| Military advisers and arms dealers | winning over officers, arming rebels | the weapons stay |
| Companies | bribes, strikes, economic pressure | they expect their profits protected |
| Unions, parties and student groups | strikes, movements | they believe in something, and may not obey |
| Churches and religious networks | trust where the state has none | they answer to someone else |
| Radio, press and culture | changing what people believe | slow, and hard to aim |
| Exiles and organised crime | deniable violence | hard to control, damaging when exposed |

Channels differ in reach, deniability and control. Most are themselves groups with demands, so using one puts the sponsor in its debt.

## Colonies

A colony is a playable country whose strongest key of power is foreign. Independence means breaking that key by negotiation, unrest or war, under the same rules as coups and client governments.

## What has to exist first

```mermaid
flowchart LR
  core[Clock, orders,<br/>determinism] --> world[Map and countries]
  core --> net[Lockstep multiplayer]
  world --> economy[Economy]
  world --> keys[Keys of power]
  economy --> deals[Deals]
  keys --> deals
  deals --> ai[AI countries]
  keys --> beliefs[Beliefs]
  beliefs --> covert[Covert operations]
  economy --> war[War]
  keys --> war
  economy --> change[Transformations]
  keys --> change
  beliefs --> change
```

The AI starts with deals and learns each later system as it is added.
