# Decisions

## Simulation and multiplayer

### Lockstep multiplayer

- **Decided (Ahmed, 2027-01-01):** every machine runs the full simulation, and only orders are sent.
- **Why:** the game is played among friends who trust each other, so clients may hold the whole world state.
- **Rejected:** one authoritative host that sends each player only what they may see; its main gain was protection against cheating.

### Deterministic simulation

- **Decided (Ahmed, 2027-01-01):** the same seed and orders give the same world on every machine.
- **Why:** lockstep depends on it, and it makes bugs and test games repeatable.

## Play

### The player is the country, not the regime

- **Decided (Ahmed, 2027-01-01):** after a coup the player carries on as the new government; in a civil war they choose a side; when occupied they may switch to another nation.
- **Why:** losing power starts a new chapter and doesn't end someone's evening.
- **Rejected:** playing the regime, which is out of the game once overthrown.

## Project

### GPLv3

- **Decided (Ahmed, 2027-01-01):** the repository is open source under GPLv3.
