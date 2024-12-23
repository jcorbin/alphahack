# 2026-12-01

- 🔗 wordgrid 🧩 #913 🟪 rarity:0.25 ⏱️ 0:02:59.583803
- 🔗 spaceword.org 🧩 2026-11-30 🏁 score 2168 ranked 42.8% 127/297 ⏱️ 0:33:50.995153
- 🔗 alfagok.diginaut.net 🧩 #759 🥳 34 ⏱️ 0:00:36.525977
- 🔗 alphaguess.com 🧩 #1226 🥳 34 ⏱️ 0:00:41.166882
- 🔗 dontwordle.com 🧩 #1652 🥳 6 ⏱️ 0:01:24.121951
- 🔗 dictionary.com hurdle 🧩 #1795 🥳 18 ⏱️ 0:02:34.270253
- 🔗 cemantix.certitudes.org 🧩 #1735 🥳 254 ⏱️ 0:02:13.725652
- 🔗 Quordle Classic 🧩 #1772 🥳 score:20 ⏱️ 0:01:27.511814
- 🔗 Octordle Classic 🧩 #1772 🥳 score:64 ⏱️ 0:01:57.017014
- 🔗 Sedecordle Classic 🧩 #1752 🥳 score:45 ⏱️ 0:02:43.119869
- 🔗 squareword.org 🧩 #1765 🥳 7 ⏱️ 0:01:38.586161
- 🔗 cemantle.certitudes.org 🧩 #1702 🥳 690 ⏱️ 2:01:23.757861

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


# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #913 🟪 rarity:0.25 ⏱️ 0:02:59.583803

📜 2 sessions
🦄 🦄 🦄
🌌 🌌 🦄
🦄 🌌 🌌
Rarity: 0.25 🟪

# [spaceword.org](spaceword.org) 🧩 2026-11-30 🏁 score 2168 ranked 42.8% 127/297 ⏱️ 0:33:50.995153

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 127/297

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ Z A P _ _ _ _ W _   
      _ _ D A _ _ J _ O _   
      _ F O N D U E _ E _   
      _ _ S _ E M E U S _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   



# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #759 🥳 34 ⏱️ 0:00:36.525977

🤔 34 attempts
📜 1 sessions

    @       [    0] &-teken       
    @+24874 [24874] bad           q6  ? ␅
    @+24874 [24874] bad           q7  ? after
    @+37335 [37335] beschermen    q8  ? ␅
    @+37335 [37335] beschermen    q9  ? after
    @+43024 [43024] bij           q10 ? ␅
    @+43024 [43024] bij           q11 ? after
    @+43782 [43782] bijplaats     q16 ? ␅
    @+43782 [43782] bijplaats     q17 ? after
    @+44161 [44161] bijvrouw      q18 ? ␅
    @+44161 [44161] bijvrouw      q19 ? after
    @+44241 [44241] bijzon        q22 ? ␅
    @+44241 [44241] bijzon        q23 ? after
    @+44242 [44242] bijzonder     q32 ? ␅
    @+44242 [44242] bijzonder     q33 ? it
    @+44242 [44242] bijzonder     done. it
    @+44243 [44243] bijzonderder  q30 ? ␅
    @+44243 [44243] bijzonderder  q31 ? before
    @+44244 [44244] bijzonderders q28 ? ␅
    @+44244 [44244] bijzonderders q29 ? before
    @+44247 [44247] bijzonderheid q26 ? ␅
    @+44247 [44247] bijzonderheid q27 ? before
    @+44253 [44253] bik           q24 ? ␅
    @+44253 [44253] bik           q25 ? before
    @+44324 [44324] biljart       q20 ? ␅
    @+44324 [44324] biljart       q21 ? before
    @+44540 [44540] binnen        q14 ? ␅
    @+44540 [44540] binnen        q15 ? before
    @+46411 [46411] blief         q12 ? ␅
    @+46411 [46411] blief         q13 ? before
    @+49802 [49802] boks          q5  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1226 🥳 34 ⏱️ 0:00:41.166882

