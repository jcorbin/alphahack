# 2026-12-21

- 🔗 spaceword.org 🧩 2026-12-20 🏁 score 2168 ranked 44.4% 111/250 ⏱️ 1:11:13.388955
- 🔗 wordgrid 🧩 #933 🟪 rarity:0.3 ⏱️ 0:03:07.604952
- 🔗 alfagok.diginaut.net 🧩 #779 🥳 32 ⏱️ 0:00:44.788124
- 🔗 alphaguess.com 🧩 #1246 🥳 32 ⏱️ 0:00:41.082622
- 🔗 dontwordle.com 🧩 #1672 😳 6 ⏱️ 0:01:26.536357
- 🔗 dictionary.com hurdle 🧩 #1815 😦 16 ⏱️ 0:02:27.216158
- 🔗 Quordle Classic 🧩 #1792 🥳 score:18 ⏱️ 0:01:17.821393
- 🔗 Octordle Classic 🧩 #1792 🥳 score:60 ⏱️ 0:01:50.710667
- 🔗 Sedecordle Classic 🧩 #1772 🥳 score:39 ⏱️ 0:03:16.368878
- 🔗 squareword.org 🧩 #1785 🥳 8 ⏱️ 0:02:12.940620
- 🔗 cemantix.certitudes.org 🧩 #1755 🥳 92 ⏱️ 0:03:22.699555
- 🔗 cemantle.certitudes.org 🧩 #1722 🥳 85 ⏱️ 0:02:21.626439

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




# [spaceword.org](spaceword.org) 🧩 2026-12-20 🏁 score 2168 ranked 44.4% 111/250 ⏱️ 1:11:13.388955

📜 5 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 111/250

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ Z _ _ F A _   
      _ K _ H I _ _ E N _   
      _ E _ U N I Q U E _   
      _ F L E E T _ D _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #933 🟪 rarity:0.3 ⏱️ 0:03:07.604952

📜 3 sessions
🌌 🌌 🌌
🦄 🦄 🦄
🌌 🌌 🌌
Rarity: 0.3 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #779 🥳 32 ⏱️ 0:00:44.788124

🤔 32 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+49801  [ 49801] boks       q8  ? ␅
    @+49801  [ 49801] boks       q9  ? after
    @+74697  [ 74697] dc         q10 ? ␅
    @+74697  [ 74697] dc         q11 ? after
    @+77669  [ 77669] der        q16 ? ␅
    @+77669  [ 77669] der        q17 ? after
    @+77766  [ 77766] dereguleer q26 ? ␅
    @+77766  [ 77766] dereguleer q27 ? after
    @+77818  [ 77818] derogerend q28 ? ␅
    @+77818  [ 77818] derogerend q29 ? after
    @+77843  [ 77843] dertig     q30 ? ␅
    @+77843  [ 77843] dertig     q31 ? it
    @+77843  [ 77843] dertig     done. it
    @+77870  [ 77870] des        q24 ? ␅
    @+77870  [ 77870] des        q25 ? before
    @+78411  [ 78411] detentie   q20 ? ␅
    @+78411  [ 78411] detentie   q21 ? before
    @+79170  [ 79170] dicht      q18 ? ␅
    @+79170  [ 79170] dicht      q19 ? before
    @+80828  [ 80828] dijk       q14 ? ␅
    @+80828  [ 80828] dijk       q15 ? before
    @+87154  [ 87154] draag      q12 ? ␅
    @+87154  [ 87154] draag      q13 ? before
    @+99670  [ 99670] ex         q6  ? ␅
    @+99670  [ 99670] ex         q7  ? before
    @+199619 [199619] lijk       q1  ? after
    @+199619 [199619] lijk       q2  ? ␅
    @+199619 [199619] lijk       q3  ? after
    @+199619 [199619] lijk       q4  ? ␅
    @+199619 [199619] lijk       q5  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1246 🥳 32 ⏱️ 0:00:41.082622

