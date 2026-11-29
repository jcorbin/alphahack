# 2026-11-30

- 🔗 wordgrid 🧩 #912 🟪 rarity:0.13 ⏱️ 0:03:54.681137
- 🔗 spaceword.org 🧩 2026-11-29 🏁 score 2170 ranked 29.1% 82/282 ⏱️ 6:32:09.115157
- 🔗 alfagok.diginaut.net 🧩 #758 🥳 28 ⏱️ 0:00:37.594683
- 🔗 alphaguess.com 🧩 #1225 🥳 36 ⏱️ 0:00:50.750274
- 🔗 dontwordle.com 🧩 #1651 😳 6 ⏱️ 0:01:20.343377
- 🔗 dictionary.com hurdle 🧩 #1794 🥳 17 ⏱️ 0:03:45.240212
- 🔗 Quordle Classic 🧩 #1771 🥳 score:26 ⏱️ 0:01:43.409945
- 🔗 cemantix.certitudes.org 🧩 #1734 🥳 78 ⏱️ 0:00:32.197864
- 🔗 cemantle.certitudes.org 🧩 #1701 🥳 216 ⏱️ 0:00:44.861121
- 🔗 Octordle Classic 🧩 #1771 🥳 score:58 ⏱️ 0:02:18.147637
- 🔗 Sedecordle Classic 🧩 #1751 🥳 score:40 ⏱️ 0:04:32.443548
- 🔗 squareword.org 🧩 #1764 🥳 8 ⏱️ 0:06:21.184645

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

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #912 🟪 rarity:0.13 ⏱️ 0:03:54.681137

📜 5 sessions
🌌 🦄 🦄
🦄 🦄 🦄
🦄 🦄 🦄
Rarity: 0.13 🟪

# [spaceword.org](spaceword.org) 🧩 2026-11-29 🏁 score 2170 ranked 29.1% 82/282 ⏱️ 6:32:09.115157

📜 3 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 82/282

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ S P O O K I E S T   
      _ _ I _ W _ _ _ _ A   
      B I C O L O U R _ J   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   



# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #758 🥳 28 ⏱️ 0:00:37.594683

🤔 28 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+2      [     2] -cijferig 
    @+49802  [ 49802] boks      q6  ? ␅
    @+49802  [ 49802] boks      q7  ? after
    @+55894  [ 55894] bron      q12 ? ␅
    @+55894  [ 55894] bron      q13 ? after
    @+57402  [ 57402] buig      q16 ? ␅
    @+57402  [ 57402] buig      q17 ? after
    @+58159  [ 58159] buizer    q18 ? ␅
    @+58159  [ 58159] buizer    q19 ? after
    @+58442  [ 58442] bureau    q20 ? ␅
    @+58442  [ 58442] bureau    q21 ? after
    @+58523  [ 58523] bureaus   q24 ? ␅
    @+58523  [ 58523] bureaus   q25 ? after
    @+58546  [ 58546] buren     q26 ? ␅
    @+58546  [ 58546] buren     q27 ? it
    @+58546  [ 58546] buren     done. it
    @+58601  [ 58601] burger    q22 ? ␅
    @+58601  [ 58601] burger    q23 ? before
    @+58916  [ 58916] bus       q14 ? ␅
    @+58916  [ 58916] bus       q15 ? before
    @+62241  [ 62241] cement    q10 ? ␅
    @+62241  [ 62241] cement    q11 ? before
    @+74698  [ 74698] dc        q8  ? ␅
    @+74698  [ 74698] dc        q9  ? before
    @+99672  [ 99672] ex        q4  ? ␅
    @+99672  [ 99672] ex        q5  ? before
    @+199625 [199625] lijk      q0  ? ␅
    @+199625 [199625] lijk      q1  ? after
    @+199625 [199625] lijk      q2  ? ␅
    @+199625 [199625] lijk      q3  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1225 🥳 36 ⏱️ 0:00:50.750274

