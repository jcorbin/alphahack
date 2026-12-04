# 2026-12-05

- 🔗 spaceword.org 🧩 2026-12-04 🏁 score 2165 ranked 39.9% 108/271 ⏱️ 11:14:22.903403
- 🔗 alfagok.diginaut.net 🧩 #763 🥳 40 ⏱️ 0:01:04.168486
- 🔗 alphaguess.com 🧩 #1230 🥳 36 ⏱️ 0:00:46.063863
- 🔗 dontwordle.com 🧩 #1656 🥳 6 ⏱️ 0:01:48.148405
- 🔗 dictionary.com hurdle 🧩 #1799 🥳 16 ⏱️ 0:02:55.716441
- 🔗 Quordle Classic 🧩 #1776 🥳 score:24 ⏱️ 0:01:53.585290
- 🔗 Octordle Classic 🧩 #1776 🥳 score:61 ⏱️ 0:02:35.680641
- 🔗 Sedecordle Classic 🧩 #1756 🥳 score:41 ⏱️ 0:03:08.658751
- 🔗 squareword.org 🧩 #1769 🥳 8 ⏱️ 0:02:28.497683
- 🔗 cemantle.certitudes.org 🧩 #1706 🥳 90 ⏱️ 0:00:24.846950
- 🔗 cemantix.certitudes.org 🧩 #1739 🥳 20 ⏱️ 0:00:15.578772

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



# [spaceword.org](spaceword.org) 🧩 2026-12-04 🏁 score 2165 ranked 39.9% 108/271 ⏱️ 11:14:22.903403

📜 3 sessions
- tiles: 21/21
- score: 2165 bonus: +65
- rank: 108/271

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ M I _ _ _ _ P _   
      _ _ A _ _ _ R _ R _   
      _ _ M I S L I V E _   
      _ _ _ _ O _ O _ Z _   
      _ _ _ Q U I T E _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #763 🥳 40 ⏱️ 0:01:04.168486

🤔 40 attempts
📜 1 sessions

    @        [     0] &-teken  
    @+199623 [199623] lijk     q0  ? ␅
    @+199623 [199623] lijk     q1  ? after
    @+199623 [199623] lijk     q2  ? ␅
    @+199623 [199623] lijk     q3  ? after
    @+199623 [199623] lijk     q4  ? ␅
    @+199623 [199623] lijk     q5  ? after
    @+299310 [299310] schro    q6  ? ␅
    @+299310 [299310] schro    q7  ? after
    @+324237 [324237] subsidie q10 ? ␅
    @+324237 [324237] subsidie q11 ? after
    @+329815 [329815] tel      q14 ? ␅
    @+329815 [329815] tel      q15 ? after
    @+331104 [331104] tepel    q18 ? ␅
    @+331104 [331104] tepel    q19 ? after
    @+331124 [331124] ter      q24 ? ␅
    @+331124 [331124] ter      q25 ? after
    @+331238 [331238] tering   q26 ? ␅
    @+331238 [331238] tering   q27 ? after
    @+331258 [331258] terloops q36 ? ␅
    @+331258 [331258] terloops q37 ? after
    @+331263 [331263] term     q38 ? ␅
    @+331263 [331263] term     q39 ? it
    @+331263 [331263] term     done. it
    @+331273 [331273] termijn  q28 ? ␅
    @+331273 [331273] termijn  q29 ? before
    @+331373 [331373] terp     q22 ? ␅
    @+331373 [331373] terp     q23 ? before
    @+331656 [331656] terug    q20 ? ␅
    @+331656 [331656] terug    q21 ? before
    @+332395 [332395] test     q17 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1230 🥳 36 ⏱️ 0:00:46.063863

