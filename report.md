# 2026-12-27

- 🔗 spaceword.org 🧩 2026-12-26 🏁 score 2164 ranked 57.4% 148/258 ⏱️ 2:07:55.492864
- 🔗 wordgrid 🧩 #939 🟪 rarity:0.45 ⏱️ 0:02:30.761094
- 🔗 alphaguess.com 🧩 #1252 🥳 32 ⏱️ 0:00:35.341476
- 🔗 dontwordle.com 🧩 #1678 🥳 6 ⏱️ 0:01:13.807199
- 🔗 dictionary.com hurdle 🧩 #1821 🥳 16 ⏱️ 0:02:45.858123
- 🔗 Quordle Classic 🧩 #1798 🥳 score:24 ⏱️ 0:02:58.526206
- 🔗 Octordle Classic 🧩 #1798 🥳 score:66 ⏱️ 0:01:44.071943
- 🔗 Sedecordle Classic 🧩 #1778 🥳 score:38 ⏱️ 0:04:13.838586
- 🔗 squareword.org 🧩 #1791 🥳 8 ⏱️ 0:03:02.692391
- 🔗 cemantle.certitudes.org 🧩 #1728 🥳 84 ⏱️ 0:05:19.716132
- 🔗 cemantix.certitudes.org 🧩 #1761 🥳 18 ⏱️ 0:00:35.089964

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