🤔 34 attempts
📜 1 sessions

    @        [     0] aa            
    @+98136  [ 98136] mac           q0  ? ␅
    @+98136  [ 98136] mac           q1  ? after
    @+147297 [147297] rho           q2  ? ␅
    @+147297 [147297] rho           q3  ? after
    @+159579 [159579] slug          q6  ? ␅
    @+159579 [159579] slug          q7  ? after
    @+165738 [165738] stipe         q8  ? ␅
    @+165738 [165738] stipe         q9  ? after
    @+168782 [168782] sulfur        q10 ? ␅
    @+168782 [168782] sulfur        q11 ? after
    @+168978 [168978] summer        q16 ? ␅
    @+168978 [168978] summer        q17 ? after
    @+169046 [169046] sun           q18 ? ␅
    @+169046 [169046] sun           q19 ? after
    @+169124 [169124] sunk          q20 ? ␅
    @+169124 [169124] sunk          q21 ? after
    @+169134 [169134] sunless       q26 ? ␅
    @+169134 [169134] sunless       q27 ? after
    @+169136 [169136] sunlessnesses q30 ? ␅
    @+169136 [169136] sunlessnesses q31 ? after
    @+169137 [169137] sunlight      q32 ? ␅
    @+169137 [169137] sunlight      q33 ? it
    @+169137 [169137] sunlight      done. it
    @+169138 [169138] sunlights     q28 ? ␅
    @+169138 [169138] sunlights     q29 ? before
    @+169141 [169141] sunn          q24 ? ␅
    @+169141 [169141] sunn          q25 ? before
    @+169166 [169166] suns          q22 ? ␅
    @+169166 [169166] suns          q23 ? before
    @+169208 [169208] super         q15 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1652 🥳 6 ⏱️ 0:01:24.121951

📜 1 sessions
💰 score: 184

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:LULUS n n n n n remain:4173
    ⬜⬜⬜⬜⬜ tried:JEEZE n n n n n remain:1795
    ⬜⬜⬜⬜⬜ tried:BOFFO n n n n n remain:757
    ⬜⬜⬜⬜⬜ tried:CIVIC n n n n n remain:240
    🟨⬜⬜⬜⬜ tried:ADDAX m n n n n remain:83
    ⬜⬜🟨⬜⬜ tried:GNAWN n n m n n remain:23

    Undos used: 4

      23 words remaining
    x 8 unused letters
    = 184 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1795 🥳 18 ⏱️ 0:02:34.270253

📜 1 sessions
💰 score: 9800

    5/6
    LEARS ⬜🟩⬜⬜⬜
    DEITY ⬜🟩⬜⬜⬜
    BENCH ⬜🟩🟩⬜⬜
    VENOM ⬜🟩🟩🟩⬜
    XENON 🟩🟩🟩🟩🟩
    4/6
    XENON ⬜⬜🟨⬜⬜
    RAINS ⬜🟨⬜🟩⬜
    CLANG ⬜🟩🟩🟩🟨
    GLAND 🟩🟩🟩🟩🟩
    3/6
    GLAND ⬜⬜🟩🟨⬜
    STAIN ⬜🟨🟩🟩🟩
    TRAIN 🟩🟩🟩🟩🟩
    4/6
    TRAIN ⬜🟨🟩⬜⬜
    SCARE ⬜⬜🟩🟩⬜
    HOARD ⬜⬜🟩🟩🟩
    GUARD 🟩🟩🟩🟩🟩
    Final 2/2
    HELLO ⬜🟩🟩🟩🟩
    CELLO 🟩🟩🟩🟩🟩

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1735 🥳 254 ⏱️ 0:02:13.725652