🤔 36 attempts
📜 1 sessions

    @       [    0] aa        
    @+49063 [49063] disturb   q6  ? ␅
    @+49063 [49063] disturb   q7  ? after
    @+73594 [73594] guide     q8  ? ␅
    @+73594 [73594] guide     q9  ? after
    @+79532 [79532] hos       q12 ? ␅
    @+79532 [79532] hos       q13 ? after
    @+79725 [79725] house     q20 ? ␅
    @+79725 [79725] house     q21 ? after
    @+79865 [79865] how       q22 ? ␅
    @+79865 [79865] how       q23 ? after
    @+79874 [79874] howe      q30 ? ␅
    @+79874 [79874] howe      q31 ? after
    @+79876 [79876] however   q34 ? ␅
    @+79876 [79876] however   q35 ? it
    @+79876 [79876] however   done. it
    @+79877 [79877] howf      q32 ? ␅
    @+79877 [79877] howf      q33 ? before
    @+79883 [79883] howk      q28 ? ␅
    @+79883 [79883] howk      q29 ? before
    @+79898 [79898] hoy       q26 ? ␅
    @+79898 [79898] hoy       q27 ? before
    @+79943 [79943] huckster  q24 ? ␅
    @+79943 [79943] huckster  q25 ? before
    @+80028 [80028] hum       q18 ? ␅
    @+80028 [80028] hum       q19 ? before
    @+80827 [80827] hyper     q16 ? ␅
    @+80827 [80827] hyper     q17 ? before
    @+82504 [82504] immunogen q14 ? ␅
    @+82504 [82504] immunogen q15 ? before
    @+85487 [85487] ins       q11 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1656 🥳 6 ⏱️ 0:01:48.148405

📜 1 sessions
💰 score: 6

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:TAZZA n n n n n remain:5598
    ⬜⬜⬜⬜⬜ tried:CIVIC n n n n n remain:2976
    ⬜⬜⬜⬜⬜ tried:WUSHU n n n n n remain:688
    ⬜⬜⬜⬜⬜ tried:PYGMY n n n n n remain:185
    ⬜🟨⬜⬜⬜ tried:BOFFO n m n n n remain:23
    🟨⬜🟨🟨⬜ tried:DROLL m n m m n remain:1

    Undos used: 2

      1 words remaining
    x 6 unused letters
    = 6 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1799 🥳 16 ⏱️ 0:02:55.716441

📜 1 sessions
💰 score: 10000

    4/6
    SETAL ⬜🟨⬜⬜⬜
    DINER ⬜🟨🟨🟨⬜
    KOINE 🟩⬜🟩🟨🟩
    KNIFE 🟩🟩🟩🟩🟩
    3/6
    KNIFE ⬜🟨⬜⬜🟨
    NERTS 🟨🟩⬜⬜🟨
    SEDAN 🟩🟩🟩🟩🟩
    3/6
    SEDAN ⬜⬜⬜⬜⬜
    TORIC ⬜🟨🟨🟩⬜
    BROIL 🟩🟩🟩🟩🟩
    4/6
    BROIL ⬜⬜⬜⬜⬜
    DATES ⬜🟩🟨⬜⬜
    TANGY 🟩🟩⬜⬜🟩
    TACKY 🟩🟩🟩🟩🟩
    Final 2/2
    AJUGA 🟩⬜⬜🟨🟨
    ALGAL 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1776 🥳 score:24 ⏱️ 0:01:53.585290

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. JOKER attempts:9 score:9
2. BROKE attempts:8 score:8
3. POINT attempts:4 score:4
4. COPSE attempts:3 score:3

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1776 🥳 score:61 ⏱️ 0:02:35.680641

📜 1 sessions

Octordle Classic

1. LOVER attempts:7 score:7
2. HATCH attempts:13 score:13
3. EXCEL attempts:8 score:8
4. VILLA attempts:6 score:6
5. SLEPT attempts:9 score:9
6. ASHEN attempts:10 score:10
7. MEALY attempts:3 score:3
8. VOICE attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1756 🥳 score:41 ⏱️ 0:03:08.658751

📜 1 sessions

Sedecordle Classic sedecordle.com

