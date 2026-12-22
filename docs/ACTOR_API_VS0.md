# Unified Actor API — VS0

VS0 is deliberately three reviewable slices. Nothing in this change adds live
SHANKPIT↔GFD `SV*` mob networking, Hamr World HUD work, matchmaking, ratings
changes beyond the existing values, or RL/ML training.

## 1. File plan

### GoblinFoxDragon — Slice 1 (duel lifecycle)

| File | Change |
|---|---|
| `server/duel/duel.go` | Added `PhaseIdle`, terminal `EndReason`/`Loser`/`EndedAt` fields. Existing `Challenge`, `Accept`, `Forfeit`, `ReportHP`, `ExpirePending` now delegate to the one transition function instead of mutating maps themselves. |
| `server/duel/lifecycle.go` | New. The only authoritative transition table, typed `Outcome`, `EndReason`, `Transition`, `RejectionReason`, `RejectionError`, and `OutcomeFor`. |
| `server/duel/lifecycle_test.go` | New. Challenge/accept/HP/expiry/forfeit and invalid/out-of-order transitions, including per-actor WON/LOST/FORFEIT/CANCELLED. |

### GoblinFoxDragon — Slice 2 (typed intents + MUD adapter)

| File | Change |
|---|---|
| `server/duel/intent.go` | New. `IntentType`, `Intent`, `IntentResult`, and `Manager.ApplyIntent`. It validates actor/target/duel ref and calls the same `transition`. |
| `server/duel/intent_test.go` | New. Intent vs legacy API state equality, duplicate and unauthorized rejection, idempotent non-mutation, duel-ref mismatch, missing fields. |
| `apps2/mud/duel_intent_adapter.go` | New. The text-command adapter: `applyDuelIntent` and the error text helper. It has no validation of its own. |
| `apps2/mud/main.go` | `cmdDuelChallenge`, `cmdDuelAccept`, `cmdDuelForfeit` now build typed intents and call the adapter. Existing player-visible messages are preserved. |
| `apps2/mud/duel_intent_adapter_test.go` | New. The real command handlers vs direct intents, plus duplicate/unauthorized commands. |

### SHANKPIT — Slice 3 (headless scenario)

| File | Change |
|---|---|
| `packages/simulation/actor_scenario.h` | New public contract: phases, duel phases, event bits, typed actions, observation and step result. |
| `packages/simulation/actor_scenario.c` | New implementation: `reset(seed)`, `observe()`, `step(action)`. Movement is `shankpit_simulate_movement_tick`; combat is `phys_try_melee_strike`; the body is a real `witness_ai_spawn_citizen`. No SDL/window/render/input. |
| `packages/simulation/actor_scenario_test.c` | New scripted headless test: reset/observe, movement, one attack, terminal/duplicate rejection, invalid axis/target, and two identical seed/action runs. |
| `Makefile` | New `test-actor-scenario` target. |

### Shared

| File | Change |
|---|---|
| `docs/ACTOR_API_VS0.md` | This plan and the contract below. |

## 2. Contracts

### Go: lifecycle (source of truth for GFD)

```go
type Phase string
const (
    PhaseIdle Phase = "Idle"; PhasePending = "Pending"
    PhaseActive = "Active"; PhaseDone = "Done"
)

type EndReason string
const (
    EndReasonHP = "hp"; EndReasonForfeit = "forfeit"
    EndReasonExpired = "expired"; EndReasonCancelled = "cancelled"
)

type Outcome string
const (
    OutcomeWon = "WON"; OutcomeLost = "LOST"
    OutcomeForfeit = "FORFEIT"; OutcomeCancelled = "CANCELLED"
)

type Transition string
const (
    TransitionChallenge = "CHALLENGE"; TransitionAccept = "ACCEPT"
    TransitionForfeit = "FORFEIT"; TransitionHP = "HP"; TransitionExpire = "EXPIRE"
)
```

The legal edges live in exactly one table:

| from | transition | actor | to |
|---|---|---|---|
| Idle | CHALLENGE | challenger | Pending |
| Pending | ACCEPT | defender | Active |
| Pending | FORFEIT | challenger | Done (CANCELLED) |
| Pending | EXPIRE | server | Done (CANCELLED) |
| Active | FORFEIT | challenger or defender | Done (FORFEIT) |
| Active | HP | server | Done (WON/LOST) |

