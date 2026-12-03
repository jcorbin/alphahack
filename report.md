# 2026-12-04

- 🔗 spaceword.org 🧩 2026-12-03 🏁 score 2168 ranked 44.1% 124/281 ⏱️ 0:28:59.826502
- 🔗 wordgrid 🧩 #916 🌌 rarity:0.09 ⏱️ 0:02:55.073703
- 🔗 alfagok.diginaut.net 🧩 #762 🥳 44 ⏱️ 0:01:01.073041
- 🔗 alphaguess.com 🧩 #1229 🥳 40 ⏱️ 0:00:52.084544
- 🔗 dontwordle.com 🧩 #1655 🥳 6 ⏱️ 0:01:10.387476
- 🔗 dictionary.com hurdle 🧩 #1798 🥳 15 ⏱️ 0:02:23.690599
- 🔗 cemantix.certitudes.org 🧩 #1738 🥳 169 ⏱️ 0:01:18.094762
- 🔗 Quordle Classic 🧩 #1775 🥳 score:24 ⏱️ 0:03:47.584619
- 🔗 Octordle Classic 🧩 #1775 🥳 score:53 ⏱️ 0:03:46.965671
- 🔗 cemantle.certitudes.org 🧩 #1705 🥳 439 ⏱️ 0:05:13.859232
- 🔗 Sedecordle Classic 🧩 #1755 🥳 score:37 ⏱️ 0:04:00.563880
- 🔗 squareword.org 🧩 #1768 🥳 8 ⏱️ 0:03:46.746223

## WIP

- new puzzle: https://fubargames.se/squardle/

- hurdle: add novel words to wordlist

- meta:
  - reprise SolverHarness around `do_sol_*`, re-use them under `do_solve`

- ui:
  - Handle -- stabilizing core over Listing
  - Shell -- minimizing over Handle
- meta: rework command model over Shell
- finish `StoredLog.load` decomposition

## TODO

- semantic:
  - allow "stop after next prompt done" interrupt
  - factor out executive multi-strategy full-auto loop around the current
    best/recent "broad" strategy
  - add a "spike"/"depth" strategy that just tried to chase top-N
  - add model attribution to progress table
  - add used/explored/exploited/attempted counts to prog table
  - ... use such count to get better coverage over hot words
  - ... may replace `~N` scoring