1. PURSE attempts:3 score:0
2. KNOCK attempts:18 score:3
3. IONIC attempts:12 score:1
4. SMOCK attempts:10 score:2
5. PEACH attempts:15 score:1
6. DITCH attempts:8 score:5
7. PROOF attempts:14 score:1
8. YOUNG attempts:6 score:4
9. DOLLY attempts:19 score:1
10. CHEST attempts:7 score:9
11. SCALD attempts:17 score:1
12. ETUDE attempts:9 score:7
13. BEGIN attempts:13 score:1
14. FORTE attempts:16 score:3
15. KEBAB attempts:11 score:1
16. SINEW attempts:5 score:1

# [squareword.org](squareword.org) 🧩 #1769 🥳 8 ⏱️ 0:02:28.497683

📜 2 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟩 🟨
    🟨 🟨 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    O F T E N
    C L O V E
    T A K E R
    E M E N D
    T E N T S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1706 🥳 90 ⏱️ 0:00:24.846950

🤔 91 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 9 chat prompts
🤖 9 glm-5.3-flash:cloud replies
🔥  1 🥵  8 😎 27 🥶 52 🧊  2

     $1 #91 toilet       100.00°C 🥳 1000‰ ~89 used:0 [88]  source:glm
     $2 #83 bathroom      68.15°C 🔥  998‰  ~1 used:2 [0]   source:glm
     $3 #71 shower        50.52°C 🥵  987‰  ~9 used:3 [8]   source:glm
     $4 #77 washbasin     50.45°C 🥵  986‰  ~2 used:1 [1]   source:glm
     $5 #46 faucet        50.31°C 🥵  985‰  ~8 used:2 [7]   source:glm
     $6 #79 bathtub       49.00°C 🥵  980‰  ~3 used:0 [2]   source:glm
     $7 #58 bath          45.52°C 🥵  971‰  ~4 used:0 [3]   source:glm
     $8 #82 towel         41.33°C 🥵  948‰  ~5 used:0 [4]   source:glm
     $9 #60 drain         40.95°C 🥵  943‰  ~6 used:0 [5]   source:glm
    $10 #68 plumbing      39.03°C 🥵  915‰  ~7 used:0 [6]   source:glm
    $11 #87 hygiene       37.40°C 😎  883‰ ~10 used:0 [9]   source:glm
    $12 #62 hose          37.26°C 😎  879‰ ~11 used:0 [10]  source:glm
    $37 #41 cup           26.85°C 🥶       ~32 used:0 [31]  source:glm
    $90 #17 delicate      -0.09°C 🧊       ~90 used:0 [89]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1739 🥳 20 ⏱️ 0:00:15.578772

🤔 21 attempts
📜 1 sessions
🫧 2 chat sessions
⁉️ 5 chat prompts
🤖 5 glm-5.3-flash:cloud replies
🥵  1 😎  2 🥶 14 🧊  3

     $1 #21 blessure      100.00°C 🥳 1000‰ ~18 used:0 [17]  source:glm
     $2 #16 fracture       40.50°C 🥵  953‰  ~1 used:2 [0]   source:glm
     $3 #20 attelle        32.85°C 😎  817‰  ~2 used:0 [1]   source:glm
     $4 #17 cassure        25.63°C 😎  165‰  ~3 used:0 [2]   source:glm
     $5 #14 os             23.00°C 🥶        ~4 used:0 [3]   source:glm
     $6  #3 chien          20.70°C 🥶        ~5 used:1 [4]   source:glm
     $7 #18 plâtre         16.62°C 🥶        ~6 used:0 [5]   source:glm
     $8 #13 laisse         15.90°C 🥶        ~7 used:0 [6]   source:glm
     $9 #19 radiographie   12.09°C 🥶        ~8 used:0 [7]   source:glm
    $10 #12 chiot          11.31°C 🥶        ~9 used:0 [8]   source:glm
    $11  #8 nuage           9.75°C 🥶       ~10 used:0 [9]   source:glm
    $12 #11 aboyer          8.63°C 🥶       ~11 used:0 [10]  source:glm
    $13 #15 calcium         8.41°C 🥶       ~12 used:0 [11]  source:glm
    $19  #4 croissant      -0.16°C 🧊       ~19 used:0 [18]  source:glm