- (https://regexle.com): on program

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










# [spaceword.org](spaceword.org) 🧩 2026-12-26 🏁 score 2164 ranked 57.4% 148/258 ⏱️ 2:07:55.492864

📜 2 sessions
- tiles: 21/21
- score: 2164 bonus: +64
- rank: 148/258

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ G U V _ _ R _ E   
      _ _ _ S I X M O _ A   
      _ _ _ _ D I M W I T   
      _ A I D E _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #939 🟪 rarity:0.45 ⏱️ 0:02:30.761094

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🦄
🌌 🌌 🦄
Rarity: 0.45 🟪


# [alphaguess.com](alphaguess.com) 🧩 #1252 🥳 32 ⏱️ 0:00:35.341476

🤔 32 attempts
📜 1 sessions

    @       [    0] aa          
    @+24522 [24522] carabin     q8  ? ␅
    @+24522 [24522] carabin     q9  ? after
    @+27555 [27555] chat        q14 ? ␅
    @+27555 [27555] chat        q15 ? after
    @+29069 [29069] chromo      q16 ? ␅
    @+29069 [29069] chromo      q17 ? after
    @+29846 [29846] city        q18 ? ␅
    @+29846 [29846] city        q19 ? after
    @+29912 [29912] clad        q24 ? ␅
    @+29912 [29912] clad        q25 ? after
    @+29937 [29937] cladophyll  q28 ? ␅
    @+29937 [29937] cladophyll  q29 ? after
    @+29946 [29946] claim       q30 ? ␅
    @+29946 [29946] claim       q31 ? it
    @+29946 [29946] claim       done. it
    @+29961 [29961] clairvoyant q26 ? ␅
    @+29961 [29961] clairvoyant q27 ? before
    @+30013 [30013] clan        q22 ? ␅
    @+30013 [30013] clan        q23 ? before
    @+30228 [30228] clavi       q20 ? ␅
    @+30228 [30228] clavi       q21 ? before
    @+30622 [30622] clitorides  q12 ? ␅
    @+30622 [30622] clitorides  q13 ? before
    @+36722 [36722] cos         q10 ? ␅
    @+36722 [36722] cos         q11 ? before
    @+49063 [49063] disturb     q6  ? ␅
    @+49063 [49063] disturb     q7  ? before
    @+98135 [98135] mac         q3  ? after
    @+98135 [98135] mac         q4  ? ␅
    @+98135 [98135] mac         q5  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1678 🥳 6 ⏱️ 0:01:13.807199

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:JEEZE n n n n n remain:6889
    ⬜⬜⬜⬜⬜ tried:YUKKY n n n n n remain:3573
    ⬜⬜⬜⬜⬜ tried:BOFFO n n n n n remain:1555
    ⬜⬜⬜⬜⬜ tried:SILLS n n n n n remain:158
    ⬜⬜⬜⬜⬜ tried:PHPHT n n n n n remain:46
    ⬜⬜🟩⬜⬜ tried:AGAMA n n Y n n remain:1

    Undos used: 2

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1821 🥳 16 ⏱️ 0:02:45.858123

📜 1 sessions
💰 score: 10000

    3/6
    AROSE 🟩⬜⬜🟨🟨
    ASHEN 🟩🟩⬜🟩🟩
    ASPEN 🟩🟩🟩🟩🟩
    3/6
    ASPEN 🟨⬜⬜⬜⬜
    MORAY ⬜🟩🟩🟩🟩
    FORAY 🟩🟩🟩🟩🟩
    5/6
    FORAY ⬜⬜🟨🟨⬜
    TRADE ⬜🟨🟨⬜⬜
    RAILS 🟩🟩🟨⬜⬜
    CLIMB ⬜⬜🟨⬜🟨
    RABBI 🟩🟩🟩🟩🟩
    4/6
    RABBI 🟩🟨⬜⬜⬜
    REALM 🟩🟩🟨🟨⬜
    AGONY 🟨⬜⬜🟨⬜
    RENAL 🟩🟩🟩🟩🟩
    Final 1/2
    ALIAS 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1798 🥳 score:24 ⏱️ 0:02:58.526206

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. TRYST attempts:5 score:5
2. WORSE attempts:8 score:8
3. JUICY attempts:4 score:4
4. CLASS attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1798 🥳 score:66 ⏱️ 0:01:44.071943

📜 1 sessions

Octordle Classic

1. DRAPE attempts:8 score:8
2. WAXEN attempts:12 score:12
3. METER attempts:4 score:4
4. PETAL attempts:7 score:7
5. SWING attempts:11 score:11
6. SNAKE attempts:9 score:9
7. STINT attempts:10 score:10
8. MUSHY attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1778 🥳 score:38 ⏱️ 0:04:13.838586

📜 1 sessions

Sedecordle Classic sedecordle.com

1. STYLE attempts:4 score:0
2. SCOFF attempts:18 score:4
3. CIGAR attempts:6 score:0
4. SCARF attempts:13 score:6
5. TOAST attempts:15 score:1
6. SPLAT attempts:9 score:5
7. SMART attempts:17 score:1
8. FOYER attempts:5 score:7
9. PIXEL attempts:12 score:1
10. SWEAT attempts:8 score:2
11. KNEAD attempts:10 score:1
12. RUMOR attempts:16 score:0
13. TIARA attempts:7 score:0
14. RABBI attempts:14 score:7
15. HYDRO attempts:3 score:0
16. FIZZY attempts:11 score:3

# [squareword.org](squareword.org) 🧩 #1791 🥳 8 ⏱️ 0:03:02.692391

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟨 🟨
    🟨 🟨 🟩 🟨 🟨
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S T A F F
    P O L A R
    A R G U E
    S T A L E
    M E L T S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1728 🥳 84 ⏱️ 0:05:19.716132

🤔 85 attempts
📜 1 sessions
🫧 7 chat sessions
⁉️ 36 chat prompts
🤖 36 dolphin3:latest replies
🔥  4 🥵  9 😎 23 🥶 47 🧊  1

     $1 #85 remind        100.00°C 🥳 1000‰ ~84 used:0  [83]  source:dolphin3
     $2 #33 inform         58.01°C 🔥  998‰ ~12 used:26 [11]  source:dolphin3
     $3 #64 tell           57.11°C 🔥  996‰  ~8 used:13 [7]   source:dolphin3
     $4 #63 warn           54.42°C 🔥  994‰  ~6 used:11 [5]   source:dolphin3
     $5 #30 enlighten      53.28°C 🔥  993‰  ~7 used:12 [6]   source:dolphin3
     $6 #32 educate        50.92°C 🥵  987‰ ~13 used:3  [12]  source:dolphin3
     $7 #53 advise         47.95°C 🥵  982‰  ~9 used:2  [8]   source:dolphin3
     $8 #43 explain        43.09°C 🥵  961‰ ~10 used:2  [9]   source:dolphin3
     $9 #44 teach          42.49°C 🥵  955‰ ~11 used:2  [10]  source:dolphin3
    $10 #75 illustrate     41.08°C 🥵  948‰  ~1 used:0  [0]   source:dolphin3
    $11 #58 notify         40.76°C 🥵  946‰  ~2 used:0  [1]   source:dolphin3
    $15 #68 persuade       37.02°C 😎  899‰ ~14 used:0  [13]  source:dolphin3
    $38 #81 outline        23.64°C 🥶       ~40 used:0  [39]  source:dolphin3
    $85 #35 luminosity     -3.75°C 🧊       ~85 used:0  [84]  source:dolphin3

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1761 🥳 18 ⏱️ 0:00:35.089964

🤔 19 attempts
📜 1 sessions
🫧 2 chat sessions
⁉️ 4 chat prompts
🤖 4 dolphin3:latest replies
🔥 2 🥵 1 😎 6 🥶 4 🧊 5

     $1 #19 apprentissage  100.00°C 🥳 1000‰ ~14 used:0 [13]  source:dolphin3
     $2 #13 enseignement    58.70°C 🔥  995‰  ~2 used:2 [1]   source:dolphin3
     $3 #15 formation       57.21°C 🔥  993‰  ~1 used:1 [0]   source:dolphin3
     $4 #18 éducation       45.94°C 🥵  967‰  ~3 used:0 [2]   source:dolphin3
     $5  #8 étudiant        37.44°C 😎  860‰  ~9 used:2 [8]   source:dolphin3
     $6  #9 diplôme         32.25°C 😎  697‰  ~4 used:1 [3]   source:dolphin3
     $7 #17 recherche       29.34°C 😎  566‰  ~5 used:0 [4]   source:dolphin3
     $8 #11 baccalauréat    27.47°C 😎  466‰  ~6 used:0 [5]   source:dolphin3
     $9 #10 université      26.65°C 😎  397‰  ~7 used:0 [6]   source:dolphin3
    $10 #14 examen          24.20°C 😎  180‰  ~8 used:0 [7]   source:dolphin3
    $11 #16 master          19.98°C 🥶       ~10 used:0 [9]   source:dolphin3
    $12 #12 doctorat        16.27°C 🥶       ~11 used:0 [10]  source:dolphin3
    $13  #1 début            7.67°C 🥶       ~12 used:0 [11]  source:dolphin3
    $15  #5 mélancolie      -7.96°C 🧊       ~15 used:0 [14]  source:dolphin3
