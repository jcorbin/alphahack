# 2026-12-09

- 🔗 spaceword.org 🧩 2026-12-08 🏁 score 2158 ranked 69.8% 192/275 ⏱️ 0:38:51.907398
- 🔗 wordgrid 🧩 #920 🟪 rarity:0.22 ⏱️ 1:48:28.928246
- 🔗 alfagok.diginaut.net 🧩 #767 🥳 42 ⏱️ 0:00:55.577889
- 🔗 alphaguess.com 🧩 #1234 🥳 32 ⏱️ 0:00:42.815632
- 🔗 dontwordle.com 🧩 #1660 🥳 6 ⏱️ 0:01:09.031497
- 🔗 dictionary.com hurdle 🧩 #1803 🥳 20 ⏱️ 0:04:38.719514
- 🔗 Quordle Classic 🧩 #1780 🥳 score:21 ⏱️ 0:01:23.732118
- 🔗 Octordle Classic 🧩 #1780 🥳 score:61 ⏱️ 0:01:45.726103
- 🔗 cemantix.certitudes.org 🧩 #1743 🥳 219 ⏱️ 0:01:13.171045
- 🔗 Sedecordle Classic 🧩 #1760 🥳 score:47 ⏱️ 0:03:59.050160
- 🔗 squareword.org 🧩 #1773 🥳 8 ⏱️ 0:02:31.368183
- 🔗 cemantle.certitudes.org 🧩 #1710 🥳 118 ⏱️ 0:00:29.301176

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







# [spaceword.org](spaceword.org) 🧩 2026-12-08 🏁 score 2158 ranked 69.8% 192/275 ⏱️ 0:38:51.907398

📜 2 sessions
- tiles: 21/21
- score: 2158 bonus: +58
- rank: 192/275

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ T O _ _ _ _ _   
      _ _ G A Z A B O _ _   
      _ _ I X O R A S _ _   
      _ _ _ _ N _ H _ _ _   
      _ _ A J I _ _ _ _ _   
      _ _ _ _ D _ _ _ _ _   
      _ _ _ _ E _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #920 🟪 rarity:0.22 ⏱️ 1:48:28.928246

📜 2 sessions
🌌 🌌 🌌
🌌 🦄 🌌
🌌 🌌 🌌
Rarity: 0.22 🟪



# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #767 🥳 42 ⏱️ 0:00:55.577889

🤔 42 attempts
📜 1 sessions

    @        [     0] &-teken     
    @+199623 [199623] lijk        q0  ? ␅
    @+199623 [199623] lijk        q1  ? after
    @+199623 [199623] lijk        q2  ? ␅
    @+199623 [199623] lijk        q3  ? after
    @+224500 [224500] moord       q8  ? ␅
    @+224500 [224500] moord       q9  ? after
    @+236988 [236988] om          q14 ? ␅
    @+236988 [236988] om          q15 ? after
    @+237726 [237726] ommanteling q22 ? ␅
    @+237726 [237726] ommanteling q23 ? after
    @+238093 [238093] omsluit     q24 ? ␅
    @+238093 [238093] omsluit     q25 ? after
    @+238171 [238171] omstraal    q28 ? ␅
    @+238171 [238171] omstraal    q29 ? after
    @+238204 [238204] omtrek      q30 ? ␅
    @+238204 [238204] omtrek      q31 ? after
    @+238233 [238233] omval       q32 ? ␅
    @+238233 [238233] omval       q33 ? after
    @+238238 [238238] omvang      q34 ? ␅
    @+238238 [238238] omvang      q35 ? after
    @+238249 [238249] omvangt     q36 ? ␅
    @+238249 [238249] omvangt     q37 ? after
    @+238251 [238251] omvat       q38 ? ␅
    @+238251 [238251] omvat       q39 ? after
    @+238253 [238253] omvatten    q40 ? ␅
    @+238253 [238253] omvatten    q41 ? it
    @+238253 [238253] omvatten    done. it
    @+238259 [238259] omver       q26 ? ␅
    @+238259 [238259] omver       q27 ? before
    @+238465 [238465] omzet       q21 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1234 🥳 32 ⏱️ 0:00:42.815632

