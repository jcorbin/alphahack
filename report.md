# 2026-11-29

- 🔗 spaceword.org 🧩 2026-11-28 🏁 score 2172 ranked 28.5% 78/274 ⏱️ 4:26:17.734102
- 🔗 wordgrid 🧩 #911 🟪 rarity:0.17 ⏱️ 0:01:47.689144
- 🔗 alfagok.diginaut.net 🧩 #757 🥳 30 ⏱️ 0:00:45.665754
- 🔗 cemantix.certitudes.org 🧩 #1733 🥳 161 ⏱️ 0:01:06.747440
- 🔗 alphaguess.com 🧩 #1224 🥳 36 ⏱️ 0:00:45.229117
- 🔗 dontwordle.com 🧩 #1650 😳 6 ⏱️ 0:01:18.593447
- 🔗 dictionary.com hurdle 🧩 #1793 🥳 20 ⏱️ 0:03:25.659050
- 🔗 Quordle Classic 🧩 #1770 🥳 score:24 ⏱️ 0:01:30.137221
- 🔗 Octordle Classic 🧩 #1770 😦 score:70 ⏱️ 0:02:02.368847
- 🔗 Sedecordle Classic 🧩 #1750 🥳 score:42 ⏱️ 0:03:21.056564
- 🔗 squareword.org 🧩 #1763 🥳 9 ⏱️ 0:02:29.414794
- 🔗 cemantle.certitudes.org 🧩 #1700 🥳 161 ⏱️ 0:00:43.298730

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





















# [spaceword.org](spaceword.org) 🧩 2026-11-28 🏁 score 2172 ranked 28.5% 78/274 ⏱️ 4:26:17.734102

📜 5 sessions
- tiles: 21/21
- score: 2172 bonus: +72
- rank: 78/274

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ R E G _ _ _ _   
      _ _ _ A _ O W _ _ _   
      _ _ _ X _ O E _ _ _   
      _ _ _ _ A N E _ _ _   
      _ _ _ _ J I N _ _ _   
      _ _ _ H I E S _ _ _   
      _ _ _ _ S _ Y _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #911 🟪 rarity:0.17 ⏱️ 0:01:47.689144

📜 2 sessions
🦄 🦄 🦄
🦄 🌌 🌌
🦄 🦄 🌌
Rarity: 0.17 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #757 🥳 30 ⏱️ 0:00:45.665754

🤔 30 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+1      [     1] &-tekens  
    @+2      [     2] -cijferig 
    @+3      [     3] -e-mail   
    @+99672  [ 99672] ex        q4  ? ␅
    @+99672  [ 99672] ex        q5  ? after
    @+149358 [149358] huis      q6  ? ␅
    @+149358 [149358] huis      q7  ? after
    @+151404 [151404] hypotheek q18 ? ␅
    @+151404 [151404] hypotheek q19 ? after
    @+152453 [152453] ijshockey q20 ? ␅
    @+152453 [152453] ijshockey q21 ? after
    @+152699 [152699] ijver     q24 ? ␅
    @+152699 [152699] ijver     q25 ? after
    @+152729 [152729] ijzer     q28 ? ␅
    @+152729 [152729] ijzer     q29 ? it
    @+152729 [152729] ijzer     done. it
    @+152838 [152838] ijzig     q26 ? ␅
    @+152838 [152838] ijzig     q27 ? before
    @+152984 [152984] imago     q22 ? ␅
    @+152984 [152984] imago     q23 ? before
    @+153529 [153529] in        q16 ? ␅
    @+153529 [153529] in        q17 ? before
    @+161911 [161911] izabel    q14 ? ␅
    @+161911 [161911] izabel    q15 ? before
    @+174460 [174460] kind      q8  ? ␅
    @+174460 [174460] kind      q9  ? before
    @+199623 [199623] lijk      q0  ? ␅
    @+199623 [199623] lijk      q1  ? after
    @+199623 [199623] lijk      q2  ? ␅
    @+199623 [199623] lijk      q3  ? before

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1733 🥳 161 ⏱️ 0:01:06.747440

