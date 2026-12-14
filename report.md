# 2026-12-15

- 🔗 spaceword.org 🧩 2026-12-14 🏁 score 2173 ranked 6.2% 17/272 ⏱️ 1:57:50.621303
- 🔗 wordgrid 🧩 #926 🟪 rarity:0.17 ⏱️ 0:02:02.787574
- 🔗 alfagok.diginaut.net 🧩 #773 🥳 38 ⏱️ 0:00:50.037618
- 🔗 alphaguess.com 🧩 #1240 🥳 28 ⏱️ 0:00:35.279389
- 🔗 dontwordle.com 🧩 #1666 🥳 6 ⏱️ 0:01:31.031636
- 🔗 dictionary.com hurdle 🧩 #1809 🥳 20 ⏱️ 0:03:21.248303
- 🔗 Quordle Classic 🧩 #1786 🥳 score:25 ⏱️ 0:01:39.147538
- 🔗 Octordle Classic 🧩 #1786 🥳 score:56 ⏱️ 0:01:51.781264
- 🔗 Sedecordle Classic 🧩 #1766 🥳 score:47 ⏱️ 0:02:33.029365
- 🔗 squareword.org 🧩 #1779 🥳 7 ⏱️ 0:02:30.207661
- 🔗 cemantle.certitudes.org 🧩 #1716 🥳 294 ⏱️ 0:10:11.569857
- 🔗 cemantix.certitudes.org 🧩 #1749 🥳 68 ⏱️ 0:01:16.087091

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













# [spaceword.org](spaceword.org) 🧩 2026-12-14 🏁 score 2173 ranked 6.2% 17/272 ⏱️ 1:57:50.621303

📜 4 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 17/272

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ I _ _ M O U J I K   
      _ F E T A _ N _ _ O   
      _ S L O W I S H _ I   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #926 🟪 rarity:0.17 ⏱️ 0:02:02.787574

📜 2 sessions
🦄 🌌 🌌
🌌 🦄 🦄
🌌 🦄 🦄
Rarity: 0.17 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #773 🥳 38 ⏱️ 0:00:50.037618

🤔 38 attempts
📜 1 sessions

    @        [     0] &-teken        
    @+199620 [199620] lijk           q0  ? ␅
    @+199620 [199620] lijk           q1  ? after
    @+199620 [199620] lijk           q2  ? ␅
    @+199620 [199620] lijk           q3  ? after
    @+199620 [199620] lijk           q4  ? ␅
    @+199620 [199620] lijk           q5  ? after
    @+299495 [299495] schroot        q6  ? ␅
    @+299495 [299495] schroot        q7  ? after
    @+349274 [349274] vakantie       q8  ? ␅
    @+349274 [349274] vakantie       q9  ? after
    @+352838 [352838] ver            q12 ? ␅
    @+352838 [352838] ver            q13 ? after
    @+358131 [358131] verluiert      q16 ? ␅
    @+358131 [358131] verluiert      q17 ? after
    @+358260 [358260] vermeerder     q26 ? ␅
    @+358260 [358260] vermeerder     q27 ? after
    @+358323 [358323] vermenigvuldig q28 ? ␅
    @+358323 [358323] vermenigvuldig q29 ? after
    @+358362 [358362] vermijd        q30 ? ␅
    @+358362 [358362] vermijd        q31 ? after
    @+358366 [358366] vermijden      q36 ? ␅
    @+358366 [358366] vermijden      q37 ? it
    @+358366 [358366] vermijden      done. it
    @+358373 [358373] vermiljoen     q34 ? ␅
    @+358373 [358373] vermiljoen     q35 ? before
    @+358381 [358381] verminder      q32 ? ␅
    @+358381 [358381] verminder      q33 ? before
    @+358414 [358414] vermoed        q24 ? ␅
    @+358414 [358414] vermoed        q25 ? before
    @+358704 [358704] vernietig      q23 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1240 🥳 28 ⏱️ 0:00:35.279389