🤔 32 attempts
📜 1 sessions

    @        [     0] aa      
    @+98135  [ 98135] mac     q0  ? ␅
    @+98135  [ 98135] mac     q1  ? after
    @+98135  [ 98135] mac     q2  ? ␅
    @+98135  [ 98135] mac     q3  ? after
    @+147295 [147295] rho     q4  ? ␅
    @+147295 [147295] rho     q5  ? after
    @+171893 [171893] tag     q6  ? ␅
    @+171893 [171893] tag     q7  ? after
    @+181976 [181976] un      q8  ? ␅
    @+181976 [181976] un      q9  ? after
    @+189238 [189238] vicar   q10 ? ␅
    @+189238 [189238] vicar   q11 ? after
    @+191018 [191018] walk    q14 ? ␅
    @+191018 [191018] walk    q15 ? after
    @+191881 [191881] we      q16 ? ␅
    @+191881 [191881] we      q17 ? after
    @+192351 [192351] wen     q18 ? ␅
    @+192351 [192351] wen     q19 ? after
    @+192555 [192555] whee    q20 ? ␅
    @+192555 [192555] whee    q21 ? after
    @+192696 [192696] whid    q22 ? ␅
    @+192696 [192696] whid    q23 ? after
    @+192721 [192721] whig    q26 ? ␅
    @+192721 [192721] whig    q27 ? after
    @+192725 [192725] while   q30 ? ␅
    @+192725 [192725] while   q31 ? it
    @+192725 [192725] while   done. it
    @+192734 [192734] whimper q28 ? ␅
    @+192734 [192734] whimper q29 ? before
    @+192753 [192753] whin    q25 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1672 😳 6 ⏱️ 0:01:26.536357

📜 1 sessions
💰 score: 0

WORDLED
> I must admit that I Wordled!

    ⬜⬜⬜⬜⬜ tried:FEZZY n n n n n remain:5247
    ⬜⬜⬜⬜⬜ tried:SULUS n n n n n remain:1236
    ⬜⬜⬜⬜⬜ tried:IMMIX n n n n n remain:498
    ⬜⬜⬜🟨⬜ tried:CRWTH n n n m n remain:22
    🟨🟨⬜⬜⬜ tried:TONDO m m n n n remain:3
    🟩🟩🟩🟩🟩 tried:ABBOT Y Y Y Y Y remain:0

    Undos used: 2

      0 words remaining
    x 0 unused letters
    = 0 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1815 😦 16 ⏱️ 0:02:27.216158

📜 1 sessions
💰 score: 5080

    3/6
    DEARS ⬜🟩⬜🟨⬜
    REMIT 🟨🟩⬜⬜🟨
    TENOR 🟩🟩🟩🟩🟩
    4/6
    TENOR 🟨⬜🟨🟨⬜
    STONK ⬜🟨🟨🟩⬜
    POINT ⬜🟩🟩🟩🟩
    JOINT 🟩🟩🟩🟩🟩
    4/6
    JOINT ⬜🟩⬜⬜⬜
    POSED ⬜🟩⬜⬜🟨
    GODLY 🟩🟩🟨⬜🟩
    GOODY 🟩🟩🟩🟩🟩
    3/6
    GOODY ⬜⬜⬜🟨🟨
    LAYED ⬜⬜🟩🟩🟨
    DRYER 🟩🟩🟩🟩🟩
    Final 2/2
    ????? ⬜🟩⬜🟩🟩
    ????? ⬜🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1792 🥳 score:18 ⏱️ 0:01:17.821393

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. SAVVY attempts:3 score:3
2. CLOSE attempts:4 score:4
3. VENUE attempts:6 score:6
4. SOAPY attempts:5 score:5

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1792 🥳 score:60 ⏱️ 0:01:50.710667

📜 1 sessions

Octordle Classic

1. UPPER attempts:8 score:8
2. BLIND attempts:4 score:4
3. DEBAR attempts:9 score:9
4. SPIKY attempts:7 score:7
5. CHESS attempts:10 score:10
6. KIOSK attempts:6 score:6
7. CREAM attempts:11 score:11
8. BUSHY attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1772 🥳 score:39 ⏱️ 0:03:16.368878

📜 2 sessions

Sedecordle Classic sedecordle.com

