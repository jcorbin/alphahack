# 2026-11-28

- 🔗 spaceword.org 🧩 2026-11-27 🏁 score 2168 ranked 37.5% 109/291 ⏱️ 0:16:04.198726
- 🔗 wordgrid 🧩 #910 🟪 rarity:0.37 ⏱️ 0:03:34.465492
- 🔗 alfagok.diginaut.net 🧩 #756 🥳 38 ⏱️ 0:00:50.938708
- 🔗 alphaguess.com 🧩 #1223 🥳 30 ⏱️ 0:00:39.571195
- 🔗 dontwordle.com 🧩 #1649 🥳 6 ⏱️ 0:01:26.915440
- 🔗 dictionary.com hurdle 🧩 #1792 🥳 21 ⏱️ 0:04:47.385893
- 🔗 Quordle Classic 🧩 #1769 🥳 score:23 ⏱️ 0:01:30.977410
- 🔗 Octordle Classic 🧩 #1769 🥳 score:60 ⏱️ 0:02:00.952546
- 🔗 Sedecordle Classic 🧩 #1749 🥳 score:51 ⏱️ 0:05:08.444132
- 🔗 squareword.org 🧩 #1762 🥳 9 ⏱️ 0:02:24.031026
- 🔗 cemantix.certitudes.org 🧩 #1732 🥳 528 ⏱️ 0:07:46.723093
- 🔗 cemantle.certitudes.org 🧩 #1699 🥳 350 ⏱️ 0:01:40.930831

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




















# [spaceword.org](spaceword.org) 🧩 2026-11-27 🏁 score 2168 ranked 37.5% 109/291 ⏱️ 0:16:04.198726

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 109/291

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ R Y U _ _ _ _ L _   
      _ _ I _ T E P E E _   
      _ I N T I _ _ _ V _   
      _ _ _ E X E Q U Y _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #910 🟪 rarity:0.37 ⏱️ 0:03:34.465492

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🌌
🦄 🦄 🌌
Rarity: 0.37 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #756 🥳 38 ⏱️ 0:00:50.938708

🤔 38 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+199628 [199628] lijk       q0  ? ␅
    @+199628 [199628] lijk       q1  ? after
    @+199628 [199628] lijk       q2  ? ␅
    @+199628 [199628] lijk       q3  ? after
    @+299315 [299315] schro      q4  ? ␅
    @+299315 [299315] schro      q5  ? after
    @+349286 [349286] vakantie   q6  ? ␅
    @+349286 [349286] vakantie   q7  ? after
    @+352850 [352850] ver        q10 ? ␅
    @+352850 [352850] ver        q11 ? after
    @+363435 [363435] verzout    q12 ? ␅
    @+363435 [363435] verzout    q13 ? after
    @+368442 [368442] voetbal    q14 ? ␅
    @+368442 [368442] voetbal    q15 ? after
    @+369151 [369151] vol        q18 ? ␅
    @+369151 [369151] vol        q19 ? after
    @+369230 [369230] volg       q22 ? ␅
    @+369230 [369230] volg       q23 ? after
    @+369255 [369255] volgeling  q28 ? ␅
    @+369255 [369255] volgeling  q29 ? after
    @+369262 [369262] volgen     q30 ? ␅
    @+369262 [369262] volgen     q31 ? after
    @+369264 [369264] volgende   q34 ? ␅
    @+369264 [369264] volgende   q35 ? after
    @+369268 [369268] volgens    q36 ? ␅
    @+369268 [369268] volgens    q37 ? it
    @+369268 [369268] volgens    done. it
    @+369271 [369271] volgeplakt q32 ? ␅
    @+369271 [369271] volgeplakt q33 ? before
    @+369279 [369279] volger     q27 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1223 🥳 30 ⏱️ 0:00:39.571195

