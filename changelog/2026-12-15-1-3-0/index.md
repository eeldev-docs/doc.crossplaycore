---
title: CrossplayCore 1.3.0
slug: 1-3-0
---

## CHANGED

- **Upgrading from 1.2.x** — Review any Blueprint branches or C++ checks that depend on `ECrossplayResult`. Lobby operations now return more specific errors. Existing enum values keep their numeric IDs.

| Condition | Result in 1.3.0 |
| --- | --- |
| The player is already in a lobby | `AlreadyInLobby` (previously `InvalidParameters`) |
| The player is not in a lobby | `NotInLobby` (previously `NotFound`) |
| A lobby creation or join request is already running | `OperationInProgress` |
| The operation requires the lobby owner | `NotOwner` |
| No backend is available for login | `BackendUnavailable` |
| Login is lost while a request waits for sanctions | `ConnectionLost` |

- Friend lobby and leaderboard queries can return `PartialSuccess`. Their Blueprint nodes deliver available results through **On Success**. Check the result code and message to see what failed.
- With **Stats Service** set to **Both**, a write that succeeds on only one backend returns `PartialSuccess`. The message identifies which backend accepted the write. Retrying an additive write on both backends can count it twice.
- Steam leaderboard queries now process more than 100 players in batches. EOS user score queries now use the leaderboard's start and end times.

## ADDED

- Added **Cancel Quick Match**, **Is Quick Match Running**, and **On Matchmaking State Changed**. You can cancel while waiting for sanctions, searching, joining, or creating a lobby. If a lobby request is already in flight, Quick Match waits for cleanup before reporting cancellation.
- Added matchmaking and friend session discovery to the Crossplay Online Subsystem through `StartMatchmaking`, `CancelMatchmaking`, and `FindFriendSession`.
- Added Blueprint nodes to find friends' lobbies, remove lobby attributes, and read leaderboard pages, specific players, or ranks around another player.
- Added Blueprint helpers to check lobby capacity, membership, ownership, attributes, and pending operations. **Can Create Lobby** and **Can Start Quick Match** let you check whether an action is available before enabling it in your UI.
- Added **Get Crossplay Diagnostics**, **Get Last Disconnect Reason**, **Get Last Disconnect Message**, and **Has Crossplay Capability** for troubleshooting backend availability, login, matchmaking, and voice.
- Added the **Stat Names** setting for queries that omit stat names. Steam requires a list of names to read. **Reset Crossplay Stats** can reset the local player's Steam stats in non-Shipping builds. EOS returns `NotSupported`.

## FIXED

- Fixed Quick Match continuing after cancellation from a matchmaking event or reporting success after the player left the lobby.
- Fixed late EOS lobby updates restoring a lobby the player had already left. Losing login now preserves the lobby ID in **On Lobby Left** so the Online Subsystem can clear the matching session.
- Fixed overlapping matchmaking cancellation and session destruction losing callbacks. If leaving the lobby fails, the Online Subsystem keeps the session and reports that cancellation failed.
- Fixed lobby requests made from **On Login Status Changed** starting before the initial sanctions check. Logging out now cancels requests waiting for that check.
- Fixed `FindSessionById` reporting nonexistent sessions as valid and canceled searches overwriting newer results when reusing the same search object.
- Session updates now remove stale advertised attributes and attempt to restore the previous attributes, capacity, and visibility if an update fails.
- Fixed Steam reporting success when it failed to write required lobby data, publish a match address, or remove it at the end of a match.