🤔 28 attempts
📜 1 sessions

    @        [     0] aa       
    @+2      [     2] aahed    
    @+98136  [ 98136] mac      q0  ? ␅
    @+98136  [ 98136] mac      q1  ? after
    @+98136  [ 98136] mac      q2  ? ␅
    @+98136  [ 98136] mac      q3  ? after
    @+147296 [147296] rho      q4  ? ␅
    @+147296 [147296] rho      q5  ? after
    @+153296 [153296] sea      q10 ? ␅
    @+153296 [153296] sea      q11 ? after
    @+153333 [153333] seafowls q24 ? ␅
    @+153333 [153333] seafowls q25 ? after
    @+153349 [153349] seal     q26 ? ␅
    @+153349 [153349] seal     q27 ? it
    @+153349 [153349] seal     done. it
    @+153370 [153370] seam     q22 ? ␅
    @+153370 [153370] seam     q23 ? before
    @+153449 [153449] season   q20 ? ␅
    @+153449 [153449] season   q21 ? before
    @+153626 [153626] sect     q18 ? ␅
    @+153626 [153626] sect     q19 ? before
    @+154020 [154020] sel      q16 ? ␅
    @+154020 [154020] sel      q17 ? before
    @+154862 [154862] seraph   q14 ? ␅
    @+154862 [154862] seraph   q15 ? before
    @+156433 [156433] shit     q12 ? ␅
    @+156433 [156433] shit     q13 ? before
    @+159578 [159578] slug     q8  ? ␅
    @+159578 [159578] slug     q9  ? before
    @+171895 [171895] tag      q6  ? ␅
    @+171895 [171895] tag      q7  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1666 🥳 6 ⏱️ 0:01:31.031636

📜 1 sessions
💰 score: 21

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:CIVIC n n n n n remain:7600
    ⬜⬜⬜⬜⬜ tried:HOLLO n n n n n remain:3156
    ⬜⬜⬜⬜⬜ tried:FEMME n n n n n remain:956
    ⬜⬜⬜⬜⬜ tried:SKUNK n n n n n remain:99
    ⬜⬜⬜🟨⬜ tried:BYWAY n n n m n remain:17
    🟨⬜🟩⬜⬜ tried:PZAZZ m n Y n n remain:3

    Undos used: 3

      3 words remaining
    x 7 unused letters
    = 21 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1809 🥳 20 ⏱️ 0:03:21.248303

📜 1 sessions
💰 score: 9600

    5/6
    TASER ⬜🟨🟨🟨⬜
    PLEAS ⬜⬜🟨🟨🟨
    SHAME 🟩⬜🟩⬜🟩
    VODUN 🟨⬜⬜🟨⬜
    SUAVE 🟩🟩🟩🟩🟩
    4/6
    SUAVE ⬜⬜⬜⬜⬜
    LYRIC ⬜🟨⬜⬜🟨
    JOCKY ⬜🟩🟨⬜🟩
    COMFY 🟩🟩🟩🟩🟩
    4/6
    COMFY 🟨🟩⬜⬜⬜
    TORIC 🟨🟩⬜⬜🟨
    BIGHT ⬜⬜⬜🟨🟨
    NOTCH 🟩🟩🟩🟩🟩
    5/6
    NOTCH 🟨🟩⬜⬜⬜
    DONGS 🟨🟩🟨⬜⬜
    POUND ⬜🟩🟩🟩🟩
    BRIEF 🟩⬜⬜⬜⬜
    ????? 🟩🟩🟩🟩🟩
    Final 2/2
    INERT 🟩🟩🟩⬜🟩
    INEPT 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1786 🥳 score:25 ⏱️ 0:01:39.147538

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. SPOON attempts:8 score:8
2. PERCH attempts:6 score:6
3. APPLE attempts:7 score:7
4. ABATE attempts:4 score:4

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1786 🥳 score:56 ⏱️ 0:01:51.781264

📜 1 sessions

Octordle Classic

1. PRAWN attempts:9 score:9
2. HEDGE attempts:10 score:10
3. BITTY attempts:5 score:5
4. CATER attempts:11 score:12
5. LAYER attempts:6 score:6
6. HAIRY attempts:4 score:4
7. VOILA attempts:7 score:7
8. BERTH attempts:3 score:3

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1766 🥳 score:47 ⏱️ 0:02:33.029365

📜 1 sessions

Sedecordle Classic sedecordle.com