`OutcomeFor(slot)` is per-actor: a completed HP duel is `WON` for the winner and
`LOST` for the loser; a forfeit is `FORFEIT` for the forfeiter and `WON` for the
other participant; an expiry or a cancelled pending challenge is `CANCELLED` for
both. A non-participant or unfinished duel has no outcome.

### Go: typed intent (source of truth for GFD actor callers)

```go
type IntentType string
const (
    IntentChallenge IntentType = "CHALLENGE"
    IntentAccept    IntentType = "ACCEPT"
    IntentForfeit   IntentType = "FORFEIT"
)

type Intent struct {
    Type    IntentType `json:"type"`
    Actor   string     `json:"actor"`
    Target  string     `json:"target,omitempty"`
    DuelRef string     `json:"duel_ref,omitempty"`
}

type IntentResult struct {
    Accepted     bool
    State        *State
    RejectReason RejectionReason
    Err          error
}
```

`Actor` and `Target` are slot keys. `DuelRef` is optional and, when set, must be
the challenged slot (the VS0 duel reference). Both `Manager.Challenge` and the
MUD text command ultimately call the same `transition`.

### C: headless scenario (SHANKPIT)

```c
typedef enum {
    ACTOR_SCENARIO_MOVE = 0,
    ACTOR_SCENARIO_ATTACK = 1
} ActorScenarioActionType;

typedef struct {
    ActorScenarioActionType type;
    float forward, strafe;  /* [-1,1] */
    int target_id;          /* -1 = the scenario target */
} ActorScenarioAction;

typedef struct {
    int tick; unsigned int now_ms; int actor_id;
    float x, y, z;
    int health, shield, ammo, current_weapon;
    int target_id, target_health;
    float target_x, target_z;
    int nearby_entities, phase, duel_phase, done;
} ActorScenarioObservation;

typedef struct {
    ActorScenarioObservation observation;
    unsigned int events;
    float reward_or_outcome;
    int done, accepted;
    const char *reject_reason;
} ActorScenarioStepResult;

void actor_scenario_reset(unsigned int seed);
void actor_scenario_observe(ActorScenarioObservation *out);
void actor_scenario_step(const ActorScenarioAction *action, ActorScenarioStepResult *out);
```

Phases are `IDLE=0`, `ENGAGED=1`, `DONE=2`; duel phases are `IDLE=0`,
`ACTIVE=1`, `DONE=2`; events are `MOVED=1`, `HIT=2`, `TARGET_DEFEATED=4`,
`ACTOR_DEFEATED=8`.

### PARENA

No PARENA code path owns VS0's duel lifecycle or drives the SHANKPIT witness
scenario: the authoritative state is mutable per-player Go state, and a PARENA mod
is a stateless, total, integer-in/integer-out function compiled ahead of time to
C. Moving the lifecycle into PARENA would therefore hand server authority to a
function with no state, no clock and no slots.

What PARENA does hold is a **read-only mirror** of the actor-facing rules:
`PARENA/stdlib/gfd/duel_protocol.prn` (`duel-outcome`, `duel-transition-allowed`),
with the same encoding every other cross-world rule uses:

```prn
;; phase:      0 idle, 1 pending, 2 active, 3 done
;; end-reason: 0 none, 1 hp, 2 forfeit, 3 expired, 4 cancelled
;; outcome:    0 none, 1 won, 2 lost, 3 forfeit, 4 cancelled
;; transition: 1 challenge, 2 accept, 3 forfeit, 4 hp, 5 expire
;; role:       1 challenger, 2 defender, 4 server
;; allowed:    1 / 0
```

It is kept honest mechanically, not by review:

- `PARENA/scripts/gen_gfd_duel_parity.sh` builds the mirror's C and writes
  `GoblinFoxDragon/server/duel/testdata/duel_parity.txt` (100 rows, generated,
  never hand-edited).
- `GoblinFoxDragon/server/duel/parity_test.go` asserts `transitionTable` and
  `OutcomeFor` produce exactly those rows. Flipping one answer in the mirror makes
  the test fail with the disagreeing row, which was verified by mutation.