🤔 255 attempts
📜 1 sessions
🫧 10 chat sessions
⁉️ 41 chat prompts
🤖 41 glm-5.3-flash:cloud replies
🔥   2 🥵  14 😎  38 🥶 183 🧊  17

      $1 #255 piège           100.00°C 🥳 1000‰ ~238 used:0  [237]  source:glm
      $2 #252 ruse             43.82°C 🔥  994‰   ~1 used:0  [0]    source:glm
      $3 #247 stratagème       42.91°C 🔥  992‰   ~2 used:1  [1]    source:glm
      $4 #159 tenter           36.22°C 🥵  989‰  ~54 used:19 [53]   source:glm
      $5 #216 tentation        35.79°C 🥵  988‰   ~9 used:5  [8]    source:glm
      $6 #151 risquer          35.25°C 🥵  986‰  ~52 used:12 [51]   source:glm
      $7 #230 leurre           34.43°C 🥵  979‰   ~3 used:1  [2]    source:glm
      $8  #52 périlleux        32.08°C 🥵  963‰  ~53 used:17 [52]   source:glm
      $9 #234 illusion         32.05°C 🥵  962‰   ~4 used:0  [3]    source:glm
     $10  #87 redoutable       32.02°C 🥵  961‰  ~14 used:10 [13]   source:glm
     $11  #39 danger           31.97°C 🥵  960‰  ~12 used:9  [11]   source:glm
     $19 #220 séduction        28.01°C 😎  870‰  ~15 used:0  [14]   source:glm
     $56 #145 précautionneux   20.05°C 🥶        ~60 used:0  [59]   source:glm
    $239   #4 fourchette       -0.04°C 🧊       ~239 used:0  [238]  source:glm

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1772 🥳 score:20 ⏱️ 0:01:27.511814

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. ROACH attempts:4 score:4
2. MAIZE attempts:7 score:7
3. SHAKY attempts:3 score:3
4. MANGA attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1772 🥳 score:64 ⏱️ 0:01:57.017014

📜 1 sessions

Octordle Classic

1. PICKY attempts:3 score:3
2. CEDAR attempts:6 score:6
3. MUDDY attempts:11 score:11
4. AGATE attempts:10 score:10
5. CHARD attempts:7 score:7
6. LUCKY attempts:5 score:5
7. OWING attempts:13 score:13
8. SMITH attempts:9 score:9

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1752 🥳 score:45 ⏱️ 0:02:43.119869

📜 1 sessions

Sedecordle Classic sedecordle.com

1. NURSE attempts:18 score:1
2. BRAID attempts:9 score:8
3. JETTY attempts:13 score:1
4. OUGHT attempts:6 score:3
5. DIRGE attempts:5 score:0
6. SHARP attempts:12 score:5
7. ESTER attempts:2 score:0
8. CINCH attempts:16 score:2
9. TRIAL attempts:4 score:0
10. UTILE attempts:10 score:4
11. FROWN attempts:15 score:1
12. CLOCK attempts:17 score:5
13. PIANO attempts:7 score:0
14. YACHT attempts:11 score:7
15. HASTY attempts:8 score:0
16. SHUCK attempts:14 score:8

# [squareword.org](squareword.org) 🧩 #1765 🥳 7 ⏱️ 0:01:38.586161

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    F A T E D
    E L U D E
    T O N I C
    C H E C K
    H A R T S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1702 🥳 690 ⏱️ 2:01:23.757861

🤔 691 attempts
📜 1 sessions
🫧 38 chat sessions
⁉️ 186 chat prompts
🤖 186 glm-5.3-flash:cloud replies
🔥   1 🥵  40 😎 160 🥶 456 🧊  33

      $1 #691 alleged            100.00°C 🥳 1000‰ ~658 used:0   [657]  source:glm
      $2 #690 allegation          60.42°C 🔥  995‰   ~1 used:0   [0]    source:glm
      $3 #307 extortion           46.69°C 🥵  989‰ ~200 used:135 [199]  source:glm
      $4 #688 charged             45.28°C 🥵  986‰   ~5 used:3   [4]    source:glm
      $5 #536 arrest              45.19°C 🥵  985‰ ~193 used:28  [192]  source:glm
      $6 #546 investigation       44.64°C 🥵  983‰  ~34 used:8   [33]   source:glm
      $7 #567 probe               43.65°C 🥵  981‰  ~17 used:5   [16]   source:glm
      $8 #568 affidavit           43.13°C 🥵  979‰   ~7 used:4   [6]    source:glm
      $9 #535 accomplice          41.64°C 🥵  977‰   ~8 used:4   [7]    source:glm
     $10 #242 improper            41.51°C 🥵  976‰ ~198 used:58  [197]  source:glm
     $11 #237 criminal            41.21°C 🥵  975‰ ~192 used:22  [191]  source:glm
     $43 #248 nefarious           33.42°C 😎  899‰  ~36 used:0   [35]   source:glm
    $203 #335 holdup              21.51°C 🥶       ~205 used:0   [204]  source:glm
    $659  #40 cork                -0.02°C 🧊       ~659 used:0   [658]  source:glm