🤔 162 attempts
📜 1 sessions
🫧 6 chat sessions
⁉️ 27 chat prompts
🤖 27 glm-5.3-flash:cloud replies
🥵   6 😎  36 🥶 110 🧊   9

      $1 #162 casque         100.00°C 🥳 1000‰ ~153 used:0  [152]  source:glm
      $2 #160 harnais         40.02°C 🥵  969‰   ~1 used:0  [0]    source:glm
      $3 #147 armure          39.25°C 🥵  965‰   ~2 used:2  [1]    source:glm
      $4 #135 cuissard        38.85°C 🥵  962‰   ~4 used:8  [3]    source:glm
      $5 #146 cuirasse        34.89°C 🥵  920‰   ~3 used:4  [2]    source:glm
      $6  #18 botte           34.38°C 🥵  914‰  ~39 used:23 [38]   source:glm
      $7  #16 chaussure       33.32°C 🥵  900‰  ~32 used:17 [31]   source:glm
      $8 #157 gantelet        33.11°C 😎  898‰   ~5 used:0  [4]    source:glm
      $9  #86 suédine         32.73°C 😎  890‰  ~41 used:4  [40]   source:glm
     $10 #119 étui            32.29°C 😎  878‰  ~33 used:2  [32]   source:glm
     $11 #127 cuissarde       31.05°C 😎  838‰  ~34 used:2  [33]   source:glm
     $12  #24 embauchoir      30.94°C 😎  830‰  ~40 used:3  [39]   source:glm
     $44  #51 espadrille      21.98°C 🥶        ~44 used:0  [43]   source:glm
    $154 #108 entretien       -0.39°C 🧊       ~154 used:0  [153]  source:glm

# [alphaguess.com](alphaguess.com) 🧩 #1224 🥳 36 ⏱️ 0:00:45.229117

🤔 36 attempts
📜 1 sessions

    @        [     0] aa       
    @+98136  [ 98136] mac      q0  ? ␅
    @+98136  [ 98136] mac      q1  ? after
    @+98136  [ 98136] mac      q2  ? ␅
    @+98136  [ 98136] mac      q3  ? after
    @+147297 [147297] rho      q4  ? ␅
    @+147297 [147297] rho      q5  ? after
    @+171896 [171896] tag      q6  ? ␅
    @+171896 [171896] tag      q7  ? after
    @+181981 [181981] un       q8  ? ␅
    @+181981 [181981] un       q9  ? after
    @+189243 [189243] vicar    q10 ? ␅
    @+189243 [189243] vicar    q11 ? after
    @+192847 [192847] whir     q12 ? ␅
    @+192847 [192847] whir     q13 ? after
    @+193462 [193462] win      q16 ? ␅
    @+193462 [193462] win      q17 ? after
    @+193717 [193717] winter   q20 ? ␅
    @+193717 [193717] winter   q21 ? after
    @+193873 [193873] wisp     q22 ? ␅
    @+193873 [193873] wisp     q23 ? after
    @+193932 [193932] with     q24 ? ␅
    @+193932 [193932] with     q25 ? after
    @+193944 [193944] withe    q28 ? ␅
    @+193944 [193944] withe    q29 ? after
    @+193961 [193961] withhold q30 ? ␅
    @+193961 [193961] withhold q31 ? after
    @+193970 [193970] within   q32 ? ␅
    @+193970 [193970] within   q33 ? after
    @+193974 [193974] without  q35 ? it
    @+193974 [193974] without  done. it

# [dontwordle.com](dontwordle.com) 🧩 #1650 😳 6 ⏱️ 0:01:18.593447

📜 1 sessions
💰 score: 0

WORDLED
> I must admit that I Wordled!

    ⬜⬜⬜⬜⬜ tried:GAMMA n n n n n remain:5731
    ⬜⬜⬜⬜⬜ tried:JINNI n n n n n remain:2904
    ⬜⬜⬜⬜⬜ tried:SHOOK n n n n n remain:437
    ⬜⬜⬜⬜⬜ tried:XYLYL n n n n n remain:156
    ⬜⬜⬜🟩⬜ tried:BUTUT n n n Y n remain:2
    🟩🟩🟩🟩🟩 tried:REVUE Y Y Y Y Y remain:0

    Undos used: 2

      0 words remaining
    x 0 unused letters
    = 0 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1793 🥳 20 ⏱️ 0:03:25.659050