So the executable definitions stay in Go (`server/duel`) and C
(`actor_scenario.h`); the PARENA module restates the contract and cannot drift
silently from it.

## 3. Hamr World seam decision

PARENA's Hamr World is shipped to SHANKPIT as a compiled object that exports
`sp_init`, `sp_frame`, `sp_key`, `sp_pointer`, `sp_zone`, … but no per-state
`reset`/`observe`/`step` ABI. Extracting one from inside that object would mean
changing PARENA's survival game state and its emitter, which is the invasive
refactor VS0 forbids.

Instead Slice 3 places the seam on the actor-facing SHANKPIT side: one real
`witness_ai` citizen, one AI actor, and the existing shared movement
(`shankpit_simulate_movement_tick`) and combat (`phys_try_melee_strike`) paths.
That is deterministic, headless, and still authoritative. The next minimal seam,
if the compiled Hamr World state itself must be observed, is a PARENA-exported
snapshot (actor position/health/target/phase) plus a state-only step entry point
that `sp_frame` can call with a supplied clock, without SDL or rendering.

## 4. GFD mob-to-actor adapter (first GFD-facing slice)

The next milestone after VS0's groundwork is not more actor kinds and not a
second AI: it is presenting the mobs GFD already runs as Actor API entities.
Existing mobs keep their AI, position, health, aggro and combat; the adapter is
a view plus a typed action route.

| File | Role |
|---|---|
| `server/actor/actor.go` | Neutral contract: namespaced `ID`, `Facts`, `Action`, `Reason`, `Result`. No game imports, no state. |
| `server/mob/actor.go` | Read side: `ActorID`, `ActorFacts`, `Registry.ActorFacts`. Facts are read from the live `Mob`, never copied. |
| `apps2/mud/mob_actor.go` | Write side: `applyMobActor` routes observe/attack/move against the player's zone. |

**Facts** (all read from `mob.Mob` at observation time): actor ID `mob:<mobID>`,
actor kind `mob`, display name, mob kind, scene ID, position, HP/max HP, AI state
(`idle`/`pursuing`/`returning`/`dead`/`burrowed`), aggro target as
`player:<slot>`, and the actions the mob currently accepts.

**Actions**:

- `observe` — always accepted; returns the facts above.
- `attack` — accepted while the mob is alive and targetable. It calls the existing
  `cmdAttack` engage path, so target selection, auto-approach, tagging and the
  ordinary tick's swing, TP, enmity, loot and kill credit remain the server's one
  implementation. Refused as `actor_dead` or `actor_untargetable` otherwise.
- `move` — always refused with `unsupported`. The mob's AI owns movement
  (chase, leash, burrow travel); accepting a move would duplicate or bypass it.

Requests naming another caller are refused with `wrong_actor`, and IDs that are
not mobs in the caller's zone with `unknown_actor`. Nothing is mutated on a
refusal.

**Tests**: `server/mob/actor_test.go` covers identity stability, facts tracking
the authority, dead/burrowed action sets and foreign IDs.
`apps2/mud/mob_actor_test.go` observes a spawned mob, attacks it through the
contract, resolves the swing through `Registry.TickPlayer`, checks explicit
rejections do not mutate, and confirms the plain `attack` command still targets
as before. Attack rejection coverage also proves that engaging at range does
not bypass the server's own check (`ErrOutOfRange` until the hero closes), that
a target killed through the authoritative combat is then refused as
`actor_dead`, and that a mob in another zone is `unknown_actor`.

## 5. Players on the same contract

The mob adapter's counterpart for heroes: `apps2/mud/player_actor.go` reads a
live `*player` and reports the same `actor.Facts` shape.

| Fact | Source |
|---|---|
| ID | `player:<slot>` |
| kind | `player` |
| name | `p.name` |
| zone, pos | `p.zoneID`, `p.pos` |
| HP / max HP | `p.hp`, `p.maxHP` |
| state | `idle`, `casting` (a cast in flight), `dead` (0 HP, knocked out) |
| target | `p.combat.TargetMobID` as `mob:<id>`, empty when none |
| actions | `observe` |