1. BRUTE attempts:10 score:1
2. SNIPE attempts:13 score:0
3. NUTTY attempts:3 score:0
4. TULLE attempts:9 score:3
5. PATIO attempts:16 score:1
6. VERSO attempts:6 score:6
7. TIBIA attempts:11 score:1
8. ADMIN attempts:12 score:1
9. STAGE attempts:5 score:0
10. PARRY attempts:17 score:5
11. ENVOY attempts:7 score:0
12. SHOWY attempts:14 score:7
13. PRIZE attempts:19 score:1
14. SENSE attempts:8 score:9
15. GAMUT attempts:4 score:0
16. SHEAR attempts:15 score:4

# [squareword.org](squareword.org) 🧩 #1785 🥳 8 ⏱️ 0:02:12.940620

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟩 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟨 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    A L O F T
    S A B R E
    C R O O N
    O V E N S
    T A S T E

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1755 🥳 92 ⏱️ 0:03:22.699555

🤔 93 attempts
📜 1 sessions
🫧 5 chat sessions
⁉️ 16 chat prompts
🤖 16 dolphin3:latest replies
🥵  1 😎  7 🥶 70 🧊 14

     $1 #93 fumée          100.00°C 🥳 1000‰ ~79 used:0  [78]  source:dolphin3
     $2 #77 fumer           36.69°C 🥵  935‰  ~1 used:1  [0]   source:dolphin3
     $3 #80 obscurcir       31.93°C 😎  852‰  ~2 used:0  [1]   source:dolphin3
     $4 #75 éteindre        29.84°C 😎  785‰  ~3 used:1  [2]   source:dolphin3
     $5 #83 éclair          27.64°C 😎  678‰  ~4 used:0  [3]   source:dolphin3
     $6 #78 lueur           27.46°C 😎  663‰  ~5 used:0  [4]   source:dolphin3
     $7 #59 lumière         25.12°C 😎  436‰  ~8 used:3  [7]   source:dolphin3
     $8 #68 lumineux        24.10°C 😎  325‰  ~6 used:1  [5]   source:dolphin3
     $9 #89 réverbération   23.40°C 😎  211‰  ~7 used:0  [6]   source:dolphin3
    $10  #8 tapis           20.91°C 🥶        ~9 used:14 [8]   source:dolphin3
    $11 #73 éblouissement   20.59°C 🥶       ~14 used:1  [13]  source:dolphin3
    $12 #65 incandescence   19.09°C 🥶       ~15 used:0  [14]  source:dolphin3
    $13 #76 briller         18.92°C 🥶       ~16 used:0  [15]  source:dolphin3
    $80 #53 tissage         -0.45°C 🧊       ~80 used:0  [79]  source:dolphin3

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1722 🥳 85 ⏱️ 0:02:21.626439

🤔 86 attempts
📜 1 sessions
🫧 4 chat sessions
⁉️ 18 chat prompts
🤖 19 dolphin3:latest replies
🔥  1 🥵  6 😎  7 🥶 69 🧊  2

     $1 #86 harm            100.00°C 🥳 1000‰ ~84 used:0 [83]  source:dolphin3
     $2 #75 endanger         66.37°C 😱  999‰  ~1 used:2 [0]   source:dolphin3
     $3 #60 danger           49.79°C 🥵  989‰  ~6 used:4 [5]   source:dolphin3
     $4 #55 risk             43.04°C 🥵  959‰  ~7 used:5 [6]   source:dolphin3
     $5 #63 threat           40.20°C 🥵  939‰  ~5 used:2 [4]   source:dolphin3
     $6 #69 peril            40.00°C 🥵  937‰  ~2 used:0 [1]   source:dolphin3
     $7 #57 impact           38.79°C 🥵  926‰  ~3 used:1 [2]   source:dolphin3
     $8 #62 hazard           37.91°C 🥵  910‰  ~4 used:0 [3]   source:dolphin3
     $9 #73 catastrophic     33.18°C 😎  793‰  ~8 used:0 [7]   source:dolphin3
    $10 #77 instability      32.76°C 😎  778‰  ~9 used:0 [8]   source:dolphin3
    $11 #56 burden           32.24°C 😎  760‰ ~14 used:2 [13]  source:dolphin3
    $12 #85 expose           31.51°C 😎  729‰ ~10 used:0 [9]   source:dolphin3
    $16 #71 warning          23.34°C 🥶       ~22 used:0 [21]  source:dolphin3
    $85 #15 gear             -0.22°C 🧊       ~85 used:0 [84]  source:dolphin3