📜 1 sessions
💰 score: 9600

    4/6
    RATES ⬜⬜⬜⬜⬜
    COLIN ⬜🟨🟨⬜🟩
    BLOWN ⬜🟩🟩🟩🟩
    FLOWN 🟩🟩🟩🟩🟩
    4/6
    FLOWN ⬜⬜⬜⬜⬜
    STAIR ⬜⬜🟨⬜⬜
    HAYED ⬜🟩⬜⬜🟨
    MADAM 🟩🟩🟩🟩🟩
    5/6
    MADAM ⬜⬜🟨⬜⬜
    ROIDS 🟨⬜🟩🟨⬜
    TRIED ⬜🟩🟩🟩🟩
    DECAF 🟨🟨🟨⬜⬜
    CRIED 🟩🟩🟩🟩🟩
    5/6
    CRIED ⬜🟨⬜⬜⬜
    STOUR 🟩⬜⬜⬜🟨
    SNARK 🟩⬜🟩🟩⬜
    WHOMP 🟨⬜⬜🟨⬜
    SWARM 🟩🟩🟩🟩🟩
    Final 2/2
    TURBO 🟩⬜🟩🟨🟨
    THROB 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1770 🥳 score:24 ⏱️ 0:01:30.137221

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. DELAY attempts:7 score:7
2. LATTE attempts:5 score:5
3. NERVE attempts:8 score:8
4. SHEIK attempts:4 score:4

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1770 😦 score:70 ⏱️ 0:02:02.368847

📜 1 sessions

Octordle Classic

1. PIXIE attempts:12 score:12
2. YEAST attempts:6 score:6
3. SATYR attempts:5 score:5
4. SHYLY attempts:9 score:9
5. FRISK attempts:8 score:8
6. BLAME attempts:13 score:13
7. A__IT ~D -BCEFGHKLMNOPRSXY attempts:13 score:-1
8. GOOSE attempts:3 score:3

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1750 🥳 score:42 ⏱️ 0:03:21.056564

📜 1 sessions

Sedecordle Classic sedecordle.com

1. INEPT attempts:5 score:0
2. WHISK attempts:16 score:5
3. WELSH attempts:8 score:0
4. PERKY attempts:13 score:8
5. COLON attempts:4 score:0
6. FLUTE attempts:17 score:4
7. PYGMY attempts:14 score:1
8. MANGO attempts:11 score:4
9. THROB attempts:9 score:0
10. PIVOT attempts:6 score:9
11. ROBIN attempts:10 score:1
12. JAUNT attempts:18 score:0
13. KNAVE attempts:7 score:0
14. BARGE attempts:12 score:7
15. SATIN attempts:3 score:0
16. PLAZA attempts:15 score:3

# [squareword.org](squareword.org) 🧩 #1763 🥳 9 ⏱️ 0:02:29.414794

📜 2 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟨 🟩
    🟩 🟨 🟩 🟩 🟩
    🟨 🟩 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    R O T A S
    A V E R T
    G E N I E
    A R O S E
    S T R E P

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1700 🥳 161 ⏱️ 0:00:43.298730

🤔 162 attempts
📜 2 sessions
🫧 6 chat sessions
⁉️ 24 chat prompts
🤖 24 glm-5.3-flash:cloud replies
🥵   1 😎   5 🥶 143 🧊  12

      $1 #162 champion          100.00°C 🥳 1000‰ ~150 used:0  [149]  source:glm
      $2 #161 hero               39.09°C 🥵  952‰   ~1 used:0  [0]    source:glm
      $3 #158 warrior            30.54°C 😎  813‰   ~2 used:1  [1]    source:glm
      $4 #160 fighter            28.76°C 😎  767‰   ~3 used:0  [2]    source:glm
      $5  #96 mettle             26.25°C 😎  681‰   ~6 used:13 [5]    source:glm
      $6 #114 gameness           25.72°C 😎  650‰   ~5 used:12 [4]    source:glm
      $7  #73 stamina            20.66°C 😎  155‰   ~4 used:10 [3]    source:glm
      $8  #59 endurance          19.07°C 🥶         ~7 used:5  [6]    source:glm
      $9  #41 mountaineer        19.00°C 🥶         ~8 used:4  [7]    source:glm
     $10 #125 stout              18.67°C 🥶        ~14 used:0  [13]   source:glm
     $11 #159 combatant          18.30°C 🥶        ~15 used:0  [14]   source:glm
     $12 #154 fight              17.45°C 🥶        ~16 used:0  [15]   source:glm
     $13  #79 grit               17.41°C 🥶        ~10 used:2  [9]    source:glm
    $151  #53 backpack           -0.14°C 🧊       ~151 used:0  [150]  source:glm