**Actions**: `observe` is accepted. `attack` and `move` are refused
(`unsupported`): GFD's only player-versus-player damage is the duel lifecycle
(`server/duel`, ended by `ReportHP`) plus an avatar's status effects, so an
auto-attack on a player would be a second PvP implementation; a hero's position
is reported by its client (`svpos`) and clamped by the server's speed rule (a
text hero moves only through MUD commands), so an actor move would be a second
movement authority.

`applyActor` is the one entry point: it sends `mob:` identities to
`applyMobActor` and `player:` identities to `applyPlayerActor`. A player
attacking a mob is a request with `Actor: mob:<id>` and `By: player:<slot>`.
Both kinds then share observation and action while each authority keeps owning
its own state.

**Tests**: `apps2/mud/player_actor_test.go`.

## 6. Hamr World's view

`server/actor/view.go` adds `View` and `BuildView`: a read-only snapshot of one
zone's actors, filtered to that zone and sorted by actor ID, with each fact and
its action list copied so nothing a client holds is aliased to live state.
`apps2/mud/actor_view.go` gathers the facts (`(*player).ActorView`): the heroes
in the zone (the caller included) from `gw.players`, and the zone's mobs from
its `mob.Registry`, each through its own adapter.

The view holds no AI and no state; rebuilding it reads the authorities again, so
a knockout, a target change or a mob leaving the scene shows up on the next
build. Dead and burrowed actors stay in the view with their state, so the client
decides how to draw them.

### Wire form

`server/actor/wire.go` gives the view a transport-independent encoding:

```
<zone> <entry>;<entry>;...
id,kind,name,mobkind,x,y,z,hp,maxhp,state,target,actions
```

Each entry has twelve comma-separated fields, `actions` is `+`-joined, and every
string field is percent-escaped so a label containing a separator cannot change
the shape of the line. `EncodeView` and `DecodeView` round-trip every fact;
the zone is carried once for the view and restored on each decoded fact (the
wire form does not repeat it per actor).

The MUD sends the view to a SURVIVAL client (`svSync`) on its own line:

```
SVACTORS <zone> <i>/<n> <entries>
```

A crowded zone is split between entries across `n` lines, each keeping at most
900 bytes of entry text inside the client's 1023-byte line buffer; a client
concatenates the chunks' entries in order and calls `DecodeView`. It is sent on
arrival in a zone and once per tick whenever the view changed. `SVMOBS`,
`SVPEERS` and `SVROSTER` are untouched: this adds a line, it does not replace
the existing ones.

**Tests**: `server/actor/view_test.go`, `server/actor/wire_test.go`,
`apps2/mud/actor_view_test.go` (live-view round trip, chunk reassembly and line
budget, changed-only delivery, text players receive nothing).

Hamr World's client renders it additively. The page host (`PARENA`,
`stdlib/netkit/host/nk_host_survival.prn`) reassembles the chunks, decodes the
percent-escaped fields, scales GFD units to SURVIVAL units (one unit = 10) and
writes the zone's actors into `stdlib/shankpit_survival/sv_actors.prn`'s table.
That layer draws only the mobs the live `SVMOBS` snapshot does not already stand
in -- corpses, burrows, and mobs past the nearest nine -- while `SVPEERS` keeps
the other heroes. It is read-only (no collision, targeting or AI), and it waits
for the zone's `SVMOBS` snapshot because coverage cannot be known before it
lands; a zone change empties the table until the new view arrives.

**Tests**: `PARENA/tests/shankpit_survival_actors_test.mjs` (the table's
coverage rule, states, clamping and reset).

## 7. Party actions on the same path

Party membership joins the contract with three typed actions; the party code
stays the only authority:

| Action | Meaning |
|---|---|
| `party_invite` | invite another player; `Request.Target` names the invitee |
| `party_accept` | accept the pending invitation addressed to the caller |
| `party_leave` | leave the caller's party (disbanding it when the last member leaves) |

All three act on the caller: `Actor` and `By` are the caller's actor ID. A
player's facts list `observe` plus these three actions; `attack` and `move`
remain absent. `applyActor` routes them to `applyPartyActor`, which calls the
same `partyInvite` core the `invite` command uses, plus `cmdAccept` and
`cmdLeaveParty`. Those functions return the party decision as an error and print
the same player-facing messages as before, so the text commands and the actor
path share one implementation (the actor path resolves the invitee by actor ID,
never by display name).
`gw.parties`, `gw.playerParty`, `gw.pendingInvites` and `party.Party` are still
the only party state; nothing in the adapter mutates them itself.

