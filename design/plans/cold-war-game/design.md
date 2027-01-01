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

  economy -->|needs and surpluses| deals
  deals -->|goods, loans, engineers| economy
  economy -->|jobs, prices, shortages| keys
  deals -->|winners and losers| keys
  keys -->|what the government wants and can sign| deals
  beliefs -->|public support| keys
  covert -->|money and arms for a group| keys
  covert -->|exposure| beliefs
  covert -->|broken trust| deals
  economy -->|equipment and supply| war
  deals -->|arms and bases| war
  keys -->|coups and civil wars| war
  war -->|losses| beliefs
  war -->|destruction and occupation| economy
```

Keys of power is the hub: every other system reaches the player's government through it.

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
```

The AI starts with deals and learns each later system as it is added.