1. VAUNT attempts:16 score:1
2. FLICK attempts:18 score:6
3. SHARD attempts:8 score:0
4. FOCAL attempts:17 score:8
5. DRINK attempts:7 score:0
6. BASIC attempts:12 score:7
7. LYRIC attempts:4 score:0
8. AGING attempts:14 score:4
9. PAUSE attempts:11 score:1
10. ELUDE attempts:5 score:1
11. BLUSH attempts:13 score:1
12. AGLOW attempts:10 score:3
13. AWARD attempts:6 score:0
14. EVOKE attempts:15 score:6
15. TODDY attempts:9 score:0
16. EARLY attempts:3 score:9

# [squareword.org](squareword.org) 🧩 #1779 🥳 7 ⏱️ 0:02:30.207661

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟩 🟨
    🟨 🟨 🟩 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S C R I P
    N O I S E
    A P P L E
    C R E E K
    K A R T S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1716 🥳 294 ⏱️ 0:10:11.569857

🤔 295 attempts
📜 1 sessions
🫧 16 chat sessions
⁉️ 95 chat prompts
🤖 95 ornith-1.5:35b replies
🔥   2 🥵  13 😎  37 🥶 230 🧊  12

      $1 #295 offense          100.00°C 🥳 1000‰ ~283 used:0  [282]  source:ornith
      $2 #186 offensive         59.92°C 🔥  998‰   ~9 used:50 [8]    source:ornith
      $3 #293 defense           55.42°C 🔥  996‰   ~1 used:0  [0]    source:ornith
      $4 #261 game              45.79°C 🥵  989‰  ~10 used:6  [9]    source:ornith
      $5  #20 tempo             44.23°C 🥵  984‰  ~52 used:78 [51]   source:ornith
      $6  #69 quickness         43.46°C 🥵  982‰  ~50 used:43 [49]   source:ornith
      $7 #249 ball              42.24°C 🥵  977‰   ~6 used:2  [5]    source:ornith
      $8 #279 bench             39.06°C 🥵  966‰   ~7 used:2  [6]    source:ornith
      $9  #16 rhythm            38.95°C 🥵  965‰  ~49 used:32 [48]   source:ornith
     $10 #162 attack            36.84°C 🥵  947‰  ~26 used:11 [25]   source:ornith
     $11 #268 team              35.75°C 🥵  938‰   ~8 used:2  [7]    source:ornith
     $17 #267 score             31.94°C 😎  882‰  ~11 used:0  [10]   source:ornith
     $54  #71 urgency           19.28°C 🥶        ~53 used:0  [52]   source:ornith
    $284 #100 buoyancy          -0.08°C 🧊       ~284 used:0  [283]  source:ornith

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1749 🥳 68 ⏱️ 0:01:16.087091

🤔 69 attempts
📜 1 sessions
🫧 4 chat sessions
⁉️ 14 chat prompts
🤖 14 ornith-1.5:35b replies
🥵  3 😎 10 🥶 50 🧊  5

     $1 #69 robe          100.00°C 🥳 1000‰ ~64 used:0  [63]  source:ornith
     $2 #55 chignon        47.80°C 🥵  959‰  ~3 used:2  [2]   source:ornith
     $3 #60 voilette       47.02°C 🥵  952‰  ~1 used:1  [0]   source:ornith
     $4 #67 dentelle       45.25°C 🥵  920‰  ~2 used:0  [1]   source:ornith
     $5 #58 turban         40.32°C 😎  830‰  ~4 used:0  [3]   source:ornith
     $6 #45 coiffe         35.99°C 😎  643‰ ~10 used:3  [9]   source:ornith
     $7 #42 chapeau        35.57°C 😎  611‰ ~11 used:3  [10]  source:ornith
     $8 #51 béret          34.53°C 😎  547‰  ~5 used:0  [4]   source:ornith
     $9 #61 teinte         34.20°C 😎  525‰  ~6 used:0  [5]   source:ornith
    $10 #12 ombrelle       33.75°C 😎  505‰ ~13 used:11 [12]  source:ornith
    $11 #50 bonnet         30.30°C 😎  231‰  ~7 used:0  [6]   source:ornith
    $12 #48 galon          29.56°C 😎  142‰  ~8 used:0  [7]   source:ornith
    $15 #29 mignon         26.81°C 🥶       ~15 used:1  [14]  source:ornith
    $65 #21 abri           -0.31°C 🧊       ~65 used:0  [64]  source:ornith