🤔 30 attempts
📜 1 sessions

    @       [    0] aa             
    @+49063 [49063] disturb        q2  ? ␅
    @+49063 [49063] disturb        q3  ? after
    @+61314 [61314] federal        q6  ? ␅
    @+61314 [61314] federal        q7  ? after
    @+67434 [67434] fur            q8  ? ␅
    @+67434 [67434] fur            q9  ? after
    @+68957 [68957] gazabo         q12 ? ␅
    @+68957 [68957] gazabo         q13 ? after
    @+69196 [69196] gen            q16 ? ␅
    @+69196 [69196] gen            q17 ? after
    @+69457 [69457] geocentrically q18 ? ␅
    @+69457 [69457] geocentrically q19 ? after
    @+69587 [69587] geoscientists  q20 ? ␅
    @+69587 [69587] geoscientists  q21 ? after
    @+69618 [69618] geotextiles    q24 ? ␅
    @+69618 [69618] geotextiles    q25 ? after
    @+69634 [69634] geraniums      q26 ? ␅
    @+69634 [69634] geraniums      q27 ? after
    @+69639 [69639] gerbil         q28 ? ␅
    @+69639 [69639] gerbil         q29 ? it
    @+69639 [69639] gerbil         done. it
    @+69649 [69649] geriatric      q22 ? ␅
    @+69649 [69649] geriatric      q23 ? before
    @+69717 [69717] gerontocrat    q14 ? ␅
    @+69717 [69717] gerontocrat    q15 ? before
    @+70482 [70482] glass          q10 ? ␅
    @+70482 [70482] glass          q11 ? before
    @+73594 [73594] guide          q4  ? ␅
    @+73594 [73594] guide          q5  ? before
    @+98136 [98136] mac            q1  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1649 🥳 6 ⏱️ 0:01:26.915440

📜 1 sessions
💰 score: 6

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:PEWEE n n n n n remain:5634
    ⬜⬜⬜⬜⬜ tried:SILLS n n n n n remain:1272
    ⬜⬜⬜⬜⬜ tried:FUZZY n n n n n remain:462
    ⬜🟨⬜⬜⬜ tried:BONGO n m n n n remain:34
    🟨⬜🟨⬜⬜ tried:CHOCK m n m n n remain:3
    🟨🟩🟩🟨⬜ tried:OCTAD m Y Y m n remain:1

    Undos used: 2

      1 words remaining
    x 6 unused letters
    = 6 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1792 🥳 21 ⏱️ 0:04:47.385893

📜 1 sessions
💰 score: 9500

    4/6
    TACES 🟨⬜⬜⬜⬜
    INTRO ⬜⬜🟨🟨🟨
    BROTH ⬜🟨🟨🟩⬜
    FORTY 🟩🟩🟩🟩🟩
    5/6
    FORTY ⬜⬜⬜🟨⬜
    STAGE 🟩🟩⬜⬜⬜
    STINK 🟩🟩🟩⬜⬜
    STICH 🟩🟩🟩⬜⬜
    STILL 🟩🟩🟩🟩🟩
    5/6
    STILL 🟩🟩⬜⬜⬜
    STEAM 🟩🟩⬜⬜⬜
    STUCK 🟩🟩🟩⬜⬜
    BADGE ⬜⬜⬜🟨⬜
    STUNG 🟩🟩🟩🟩🟩
    5/6
    STUNG ⬜⬜⬜⬜⬜
    CARED 🟩⬜⬜⬜⬜
    CLOMB 🟩⬜⬜⬜⬜
    CHIVY 🟩🟩🟩⬜⬜
    CHICK 🟩🟩🟩🟩🟩
    Final 2/2
    VIOLA ⬜🟩🟩🟩🟨
    AIOLI 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1769 🥳 score:23 ⏱️ 0:01:30.977410

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. EASEL attempts:6 score:6
2. BREAD attempts:5 score:5
3. BELLY attempts:8 score:8
4. GLAND attempts:4 score:4

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1769 🥳 score:60 ⏱️ 0:02:00.952546

📜 1 sessions

Octordle Classic

1. NIGHT attempts:5 score:5
2. ANNEX attempts:4 score:4
3. CHUTE attempts:7 score:7
4. CLASP attempts:10 score:10
5. MODEM attempts:8 score:8
6. SHUCK attempts:9 score:9
7. PRAWN attempts:11 score:11
8. HEDGE attempts:6 score:6

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1749 🥳 score:51 ⏱️ 0:05:08.444132

📜 2 sessions

Sedecordle Classic sedecordle.com