- [regexle](https://regexle.com): on program

- dontword:
  - upstream site seems to be glitchy wrt generating result copy on mobile
  - workaround by synthesizing?
  - workaround by storing complete-but-unverified anyhow?

- hurdle: report wasn't right out of #1373 -- was missing first few rounds

- square: finish questioning work

- reuse input injection mechanism from store
  - wherever the current input injection usage is
  - and also to allow more seamless meta log continue ...

- meta:
  - alfagok lines not getting collected
    ```
    pick 4754d78e # alfagok.diginaut.net day #345
    ```
  - `day` command needs to be able to progress even without all solvers done
  - `day` pruning should be more agro
  - better logic circa end of day early play, e.g. doing a CET timezone puzzle
    close late in the "prior" day local (EST) time; similarly, early play of
    next-day spaceword should work gracefully
  - support other intervals like weekly/monthly for spaceword
  - review should progress main branch too

- StoredLog:
  - log compression can sometimes get corrupted; spaceword in particular tends
    to provoke this bug
  - log event generation and pattern matching are currently too disjointed
    - currently the event matching is all collected under a `load` method override:
      ```python
      class Whatever(StoredLog):
        @override
        def load(self, ui: PromptUI, lines: Iterable[str]):
          for t, rest in super().load(ui, lines):
            orig_rest = rest
            with ui.exc_print(lambda: f'while loading {orig_rest!r}'):

              m = re.match(r'''(?x)
                bob \s+ ( .+ )
                $''', rest)
              if m:
                  wat = m[1]
                  self.apply_bla(wat)
                  continue

              yield t, rest

      ```
      * not all subclasses provide the exception printing facility...
      * many similar `if-match-continue` leg under the loop-with
      * ideally state re-application is a cleanly nominated method like `self.applay_bla`
    - so then event generation usually looks like:
      ```python
      class Whatever(StoredLog):
        def do_bla(self, ui: PromptUI):
          wat = 'lob law'
          ui.log(f'bob {wat}')
          self.apply_bla(wat)

        def apply_bla(self, wat: str):
          self.wat.append(wat)

        def __init__(self):
          self.wat: list[str] = []
      ```
      * this again is in an ideal, in practice logging is frequently intermixed
        with state mutation; i.e. the `apply_` and `do_` methods are fused
      * note also there is the matter of state (re-)initialization to keep in
        mind as well; every part must have a declaration under `__init__`
    - so a first seam to start pulling at here would be to unify event
      generation and matching with some kinda decorator like:
      ```python
      class Whatever(StoredLog):
        @StateEvent(
          lambda wat: f'bob {wat}',
          r'''(?x)
            bob \s+ ( .+ )
            $''',
        )
        def apply_bla(self, wat: str):
          self.wat.append(wat)
      ```
  - would be nice if logs could contain multiple concurrent sessions
    - each session would need an identifier
    - each session would then name its parent(s)
    - at least for bakcwards compat, we need to support reading sid-less logs
      - so each log entry's sid needs to default to last-seen
      - and each session needs to get a default sid generated
      - for default parentage, we'll just go with last-wins semantics
    - but going forward the log format becomes `S<id> T<t> ...`
      - or is that `T[sid.]t ...` ; i.e. session id is just an extra dimension
        of time... oh I like that...
    - so replay needs to support a frontier of concurrent sessions
    - and load should at least collect extant sibling IDs
    - so a merge would look like:
      1. prior log contains concurrent sessions A and B
      2. start new session C parented to A
      3. its load logic sees extant B
         * loads B's state
         * reconciles, logging catch-up state mutations
         * ending in reconciliation done log entry
      4. load logic no longer recognizes B as extant
         * ... until/unless novel log entries are seen from it

- expired prompt could be better:
  ```
  🔺 -> <ui.Prompt object at 0x754fdf9f6190>
  🔺 <ui.Prompt object at 0x754fdf9f6190>[f]inalize, [a]rchive, [r]emove, or [c]ontinue? rem
  🔺 'rem' -> StoredLog.expired_do_remove
  ```
  - `rm` alias
  - dynamically generated suggestion prompt, or at least one that's correct ( as "r" is ambiguously actually )

- ui: [disabled] thrash detection works too well
  - triggers on semantic's extract-next-token tight loop
  - best way to reliably fix it is to capture per-round output, and only count
    thrash if output is looping

- long lines like these are hard to read; a line-breaking pretty formatter
  would be nice:
  ```
  🔺 -> functools.partial(<function Search.do_round.<locals>.wrap at 0x7f8ef4e0f100>, st=<wordlish.Question object at 0x7f8ef4e52e90>)
  🔺 functools.partial(<function Search.do_round.<locals>.wrap at 0x7f8ef4e0f100>, st=<wordlish.Question object at 0x7f8ef4e52e90>)#1 ____S ~E -ANT  📋 "elder" ? _L__S ~ ESD
  ```

- semantic: final stats seems lightly off ; where's the party?
  ```
  Fin   $1 #234 compromise         100.00°C 🥳 1000‰
      🥳   0
      😱   0
      🔥   5
      🥵   6
      😎  37
      🥶 183
      🧊   2
  ```

- replay last paste to ease dev sometimes

- space: can loose the wordlist plot:
  ```
  *** Running solver space
  🔺 <spaceword.SpaceWord object at 0x71b358e51350> -> <SELF>
  🔺 <spaceword.SpaceWord object at 0x71b358e51350>
  ! expired puzzle log started 2025-09-13T15:10:26UTC, but next puzzle expected at 2025-09-14T00:00:00EDT
  🔺 -> <ui.Prompt object at 0x71b358e5a040>
  🔺 <ui.Prompt object at 0x71b358e5a040>[f]inalize, [a]rchive, [r]emove, or [c]ontinue? rem
  🔺 'rem' -> StoredLog.expired_do_remove

  // removed spaceword.log
  🔺 -> <spaceword.SpaceWord object at 0x71b358e51350>
  🔺 <spaceword.SpaceWord object at 0x71b358e51350> -> <SELF>
  🔺 <spaceword.SpaceWord object at 0x71b358e51350> -> StoredLog.handle
  🔺 StoredLog.handle
  🔺 StoredLog.run
  📜 spaceword.log with 0 prior sessions over 0:00:00
  🔺 -> SpaceWord.startup
  🔺 SpaceWord.startup📜 /usr/share/dict/words ?
  ```

- space higher level automation:
  ```
  {set capn = 750}

  /sea -cap {capn}
  {expect done}
  show done
  show {highest score index ; why isn't this just 1}
  ret
  {:loop}
  /sea -cap {2*capn}
  {expect done ; if not, retry up to 2 times? ; else just continue with earlier result}
  show done
  show {highest score index ; why isn't this just 1}
  ret
  {:continue}

  {present to user for entry}
  {expect score ; are we good enough yet? -- e.g. stop daily at 2173}
  {set capn *= 2}

  /sea -clear -cap {capn}
  {expect done ; if not, retry up to 4 times? does cap grow with retry #?}
  show done
  show {highest score index ; why isn't this just 1}
  ret
  {:loop}
  /sea -cap {capn}
  {expect done ; if not, retry up to 2 times? ; else just continue with earlier result}
  show done
  show {highest score index ; why isn't this just 1}
  ret
  {:continue}

  {present to user for entry}
  {expect score ; are we good enough yet? -- e.g. stop daily at 2173}
  # ...

  # TODO how about a deadline? in terms of state rounds and/or time?

  ```










# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #892 🟪 rarity:0.32 ⏱️ 0:03:10.891631

📜 2 sessions
🌌 🦄 🦄
🌌 🌌 🌌
🦄 🌌 🌌
Rarity: 0.32 🟪

# [spaceword.org](spaceword.org) 🧩 2026-11-09 🏁 score 2168 ranked 49.8% 148/297 ⏱️ 0:22:41.164996

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 148/297

      _ _ _ _ _ _ _ _ _ _
      _ _ _ _ _ _ _ _ _ _
      _ _ _ _ _ _ _ _ _ _
      _ G _ _ _ _ K _ L _
      _ O _ C A S A V A _
      _ A _ A _ _ S I G _
      _ D A W E N _ A _ _
      _ _ _ _ _ _ _ _ _ _
      _ _ _ _ _ _ _ _ _ _
      _ _ _ _ _ _ _ _ _ _






















# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-11-29 🤔 rarity:nan ⏱️ 0:03:38.852176

📜 3 sessions
🌌 🦄 🦄
🦄 🦄 🦄
🦄 🦄 🦄




# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-12-02 🤔 rarity:nan ⏱️ 0:03:46.483687

📜 1 sessions
🌌 🦄 🌌
🌌 🌌 🌌
🌌 🦄 🌌


# [spaceword.org](spaceword.org) 🧩 2026-12-03 🏁 score 2168 ranked 44.1% 124/281 ⏱️ 0:28:59.826502

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 124/281

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ J A Y _ _ _   
      _ _ _ F A G _ _ _ _   
      _ _ _ _ W I S _ _ _   
      _ _ _ _ _ O E _ _ _   
      _ _ _ _ _ S I _ _ _   
      _ _ _ _ _ _ Z _ _ _   
      _ _ _ _ R O E _ _ _   
      _ _ _ S E E S _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #916 🌌 rarity:0.09 ⏱️ 0:02:55.073703

📜 4 sessions
🌌 🦄 🌌
🌌 🌌 🌌
🦄 🦄 🦄
Rarity: 0.09 🌌


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #762 🥳 44 ⏱️ 0:01:01.073041

🤔 44 attempts
📜 1 sessions

    @        [     0] &-teken               
    @+199623 [199623] lijk                  q0  ? ␅
    @+199623 [199623] lijk                  q1  ? after
    @+199623 [199623] lijk                  q2  ? ␅
    @+199623 [199623] lijk                  q3  ? after
    @+199623 [199623] lijk                  q4  ? ␅
    @+199623 [199623] lijk                  q5  ? after
    @+299310 [299310] schro                 q6  ? ␅
    @+299310 [299310] schro                 q7  ? after
    @+349281 [349281] vakantie              q8  ? ␅
    @+349281 [349281] vakantie              q9  ? after
    @+374015 [374015] vrij                  q10 ? ␅
    @+374015 [374015] vrij                  q11 ? la
    @+374015 [374015] vrij                  q12 ? ␅
    @+374015 [374015] vrij                  q13 ? after
    @+374358 [374358] vrijmacht             q24 ? ␅
    @+374358 [374358] vrijmacht             q25 ? after
    @+374420 [374420] vrijst                q28 ? ␅
    @+374420 [374420] vrijst                q29 ? after
    @+374460 [374460] vrijt                 q30 ? ␅
    @+374460 [374460] vrijt                 q31 ? after
    @+374477 [374477] vrijwaar              q32 ? ␅
    @+374477 [374477] vrijwaar              q33 ? after
    @+374482 [374482] vrijwaring            q34 ? ␅
    @+374482 [374482] vrijwaring            q35 ? after
    @+374487 [374487] vrijwaringsclausules  q38 ? ␅
    @+374487 [374487] vrijwaringsclausules  q39 ? after
    @+374490 [374490] vrijwaringsverklaring q40 ? ␅
    @+374490 [374490] vrijwaringsverklaring q41 ? after
    @+374491 [374491] vrijwel               q43 ? it
    @+374491 [374491] vrijwel               done. it

# [alphaguess.com](alphaguess.com) 🧩 #1229 🥳 40 ⏱️ 0:00:52.084544

🤔 40 attempts
📜 1 sessions

    @       [    0] aa            
    @+24522 [24522] carabin       q6  ? ␅
    @+24522 [24522] carabin       q7  ? after
    @+24522 [24522] carabin       q8  ? ␅
    @+24522 [24522] carabin       q9  ? after
    @+30622 [30622] clitorides    q12 ? ␅
    @+30622 [30622] clitorides    q13 ? after
    @+32129 [32129] col           q16 ? ␅
    @+32129 [32129] col           q17 ? after
    @+32887 [32887] coming        q18 ? ␅
    @+32887 [32887] coming        q19 ? after
    @+32899 [32899] comm          q22 ? ␅
    @+32899 [32899] comm          q23 ? after
    @+32901 [32901] command       q32 ? ␅
    @+32901 [32901] command       q33 ? after
    @+32906 [32906] commandeer    q36 ? ␅
    @+32906 [32906] commandeer    q37 ? after
    @+32910 [32910] commander     q38 ? ␅
    @+32910 [32910] commander     q39 ? it
    @+32910 [32910] commander     done. it
    @+32917 [32917] commandingly  q34 ? ␅
    @+32917 [32917] commandingly  q35 ? before
    @+32932 [32932] commemorative q30 ? ␅
    @+32932 [32932] commemorative q31 ? before
    @+32971 [32971] comment       q28 ? ␅
    @+32971 [32971] comment       q29 ? before
    @+33057 [33057] commit        q24 ? ␅
    @+33057 [33057] commit        q25 ? lb
    @+33057 [33057] commit        q26 ? ␅
    @+33057 [33057] commit        q27 ? before
    @+33231 [33231] comp          q21 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1655 🥳 6 ⏱️ 0:01:10.387476

📜 1 sessions
💰 score: 72

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:YOBBY n n n n n remain:6682
    ⬜⬜⬜⬜⬜ tried:GAMMA n n n n n remain:2428
    ⬜⬜⬜⬜⬜ tried:SHUSH n n n n n remain:567
    ⬜⬜⬜⬜⬜ tried:CIVIC n n n n n remain:121
    ⬜🟩⬜🟩⬜ tried:DEKED n Y n Y n remain:19
    ⬜🟩⬜🟩⬜ tried:TENET n Y n Y n remain:8

    Undos used: 2

      8 words remaining
    x 9 unused letters
    = 72 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1798 🥳 15 ⏱️ 0:02:23.690599

📜 1 sessions
💰 score: 10100

    4/6
    TARES 🟨🟨⬜⬜⬜
    OCTAL ⬜⬜🟨🟨⬜
    GIANT ⬜🟨🟩⬜🟩
    AWAIT 🟩🟩🟩🟩🟩
    3/6
    AWAIT 🟨⬜⬜🟨⬜
    RAILS ⬜🟩🟩⬜⬜
    HAIKU 🟩🟩🟩🟩🟩
    3/6
    HAIKU ⬜⬜⬜🟩⬜
    JERKY ⬜🟩⬜🟩🟩
    PESKY 🟩🟩🟩🟩🟩
    4/6
    PESKY ⬜⬜⬜⬜⬜
    CURIO 🟩⬜🟨⬜🟨
    CROWD 🟩🟨🟩⬜🟩
    CHORD 🟩🟩🟩🟩🟩
    Final 1/2
    ????? 🟩🟩🟩🟩🟩

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1738 🥳 169 ⏱️ 0:01:18.094762

🤔 170 attempts
📜 1 sessions
🫧 6 chat sessions
⁉️ 22 chat prompts
🤖 22 glm-5.3-flash:cloud replies
🔥  1 🥵 10 😎 49 🥶 81 🧊 28

      $1 #170 accueil          100.00°C 🥳 1000‰ ~142 used:0  [141]  source:glm
      $2  #54 agenda            39.14°C 🔥  990‰   ~9 used:22 [8]    source:glm
      $3  #47 réservation       37.18°C 🥵  982‰  ~59 used:11 [58]   source:glm
      $4  #43 horaire           35.07°C 🥵  973‰  ~10 used:5  [9]    source:glm
      $5  #78 inscription       34.12°C 🥵  970‰   ~4 used:2  [3]    source:glm
      $6 #116 télécharger       32.09°C 🥵  954‰   ~5 used:2  [4]    source:glm
      $7 #102 préinscrire       30.87°C 🥵  940‰   ~6 used:2  [5]    source:glm
      $8  #27 menu              30.72°C 🥵  939‰   ~7 used:2  [6]    source:glm
      $9 #164 ouverture         30.11°C 🥵  929‰   ~1 used:1  [0]    source:glm
     $10  #96 formulaire        29.95°C 🥵  925‰   ~8 used:2  [7]    source:glm
     $11 #160 information       29.45°C 🥵  914‰   ~2 used:0  [1]    source:glm
     $13  #90 atelier           28.15°C 😎  896‰  ~11 used:0  [10]   source:glm
     $61  #89 affiliation       15.52°C 🥶        ~58 used:0  [57]   source:glm
    $143 #115 postulation       -0.34°C 🧊       ~143 used:0  [142]  source:glm

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1775 🥳 score:24 ⏱️ 0:03:47.584619

📜 2 sessions

Quordle Classic m-w.com/games/quordle/

1. SWOOP attempts:7 score:7
2. TEMPO attempts:5 score:5
3. LEVEL attempts:9 score:9
4. CHORE attempts:3 score:3

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1775 🥳 score:53 ⏱️ 0:03:46.965671

📜 1 sessions

Octordle Classic

1. GIRLY attempts:3 score:3
2. AWOKE attempts:6 score:6
3. STONE attempts:11 score:11
4. QUIRK attempts:5 score:5
5. RURAL attempts:4 score:4
6. OXIDE attempts:7 score:7
7. UPPER attempts:8 score:8
8. BLIND attempts:9 score:9

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1705 🥳 439 ⏱️ 0:05:13.859232

🤔 440 attempts
📜 1 sessions
🫧 24 chat sessions
⁉️ 112 chat prompts
🤖 19 gemma4:e2b replies
🤖 93 glm-5.3-flash:cloud replies
🔥   1 🥵  14 😎  74 🥶 327 🧊  23

      $1 #440 adverse              100.00°C 🥳 1000‰ ~417 used:0  [416]  source:gemma4
      $2 #424 impact                45.85°C 🔥  994‰   ~1 used:7  [0]    source:gemma4
      $3 #201 iii                   43.82°C 🥵  981‰  ~89 used:92 [88]   source:glm   
      $4 #289 neutropenia           43.24°C 🥵  973‰  ~87 used:38 [86]   source:glm   
      $5 #182 hyperkalemia          43.20°C 🥵  971‰  ~86 used:31 [85]   source:glm   
      $6 #316 thrombocytopenia      43.07°C 🥵  970‰  ~64 used:11 [63]   source:glm   
      $7 #280 pancytopenia          42.16°C 🥵  969‰  ~65 used:11 [64]   source:glm   
      $8 #373 lymphopenia           42.06°C 🥵  968‰  ~66 used:11 [65]   source:glm   
      $9 #379 hypocalcemia          41.33°C 🥵  958‰  ~67 used:11 [66]   source:glm   
     $10 #407 severe                39.71°C 🥵  943‰   ~4 used:5  [3]    source:gemma4
     $11 #423 deterioration         39.50°C 🥵  941‰   ~2 used:1  [1]    source:gemma4
     $17 #248 asystole              36.68°C 😎  895‰  ~72 used:2  [71]   source:glm   
     $91 #145 myocardial            26.14°C 🥶        ~97 used:0  [96]   source:glm   
    $418 #166 episode               -0.03°C 🧊       ~418 used:0  [417]  source:glm   

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1755 🥳 score:37 ⏱️ 0:04:00.563880

📜 1 sessions

Sedecordle Classic sedecordle.com

1. ARBOR attempts:14 score:1
2. CHALK attempts:5 score:4
3. LABEL attempts:12 score:1
4. UNMET attempts:9 score:2
5. SWIRL attempts:6 score:0
6. CLEFT attempts:15 score:6
7. COULD attempts:4 score:0
8. SHEER attempts:17 score:4
9. REIGN attempts:7 score:0
10. COYLY attempts:16 score:7
11. SOUND attempts:3 score:0
12. ZESTY attempts:17 score:3
13. ROGUE attempts:8 score:0
14. BRINK attempts:13 score:8
15. SWASH attempts:10 score:1
16. SCRUB attempts:11 score:0

# [squareword.org](squareword.org) 🧩 #1768 🥳 8 ⏱️ 0:03:46.746223

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟩 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟩 🟨
    🟨 🟨 🟨 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S L O S H
    T I T H E
    U T T E R
    F R E E D
    F E R N S