🤔 36 attempts
📜 1 sessions

    @        [     0] aa         
    @+98136  [ 98136] mac        q0  ? ␅
    @+98136  [ 98136] mac        q1  ? after
    @+98136  [ 98136] mac        q2  ? ␅
    @+98136  [ 98136] mac        q3  ? after
    @+147297 [147297] rho        q4  ? ␅
    @+147297 [147297] rho        q5  ? after
    @+171896 [171896] tag        q6  ? ␅
    @+171896 [171896] tag        q7  ? after
    @+176933 [176933] tom        q10 ? ␅
    @+176933 [176933] tom        q11 ? after
    @+177015 [177015] ton        q20 ? ␅
    @+177015 [177015] ton        q21 ? after
    @+177092 [177092] tons       q22 ? ␅
    @+177092 [177092] tons       q23 ? after
    @+177104 [177104] tonsure    q26 ? ␅
    @+177104 [177104] tonsure    q27 ? after
    @+177113 [177113] too        q28 ? ␅
    @+177113 [177113] too        q29 ? after
    @+177116 [177116] took       q34 ? ␅
    @+177116 [177116] took       q35 ? it
    @+177116 [177116] took       done. it
    @+177117 [177117] tool       q24 ? ␅
    @+177117 [177117] tool       q25 ? before
    @+177198 [177198] top        q18 ? ␅
    @+177198 [177198] top        q19 ? before
    @+177551 [177551] tot        q16 ? ␅
    @+177551 [177551] tot        q17 ? before
    @+178177 [178177] tram       q14 ? ␅
    @+178177 [178177] tram       q15 ? before
    @+179455 [179455] trifurcate q13 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1651 😳 6 ⏱️ 0:01:20.343377

📜 1 sessions
💰 score: 0

WORDLED
> I must admit that I Wordled!

    ⬜⬜⬜⬜⬜ tried:MOTTO n n n n n remain:5765
    ⬜⬜⬜⬜⬜ tried:PEWEE n n n n n remain:2091
    ⬜⬜⬜⬜⬜ tried:CIVIC n n n n n remain:927
    ⬜⬜⬜⬜⬜ tried:XYLYL n n n n n remain:435
    ⬜⬜⬜🟩⬜ tried:BUBUS n n n Y n remain:3
    🟩🟩🟩🟩🟩 tried:FRAUD Y Y Y Y Y remain:0

    Undos used: 2

      0 words remaining
    x 0 unused letters
    = 0 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1794 🥳 17 ⏱️ 0:03:45.240212

📜 1 sessions
💰 score: 9900

    5/6
    TESLA ⬜🟨⬜⬜⬜
    CORED ⬜🟩🟨🟩⬜
    MOWER ⬜🟩⬜🟩🟩
    BIGHT 🟩⬜⬜⬜⬜
    BOXER 🟩🟩🟩🟩🟩
    3/6
    BOXER ⬜🟩⬜🟨🟨
    GOERS 🟩🟩🟨🟨⬜
    GORGE 🟩🟩🟩🟩🟩
    3/6
    GORGE ⬜⬜⬜⬜🟩
    LATHE 🟨🟩⬜🟨🟩
    HALVE 🟩🟩🟩🟩🟩
    4/6
    HALVE ⬜⬜⬜⬜⬜
    RUINS ⬜🟨⬜🟩🟨
    GOPIK ⬜⬜🟨⬜🟩
    SPUNK 🟩🟩🟩🟩🟩
    Final 2/2
    BITCH ⬜⬜⬜🟩🟩
    POOCH 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1771 🥳 score:26 ⏱️ 0:01:43.409945

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. SHUNT attempts:8 score:8
2. SMEAR attempts:6 score:6
3. MINER attempts:5 score:5
4. WINCH attempts:7 score:7

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1734 🥳 78 ⏱️ 0:00:32.197864