1. CRIER attempts:18 score:1
2. FORTE attempts:11 score:9
3. TRACE attempts:17 score:1
4. YOUTH attempts:6 score:7
5. MERGE attempts:15 score:1
6. NADIR attempts:4 score:5
7. ESTER attempts:13 score:1
8. CROAK attempts:7 score:3
9. TWIST attempts:14 score:1
10. ENTRY attempts:5 score:4
11. FOAMY attempts:10 score:1
12. AMAZE attempts:12 score:0
13. SULKY attempts:8 score:0
14. COBRA attempts:18 score:8
15. SCALE attempts:9 score:0
16. CLOUT attempts:16 score:9

# [squareword.org](squareword.org) 🧩 #1762 🥳 9 ⏱️ 0:02:24.031026

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟨 🟩
    🟨 🟨 🟨 🟩 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S C R A P
    P I E T Y
    A R B O R
    S C E N E
    M A L E S

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1732 🥳 528 ⏱️ 0:07:46.723093

🤔 529 attempts
📜 2 sessions
🫧 39 chat sessions
⁉️ 181 chat prompts
🤖 181 glm-5.3-flash:cloud replies
🔥   4 🥵  23 😎 126 🥶 343 🧊  32

      $1 #529 flagrant           100.00°C 🥳 1000‰ ~497 used:0   [496]  source:glm
      $2 #520 criant              49.39°C 🔥  998‰   ~1 used:1   [0]    source:glm
      $3 #104 manque              47.61°C 🔥  995‰ ~134 used:183 [133]  source:glm
      $4 #508 incohérence         47.04°C 🔥  994‰   ~2 used:0   [1]    source:glm
      $5 #438 regrettable         45.21°C 🔥  993‰   ~7 used:24  [6]    source:glm
      $6 #470 pourtant            42.72°C 🥵  989‰  ~14 used:5   [13]   source:glm
      $7  #40 désintérêt          42.19°C 🥵  983‰ ~153 used:93  [152]  source:glm
      $8 #171 inefficacité        42.19°C 🥵  984‰ ~152 used:22  [151]  source:glm
      $9 #479 malheureusement     40.60°C 🥵  978‰  ~12 used:4   [11]   source:glm
     $10 #519 choquant            40.26°C 🥵  977‰   ~3 used:0   [2]    source:glm
     $11  #89 absence             39.81°C 🥵  973‰ ~124 used:11  [123]  source:glm
     $29 #493 dommageable         34.79°C 😎  897‰  ~15 used:0   [14]   source:glm
    $155 #265 contre              23.93°C 🥶       ~158 used:0   [157]  source:glm
    $498 #196 vulnérabilité       -0.66°C 🧊       ~498 used:0   [497]  source:glm

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1699 🥳 350 ⏱️ 0:01:40.930831

🤔 351 attempts
📜 1 sessions
🫧 17 chat sessions
⁉️ 79 chat prompts
🤖 79 glm-5.3-flash:cloud replies
🥵  11 😎  63 🥶 270 🧊   6

      $1 #351 embed             100.00°C 🥳 1000‰ ~345 used:0  [344]  source:glm
      $2 #231 annotate           41.06°C 🥵  981‰  ~48 used:20 [47]   source:glm
      $3 #212 disambiguate       39.94°C 🥵  970‰  ~47 used:16 [46]   source:glm
      $4 #252 decode             39.62°C 🥵  967‰   ~6 used:6  [5]    source:glm
      $5 #202 parse              38.92°C 🥵  961‰   ~7 used:8  [6]    source:glm
      $6 #289 differentiate      38.60°C 🥵  958‰   ~3 used:5  [2]    source:glm
      $7 #337 encrypt            37.86°C 🥵  949‰   ~1 used:1  [0]    source:glm
      $8 #290 categorize         36.46°C 🥵  935‰   ~2 used:4  [1]    source:glm
      $9 #214 analyze            36.07°C 🥵  926‰   ~4 used:5  [3]    source:glm
     $10  #33 encoding           35.49°C 🥵  913‰  ~72 used:49 [71]   source:glm
     $11 #251 contextual         35.16°C 🥵  907‰   ~5 used:5  [4]    source:glm
     $13 #260 translate          34.63°C 😎  893‰   ~8 used:0  [7]    source:glm
     $76 #316 describe           23.59°C 🥶        ~75 used:0  [74]   source:glm
    $346 #340 record             -0.89°C 🧊       ~346 used:0  [345]  source:glm
