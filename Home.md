Welcome to the Catan wiki!

## Functional requirements
User must be able to create a room
- Room id / link to a room is generated

User in a room must be able to set status to ready

After every player in a room is ready, game start
coutdown is started

See also: catan ruleset

Game is turn based, so:
- At a every point in time, active player is known
- Unless, it is a turn of a robber (discarding cards)

Turn has four phases:
- Play dev. cards 
- Discard cards
- Move robber
- Steal from a player
- Building, dev.cards, tradint, etc. 

Phases are ended by the player in following ways:
- Play dev. cards — dice is rolled
- Discard cards — required amount of cards are discarded
- Move robber — robber is moved to a tile
- Steal from a player — player to steal from is selected
- Building, dev. cards, trading, etc. — end turn is announced

Each phase is timed. Meaning, that after a certain amount 
of wall time passed, the phase is ended prematurely.

If a player times out of it's phase (depending on a phase):
- Play dev. cards — nothing happens. Dice is rolled
- Discard cards – cards are discarded randomly
- Move robber – robber is moved to a random tile,
  you steal from no-one.
- Steal from a player — you steal from no-one.
- Building, dev. cards, trading, etc. – nothing happens. Move is skipped.

Player may not see each others hands (resources + dev. cards)

The game should be accessible via modern web-browsers

## Techical decisions
When user joins the room, persistent,
real-time connection to the server is established

Current game state can be represented via a log
of game events

Said log is replicated to the clients

The information about other player's dev. cards 
cannot be sent to the client

Server derives random values for events

Pseudo-random seed cannot be known by the client

In each room, player is assigned an id, and a secret key

Secret key is persisted on a user's device

Game session is not tied to a TCP connection. We should
allow users to reconnect, and prove their authority by
providing a secret key (maybe a key-exchange and an
encryption in the future)

Supported transmission protocols:
- WebSocket
- WebRTC ???
- Raw UDP ???

## Observations:
- There is a lot of similar game logic in regards to Catan ruleset
  that needs to be present on both server and client
- It would be nice if we won't need to write that logic twice. Since
  it is lost dev. time and may result in logic discrepancy bugs
- Kotlin multiplatform is meh.
- We won't use JS for backend code
- Managed languages are kinda bad in WASM
- Project Panama is promising
- For choice: C, C++, Zig, Rust, D