🤔 32 attempts
📜 1 sessions

    @       [    0] aa          
    @+49063 [49063] disturb     q6  ? ␅
    @+49063 [49063] disturb     q7  ? after
    @+61314 [61314] federal     q10 ? ␅
    @+61314 [61314] federal     q11 ? after
    @+67434 [67434] fur         q12 ? ␅
    @+67434 [67434] fur         q13 ? after
    @+68957 [68957] gazabo      q16 ? ␅
    @+68957 [68957] gazabo      q17 ? after
    @+69717 [69717] gerontocrat q18 ? ␅
    @+69717 [69717] gerontocrat q19 ? after
    @+69909 [69909] gi          q20 ? ␅
    @+69909 [69909] gi          q21 ? after
    @+70194 [70194] gip         q22 ? ␅
    @+70194 [70194] gip         q23 ? after
    @+70194 [70194] gip         q24 ? ␅
    @+70194 [70194] gip         q25 ? after
    @+70264 [70264] girt        q28 ? ␅
    @+70264 [70264] girt        q29 ? after
    @+70292 [70292] give        q30 ? ␅
    @+70292 [70292] give        q31 ? it
    @+70292 [70292] give        done. it
    @+70338 [70338] glaciology  q26 ? ␅
    @+70338 [70338] glaciology  q27 ? before
    @+70482 [70482] glass       q14 ? ␅
    @+70482 [70482] glass       q15 ? before
    @+73594 [73594] guide       q8  ? ␅
    @+73594 [73594] guide       q9  ? before
    @+98136 [98136] mac         q3  ? after
    @+98136 [98136] mac         q4  ? ␅
    @+98136 [98136] mac         q5  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1660 🥳 6 ⏱️ 0:01:09.031497

📜 2 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:JUJUS n n n n n remain:5557
    ⬜⬜⬜⬜⬜ tried:MADAM n n n n n remain:1854
    ⬜⬜⬜⬜⬜ tried:BOFFO n n n n n remain:737
    ⬜⬜⬜⬜⬜ tried:XYLYL n n n n n remain:351
    ⬜🟨⬜⬜🟨 tried:PHPHT n m n n m remain:21
    🟨⬜⬜🟨🟨 tried:CRWTH m n n m m remain:1

    Undos used: 2

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1803 🥳 20 ⏱️ 0:04:38.719514

📜 2 sessions
💰 score: 9600

    4/6
    SANED ⬜🟨⬜⬜⬜
    LYART ⬜⬜🟩⬜⬜
    CHAMP 🟩🟨🟩⬜⬜
    COACH 🟩🟩🟩🟩🟩
    4/6
    COACH ⬜⬜🟨⬜⬜
    RENAL ⬜⬜⬜🟨⬜
    GAITS ⬜🟩⬜⬜🟨
    WASPY 🟩🟩🟩🟩🟩
    5/6
    WASPY ⬜🟨🟨⬜⬜
    STEAK 🟨🟨⬜🟨⬜
    BRATS ⬜🟨🟨🟨🟨
    ASTIR 🟩🟩🟩⬜🟨
    ASTRO 🟩🟩🟩🟩🟩
    6/6
    ASTRO ⬜🟨🟨⬜⬜
    SUITE 🟩🟨⬜🟨⬜
    STUNK 🟩🟩🟩⬜⬜
    STUDY 🟩🟩🟩⬜⬜
    STUMP 🟩🟩🟩⬜⬜
    STUFF 🟩🟩🟩🟩🟩
    Final 1/2
    SNUFF 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1780 🥳 score:21 ⏱️ 0:01:23.732118

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. MORPH attempts:3 score:3
2. WINDY attempts:8 score:8
3. SHELL attempts:6 score:6
4. SNAKY attempts:4 score:4

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1780 🥳 score:61 ⏱️ 0:01:45.726103

📜 1 sessions

Octordle Classic

1. MIGHT attempts:9 score:9
2. THICK attempts:5 score:5
3. TRAMP attempts:8 score:8
4. BROTH attempts:11 score:11
5. SHIED attempts:3 score:3
6. WAVER attempts:12 score:12
7. CREEK attempts:6 score:6
8. KRILL attempts:7 score:7

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1743 🥳 219 ⏱️ 0:01:13.171045