Refusals are typed:

| Situation | Reason |
|---|---|
| inviter is not the leader | `not_leader` |
| party is at six players | `party_full` |
| invitee is already in a party | `already_in_party` |
| accept with no pending invitation (or the party is gone) | `no_invite` |
| leave when not in a party | `not_in_party` |
| invite self, or name a different caller | `wrong_actor` |
| invitee does not exist | `unknown_actor` |

Party membership is not spatial, and the existing `invite` command already
reaches every online player, so party invitations cross zones; `observe` and
`attack` stay limited to the caller's zone.

**Tests**: `apps2/mud/party_actor_test.go` (actor invite/accept/leave against
the live party maps, cross-zone invite, every refusal without mutation, and the
text commands still behaving as before).

**Still open**: NPC party invitations; the live SHANKPIT↔GFD `SV*` mob
transport.

## 7a. NPCs and quests on the same path

Townspeople are actors of kind `npc` (`npc:<npc id>`) in their zone's view
(`apps2/mud/npc_actor.go`). An NPC is never attacked, moved or partied with.
A caller in its zone may:

| Action | Meaning |
|---|---|
| `observe` | the NPC's facts |
| `talk` | `Result.Said` (its greeting) and `Result.Quests`: each of its quests as the caller stands with it (`locked`, `available`, `active`, `ready`, `done`) |
| `quest_accept` | take the quest `Request.Quest` names; it must be one this NPC gives |
| `quest_turn_in` | hand that quest in and collect its rewards |

The facts list `talk`, plus the two quest actions when the NPC gives quests.
The view is shared, so it says what the NPC can do; which quests a caller may
take is only in that caller's `talk` answer. Both quest actions call the
`questAccept`/`questTurnIn` cores the `quest-accept` and `quest-turn-in` text
commands use, so the quest journal (`server/quest`) stays the only authority.
A quest can require earlier ones (`Quest.Requires`). That is how the first-ship
chain and the Untouchables' chain at Handington Docks run in order.

Quests are paced the FFXI way (`server/quest/pacing.go`): a level, a wait for
the game day to turn, the giver's game hours, and people to talk to before a
hand-in. An offer's `Status` can also be `level`, `waiting` or `closed`, and
its `Note` says what it waits on ("come back at level 3", "talk to
Meat-Hook"). Talking to an NPC a quest sends the caller to counts as the visit.

Refusals: `quest_level`, `quest_wait`, `quest_closed`, `unknown_quest` (no such quest, or not this NPC's), `quest_locked`,
`quest_active`, `quest_done`, `quest_not_active`, `quest_incomplete`,
`fame_too_low` (the talk command's reputation gate), plus the usual
`wrong_actor` / `unknown_actor` / `unsupported`. Nothing changes on a refusal.

The league bots are the first client (`apps2/mud/league_bots_quests.go`). Each
decision a bot hands in a quest that is ready, or takes an open one (at most two
active). Hamr World reads the view but sends no quest requests yet.

**Tests**: `apps2/mud/docks_quests_test.go`, `server/quest/quest_test.go`.

## 8. Verification

```sh
cd MONOREPO/PARENA
PARENA_BIN=./.parena-bootstrap scripts/gen_gfd_duel_parity.sh

cd MONOREPO/GoblinFoxDragon
GOWORK=off go test ./server/actor/ ./server/mob/ ./server/duel/ ./apps2/mud/

cd MONOREPO/SHANKPIT
make test-actor-scenario
make test-witness-ai-zombies   # pre-existing citizen population tests
```

## Also on this shape: BIG_O's enemy scientists (SHANKPIT, 2026-12-22)

`SHANKPIT/packages/simulation/bigo_rivals.h` follows the same rule (observe, one typed action, checked, refused with a reason and no
change) for a whole player: a scientist who harvests DNA, raises a zombie horde and gives it orders. `bigo_rivals_set_policy` puts
any player in a seat; the default is the PARENA rule `rival-plan`. Views and actions are flat structs. Nothing sends them over a
network yet. Test: `make test-bigo-rivals`.