🤔 79 attempts
📜 2 sessions
🫧 3 chat sessions
⁉️ 9 chat prompts
🤖 9 glm-5.3-flash:cloud replies
🥵  3 😎  4 🥶 58 🧊 13

     $1 #79 frappe       100.00°C 🥳 1000‰ ~66 used:0 [65]  source:glm
     $2 #53 frapper       40.88°C 🥵  978‰  ~2 used:3 [1]   source:glm
     $3 #69 taper         31.87°C 🥵  929‰  ~3 used:3 [2]   source:glm
     $4 #74 poing         30.86°C 🥵  920‰  ~1 used:0 [0]   source:glm
     $5 #31 coup          28.91°C 😎  893‰  ~4 used:1 [3]   source:glm
     $6 #67 cogner        23.48°C 😎  723‰  ~5 used:0 [4]   source:glm
     $7 #43 trembler      21.05°C 😎  521‰  ~6 used:1 [5]   source:glm
     $8 #65 éclair        19.44°C 😎  297‰  ~7 used:0 [6]   source:glm
     $9 #77 contre        17.89°C 🥶       ~11 used:0 [10]  source:glm
    $10 #66 battre        17.58°C 🥶       ~12 used:0 [11]  source:glm
    $11 #76 assener       17.39°C 🥶       ~13 used:0 [12]  source:glm
    $12 #48 claquer       17.25°C 🥶       ~14 used:0 [13]  source:glm
    $13  #5 fenêtre       15.67°C 🥶        ~8 used:5 [7]   source:glm
    $67 #45 éclairer      -0.70°C 🧊       ~67 used:0 [66]  source:glm

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1701 🥳 216 ⏱️ 0:00:44.861121

🤔 217 attempts
📜 1 sessions
🫧 6 chat sessions
⁉️ 28 chat prompts
🤖 28 glm-5.3-flash:cloud replies
😱   1 🔥   4 🥵  10 😎  23 🥶 168 🧊  10

      $1 #217 slave           100.00°C 🥳 1000‰ ~207 used:0  [206]  source:glm
      $2 #173 slavery          72.60°C 😱  999‰   ~2 used:13 [1]    source:glm
      $3 #200 manumission      53.49°C 🔥  997‰   ~3 used:2  [2]    source:glm
      $4 #186 enslavement      53.28°C 🔥  996‰   ~5 used:3  [4]    source:glm
      $5 #169 bondage          51.85°C 🔥  993‰   ~4 used:2  [3]    source:glm
      $6 #172 servitude        51.24°C 🔥  992‰   ~1 used:0  [0]    source:glm
      $7 #189 indentured       49.92°C 🥵  987‰   ~6 used:0  [5]    source:glm
      $8 #180 plantation       48.61°C 🥵  986‰   ~7 used:0  [6]    source:glm
      $9 #183 chattel          47.48°C 🥵  984‰   ~8 used:0  [7]    source:glm
     $10 #175 emancipation     46.34°C 🥵  982‰   ~9 used:0  [8]    source:glm
     $11 #181 subjugation      41.29°C 🥵  967‰  ~10 used:0  [9]    source:glm
     $17 #142 medieval         34.56°C 😎  896‰  ~32 used:2  [31]   source:glm
     $40 #154 knight           25.07°C 🥶        ~41 used:0  [40]   source:glm
    $208  #34 canopy           -0.09°C 🧊       ~208 used:0  [207]  source:glm

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1771 🥳 score:58 ⏱️ 0:02:18.147637

📜 1 sessions

Octordle Classic

1. MOUTH attempts:7 score:7
2. DINER attempts:10 score:10
3. FLUME attempts:6 score:6
4. FOLIO attempts:8 score:8
5. FLYER attempts:3 score:3
6. EAGLE attempts:11 score:11
7. THORN attempts:4 score:4
8. GUARD attempts:9 score:9

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1751 🥳 score:40 ⏱️ 0:04:32.443548

📜 1 sessions

Sedecordle Classic sedecordle.com

1. FOAMY attempts:7 score:0
2. KRILL attempts:20 score:7
3. MADLY attempts:8 score:0
4. IRONY attempts:16 score:8
5. WHICH attempts:9 score:0
6. MERRY attempts:14 score:9
7. THREE attempts:4 score:0
8. CHAMP attempts:6 score:4
9. POSSE attempts:12 score:1
10. HANDY attempts:13 score:2
11. CAIRN attempts:10 score:1
12. WAIVE attempts:11 score:0
13. TATTY attempts:5 score:0
14. SWILL attempts:15 score:5
15. NURSE attempts:3 score:0
16. AMPLE attempts:17 score:3

# [squareword.org](squareword.org) 🧩 #1764 🥳 8 ⏱️ 0:06:21.184645

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟨 🟩 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟨 🟩 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    B L A R E
    R E D U X
    A G A P E
    S A G E R
    S L E E T