🤔 220 attempts
📜 1 sessions
🫧 7 chat sessions
⁉️ 31 chat prompts
🤖 31 glm-5.3-flash:cloud replies
😱  1 🥵 21 😎 91 🥶 97 🧊  9

      $1 #220 déroulement        100.00°C 🥳 1000‰ ~211 used:0  [210]  source:glm
      $2 #152 préparation         55.15°C 😱  999‰   ~1 used:18 [0]    source:glm
      $3  #62 présentation        45.71°C 🥵  985‰ ~112 used:19 [111]  source:glm
      $4 #165 organisation        45.17°C 🥵  983‰  ~15 used:3  [14]   source:glm
      $5  #96 exercice            44.49°C 🥵  982‰  ~21 used:7  [20]   source:glm
      $6 #177 planning            43.14°C 🥵  977‰  ~11 used:2  [10]   source:glm
      $7 #178 procédure           42.89°C 🥵  974‰   ~2 used:0  [1]    source:glm
      $8 #148 élaboration         42.72°C 🥵  971‰  ~12 used:2  [11]   source:glm
      $9  #49 oral                42.06°C 🥵  968‰  ~20 used:6  [19]   source:glm
     $10 #199 calendrier          41.95°C 🥵  966‰   ~3 used:0  [2]    source:glm
     $11  #75 évaluation          41.87°C 🥵  964‰  ~16 used:3  [15]   source:glm
     $24  #14 cours               35.29°C 😎  894‰ ~113 used:3  [112]  source:glm
    $115  #92 auditoire           21.49°C 🥶       ~114 used:0  [113]  source:glm
    $212  #68 voix                -0.16°C 🧊       ~212 used:0  [211]  source:glm

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1760 🥳 score:47 ⏱️ 0:03:59.050160

📜 1 sessions

Sedecordle Classic sedecordle.com

1. GIANT attempts:4 score:0
2. DEMUR attempts:15 score:4
3. SOLVE attempts:5 score:0
4. BESET attempts:13 score:5
5. KAPPA attempts:10 score:1
6. AWAKE attempts:9 score:0
7. CHESS attempts:18 score:1
8. DRANK attempts:16 score:8
9. MINOR attempts:6 score:0
10. CACTI attempts:12 score:6
11. VAULT attempts:7 score:0
12. ERROR attempts:11 score:7
13. FRITZ attempts:19 score:1
14. LANKY attempts:8 score:9
15. CADET attempts:14 score:1
16. ENACT attempts:3 score:4

# [squareword.org](squareword.org) 🧩 #1773 🥳 8 ⏱️ 0:02:31.368183

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟩 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S C A R F
    T A M E R
    A N I S E
    G A G E S
    S L O T H

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1710 🥳 118 ⏱️ 0:00:29.301176

🤔 119 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 14 chat prompts
🤖 14 glm-5.3-flash:cloud replies
🔥  1 🥵  4 😎  7 🥶 98 🧊  8

      $1 #119 declaration      100.00°C 🥳 1000‰ ~111 used:0 [110]  source:glm
      $2 #117 communiqué        52.90°C 🔥  996‰   ~1 used:0 [0]    source:glm
      $3 #113 announcement      40.98°C 🥵  981‰   ~2 used:0 [1]    source:glm
      $4 #114 avowal            37.36°C 🥵  970‰   ~3 used:0 [2]    source:glm
      $5 #118 confession        34.39°C 🥵  948‰   ~4 used:0 [3]    source:glm
      $6  #76 prophecy          33.49°C 🥵  939‰   ~5 used:8 [4]    source:glm
      $7 #102 disclosure        31.21°C 😎  895‰  ~11 used:2 [10]   source:glm
      $8  #73 prediction        29.86°C 😎  860‰  ~12 used:3 [11]   source:glm
      $9 #115 briefing          27.44°C 😎  744‰   ~6 used:0 [5]    source:glm
     $10  #98 revelation        25.30°C 😎  577‰   ~7 used:1 [6]    source:glm
     $11  #85 prognostication   23.43°C 😎  355‰   ~8 used:0 [7]    source:glm
     $12  #80 augury            22.97°C 😎  289‰   ~9 used:0 [8]    source:glm
     $14 #107 prophetic         20.12°C 🥶        ~17 used:0 [16]   source:glm
    $112  #20 puddle            -0.30°C 🧊       ~112 used:0 [111]  source:glm
