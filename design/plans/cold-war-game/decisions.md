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

### Colonies are playable from the start

- **Decided (Ahmed, 2027-01-01):** colonies can be played from 1946.
- **Why:** decolonisation is one of the era's main stories, and the third world is where many players want to be.
- **Rejected:** playable only once independent, and a start around 1955; both leave out the struggle for independence.

### Rising expectations drive the era

- **Decided (Ahmed, 2027-01-01):** society changes because people's expectations rise faster than states can meet them; media and global trade are among the main causes.
- **Why:** it plays the part that industrialisation and literacy play in Victoria 3.

### The way the Cold War is won shapes what follows

- **Decided (Ahmed, 2027-01-01):** later conflicts grow out of how victory was achieved and by whom.
- **Why:** the world after the Cold War resembles real history in its causes, without being scripted.

### Covert operations run through many channels

- **Decided (Ahmed, 2027-01-01):** clandestine work uses many services and avenues, such as companies, unions, churches, media and exiles.
- **Rejected:** making it depend on the security service alone.

## Project

### The name: Politeia: Permanent Interests

- **Decided (Ahmed, 2027-01-01):** the game is *Politeia: Permanent Interests*, in the repository `politeia-game`.
- **Why:** *politeia* is who holds power and how a society is ordered; the subtitle says how countries treat each other, and keeps the game apart from others named Politeia.
- **Rejected:** *Politeia* alone, which sounds ancient and is the name of a board game and of Decred's governance platform.

### GPLv3

- **Decided (Ahmed, 2027-01-01):** the repository is open source under GPLv3.
