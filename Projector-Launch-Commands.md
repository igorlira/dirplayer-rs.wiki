Archived Shockwave games are often not playable by loading the game
movie directly. Many were published behind a **leech-protection
wrapper** — a small `.dcr` whose only job is to fake the environment
and then redirect to the real game — and the wrapper itself is inert
without the arguments the original launcher supplied.

Preservation projects solve this with the **Flashpoint Shockwave
Projector** (`SPR.exe`, by Anthony Kleine), a Director projector that
takes command-line arguments, applies them through the
[LeechProtectionRemovalHelp Xtra](#leechprotectionremovalhelp), then
starts the movie. A typical entry looks like this:

```
"http://www.miniclip.com/games/agent-freeride/en/wrapper_silentbaystudios.dcr"
  --do "member('gameUrl').text = 'http://www.miniclip.com/games/agent-freeride/en/agent_freeride.dcr'"
  --bugfixShockwave3DBadDriverList
```

dirplayer-rs implements that launcher surface, so an archived entry can
be played from its original wrapper rather than from a hand-patched
copy of the game.

This page covers:

- [LeechProtectionRemovalHelp](#leechprotectionremovalhelp) — the environment-faking Xtra
- [Launcher payloads](#launcher-payloads) — `--do`, `--doBefore`, `--go`
- [Applying a launch command](#applying-a-launch-command) — extension, polyfill, dev UI and Electron
- [Dev UI / Electron: Fetch & Load](#dev-ui--electron-fetch--load) — play straight from an archive entry URL
- [The legacy-server rewrite](#the-legacy-server-rewrite) — why the original URL gives "Invalid codec"
- [Quoting](#quoting) — why launch commands use `'` and we rewrite it
- [`go(frame, movie)` semantics](#goframe-movie-semantics) — why the wrapper works at all
- [Worked example](#worked-example) — Drift Trike, end to end
- [What is not supported](#what-is-not-supported)

See [Movie Loading Parameters](Movie-Loading-Parameters) for the
`_runMode` / `_moviePath` reserved external params, which cover the same
ground declaratively when you control the embed and don't need the
wrapper at all.

---

## LeechProtectionRemovalHelp

`LeechProtectionRemovalHelp` (Anthony Kleine) makes a movie believe it
is still running from its original home. dirplayer-rs implements all
sixteen handlers; a movie can call them as bare globals (the form the
Xtra's own README documents) or on an instance from
`new(xtra "LeechProtectionRemovalHelp")`.

| Handler | Effect |
| --- | --- |
| `setTheMoviePath` *string* | `the moviePath`, `the path`, `_movie.path` |
| `setTheMovieName` *string* | `the movieName`, `the movie`, `_movie.name` |
| `setThePlatform` *string* | `the platform`, `the environment.platform` |
| `setTheRunMode` *string* | `the runMode`, `_player.runMode`, `the environment.runMode` |
| `setTheProductVersion` *string* | `the productVersion`, `_player.productVersion` |
| `setTheMachineType` *integer* | `the machineType` |
| `setTheEnvironment_shockMachine` *integer* | `the environment.shockMachine` |
| `setTheEnvironment_shockMachineVersion` *string* | `…shockMachineVersion` |
| `setTheEnvironment_productBuildVersion` *string* | `…productBuildVersion` |
| `setTheEnvironment_osVersion` *string* | `…osVersion` |
| `setExternalParam` *name, value* | adds/updates an external parameter |
| `forceTheExitLock` *integer* | pins `the exitLock` |
| `forceTheSafePlayer` *integer* | pins `the safePlayer` |
| `disableGoToNetMovie` | `gotoNetMovie` becomes a no-op |
| `disableGoToNetPage` | `gotoNetPage` becomes a no-op |
| `bugfixShockwave3DBadDriverList` | accepted, no-op (see below) |

Three details matter in practice.

**"Force" is stronger than "set".** `forceTheExitLock` and
`forceTheSafePlayer` don't just change what a read returns — they also
make the movie's own *writes* to those properties do nothing. That is
the point: a leech check typically re-asserts the value it wants
immediately before testing it, and a getter-only override would be
defeated.

**The overrides outlive a movie load.** They live on the player rather
than the movie, so they survive `gotoNetMovie` / `go … movie`. This
matches the Xtra's documented behaviour ("stay set … even after going
to other movies") and is essential, because the check usually lives in a
*later* movie than the one that set the overrides.

**`bugfixShockwave3DBadDriverList` is a deliberate no-op.** In Director
it patches the Shockwave 3D Asset Xtra's hardcoded bad-driver blacklist,
which made Director refuse hardware acceleration on unrecognised GPUs.
dirplayer-rs renders through WebGL2 and keeps no such blacklist, so
there is nothing to patch — but the call must still succeed, or the
movie's setup script aborts on it.

`setExternalParam` writes into the same map the host page's external
parameters land in, so it is visible to `externalParamValue()` and
friends. That map is insertion-ordered: `externalParamName(n)` and
`externalParamValue(n)` are *indexed* accessors, so the order params
were supplied in is observable from Lingo.

---

## Launcher payloads

Three projector arguments have no Lingo-side equivalent, so dirplayer-rs
exposes them as host-side inputs.

| Argument | JS API | e2e config key |
| --- | --- | --- |
| `--do` | `set_startup_do(code)` | `[movie] startup_do` |
| `--doBefore` | `set_startup_do_before(code)` | `[movie] startup_do_before` |
| `--go N` | `set_startup_go(frame)` | `[movie] startup_go` |

**`--do`** runs Lingo "in the scope of the game being curated **after**
it has been loaded" — dirplayer-rs evaluates it once, after the movie
loads and before its `prepareMovie`. This is the workhorse: it is how a
wrapper gets told where the real game lives.

**`--doBefore`** runs its payload **before** the movie loads. The
projector documents it for curator diagnostics.

**`--go N`** jumps to a frame once the movie is running. It is applied
*after* the movie's own `prepareMovie` / `startMovie` / `exitFrame`, so
a curator's frame isn't immediately overwritten by the movie's opening
navigation.

All three are consumed on first use, matching the projector: the
argument applies to the movie being launched, not to every movie the
session subsequently loads. All three are evaluated through the same
runtime Lingo evaluator as `do`, which accepts a **sequence of
statements**, one per line — not handler definitions.

A payload that fails to parse is reported to the browser console and is
**not** fatal; the projector starts the movie either way.

```js
// Play an archived entry from its original wrapper.
set_startup_do("member('gameUrl').text = 'http://localhost/afr/agent_freeride.dcr'");
// …then load http://localhost/afr/wrapper_silentbaystudios.dcr
```

---

## Applying a launch command

Archive front-ends publish the whole command as one string on the
element that hosts the player — Flashpoint entries use a
`data-launch-command` attribute:

```html
<div class="player-container"
     data-launch-command="&quot;…/wrapper_silentbaystudios.dcr&quot; --do &quot;member('gameUrl').text = '…'&quot; --bugfixShockwave3DBadDriverList">
```

**Every surface reads and executes this** — nothing page-side is
required:

| Entry point | How the command is obtained |
| --- | --- |
| Browser extension | auto-detected from the page it is injected into |
| Shockwave polyfill | auto-detected from the page it is embedded in |
| `EmbedPlayer` component | auto-detected, or passed via its `launchCommand` prop |
| Dev **Load Movie** view | paste an archive entry URL and press **Fetch & Load** |
| Electron | same as the dev view — it runs the same UI |

The extension and the polyfill both mount `EmbedPlayer`, which looks for
`data-launch-command` anywhere in the page when it isn't given one
explicitly. The lookup lives in the component rather than being threaded
down as a prop, because the two reach it through different call chains
and the attribute is a page-level fact.

The parser lives in `src/utils/launchCommand.js` and is bundled into
every player. It handles the quoted movie URL, `--do` / `--doBefore`
(accumulated in order), `--go N`, `--setExternalParam "k" "v"` pairs,
every [LeechProtectionRemovalHelp](#leechprotectionremovalhelp) flag,
and an `SPR.exe` path prefix.

### Dev UI / Electron: Fetch & Load

Put an archive entry URL (e.g. `https://ooooooooo.ooo/?id=…`) in
**Loader / archive entry URL** and press **Fetch & Load**. The page is
fetched through the dev CORS proxy, and if it carries a
`data-launch-command` that is used in preference to scraping an
`<embed>` — archived entries are usually launched from a wrapper movie
that is inert without the command's `--do`, so an embed scrape would
find either nothing or a wrapper with no way to reach the game.

The movie URL and external params are filled into the form, the CORS
proxy is switched on, and the entry is saved to the recent list, so you
can reload it later without re-fetching.

Start the proxy first — `node cors-proxy.cjs` — and **restart it after
updating dirplayer**: node reads the script once at startup, so a
running instance keeps serving the old code.

### The legacy-server rewrite

A launch command names the movie by its **original** URL, which is
usually long dead. `http://www.miniclip.com/…/wrapper_silentbaystudios.dcr`
answers a 301 to a small HTML page today, and handing that to the player
surfaces as:

```
Failed to load movie: Failed to parse movie file '…': Invalid codec
```

Archive front-ends serve the real bytes from a legacy content server,
advertised on the same element:

```html
data-legacy-server="https://infinity.unstable.life/Flashpoint/Legacy/htdocs"
```

under a **scheme-stripped mirror** of the original path. Fetch & Load
rewrites onto it:

```
http://www.miniclip.com/games/agent-freeride/en/wrapper_silentbaystudios.dcr
  -> …/Legacy/htdocs/www.miniclip.com/games/agent-freeride/en/wrapper_silentbaystudios.dcr
```

Only the entry movie needs rewriting: everything the movie fetches later
(`gameloader.dcr`, the `.w3d` levels, `sounds.cct`) is requested
*relative* to it, so it resolves under the legacy path automatically.

The rewrite is a no-op when the page advertises no legacy server, when
the URL already points at one, or when it isn't an absolute http(s) URL.

> **Not applied by the extension or the polyfill.** They read the launch
> command but not `data-legacy-server`. On a real archive page the site's
> own fetch interception generally serves the original URLs already, so
> the rewrite is a *dev-host* concern — it exists because the dev UI
> fetches those URLs directly.

The `--setThe*` / `--forceThe*` / `--disable*` flags are **synthesised as
Lingo calls** and prepended to the `--do` payload, rather than each
getting its own JS API. They are already callable Lingo globals, and
`--do` runs after the movie loads but before its `prepareMovie` — which
is exactly when the projector applies them. So this command:

```
"a.dcr" --setTheRunMode "Author" --forceTheExitLock 0 --do "put 1"
```

becomes a movie URL of `a.dcr` plus a startup payload of:

```lingo
setTheRunMode("Author")
forceTheExitLock(0)
put 1
```

Two resolution rules worth knowing:

- **The movie URL is a fallback.** An explicit `src` on the embed wins;
  the command supplies the movie only when there isn't one.
- **Embed params beat command params.** A `<param>` / `data-sw-…` value
  on the host element is the more specific statement of intent than a
  curator's `--setExternalParam`.

To drive it by hand instead — note the payloads must be installed
*before* the load, since the movie-init sequence consumes them:

```js
import { set_startup_do, load_movie_file } from 'vm-rust';

set_startup_do("member('gameUrl').text = 'http://localhost/afr/agent_freeride.dcr'");
await load_movie_file('http://localhost/afr/wrapper_silentbaystudios.dcr', true);
```

Worth knowing if you are comparing against a reference implementation:
**9o3o's web player parses only two things** — the first quoted token as
the `<embed src>`, and `--setExternalParam` pairs. It silently discards
`--do`, `--bugfixShockwave3DBadDriverList` and every `--setThe*` flag.
For an entry whose wrapper depends on `--do`, that yields a movie loaded
with its placeholder URL intact, so it is not a useful oracle for
whether a title *should* work.

---

## Quoting

Lingo has exactly one string delimiter, `"`. Launch commands
nevertheless write their payloads with `'`:

```
--do "member('gameUrl').text = 'http://…/agent_freeride.dcr'"
```

because the whole `--do` argument is itself inside double quotes and
nesting them would require escaping. The projector undoes this before
evaluating, and so does dirplayer-rs — **but only when the payload
contains no double quote of its own**. If it does, the payload is
already Lingo-quoted and an apostrophe in it is a literal apostrophe,
not a delimiter.

---

## `go(frame, movie)` semantics

This is the behaviour that makes wrappers work, and it is worth stating
explicitly because it is easy to get wrong.

> *Director Scripting Dictionary, 11.5, `go()`:*
> Calling `go()` with the `movieName` parameter **loads** frame 1 of the
> movie. If `go()` is called from within a handler, the handler in which
> it is placed **continues executing**.

Both halves matter together: the target movie is loaded *at the call*,
and the rest of the calling handler then runs **against the new movie's
cast libraries**. dirplayer-rs therefore mounts the movie inside `go()`
before returning, and defers only the new movie's init sequence
(`prepareMovie` / `startMovie` / …) until the calling handler has
unwound — running it re-entrantly from inside the old movie's handler
would be wrong.

Wrappers depend on this completely. A typical wrapper does its whole
handoff in one `exitFrame`:

```lingo
go(1, "gameloader.dcr")                          -- mount #1, mid-handler
…
move(hsController, member(1, 2))                 -- cast lib 2 == GAMELOADER's
mgr = [#services: new(script("MiniclipServices script")), …]
…
go(1, togo)                                      -- mount #2: the game
```

`member(1, 2)` and those parent scripts belong to **gameloader**, not to
the wrapper — the wrapper is a single-cast movie. With the load deferred
they resolve against the wrapper's own cast and the movie dies on
`Script not found`.

If the fetch cannot be completed the call falls back to the old deferred
transition and logs an error rather than freezing.

---

## Worked example

Drift Trike (Flashpoint entry `4ee880f2-…`) launches from:

```
"…/wrapper_silentbaystudios.dcr"
  --do "member('gameUrl').text = '…/drift_trike.dcr'"
  --bugfixShockwave3DBadDriverList
```

The chain that produces, in order:

1. `--do` seeds `member("gameUrl").text`. The member is **not** empty in
   the `.dcr` — it ships a `game-name/game_name.dcr` *placeholder*, so a
   missing `--do` shows up as a 404 on that placeholder rather than as
   an obvious blank.
2. The wrapper's `exitFrame` fakes the environment through the Xtra,
   then `go(1, "gameloader.dcr")` — mounted mid-handler.
3. Still in the same handler, it builds `MiniclipGameManager` from
   gameloader's second cast library and relocates a script member into
   it.
4. `go(1, togo)` mounts the game itself; the handler finishes; the game
   initialises with those globals intact.

This is covered by the `misc_drift_trike` e2e, which asserts the
mid-handler contract directly: `mcgm`'s instances are live, and they can
only have been constructed while gameloader's cast was mounted.

---

## What is not supported

**`--newScriptName` / `--newScriptText` / `--newScriptType`** inject a
new script member into the game, one `--newScriptText` per line. These
are **not implemented**: dirplayer-rs has no Lingo compiler, so source
text cannot become callable handlers. For the same reason, a movie that
assigns `member.scriptText = …` gets a member with no handlers — the
write is accepted and round-tripped, but nothing is compiled.

Some wrappers use that idiom to inject helper scripts. Such a wrapper
will complete its handoff, but any handler the game later dispatches to
an injected script will not be found.

**`--preload`**, **`--versionStrict`**, **`--noDirectX7`** and the
`--trace*` family are projector concerns with no browser equivalent.

---

## See also

- [Movie Loading Parameters](Movie-Loading-Parameters) — `_runMode` and
  `_moviePath` reserved external params, the declarative alternative
  when you control the embed.
- [Polyfill - Embedding](Polyfill---Embedding) — passing external
  parameters from `<embed>` / `<object>`.
- [Tested Movies](Tested-Movies) — per-title status.
