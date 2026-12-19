# 2026-12-20

- 🔗 spaceword.org 🧩 2026-12-19 🏁 score 2168 ranked 52.3% 134/256 ⏱️ 5:43:46.785038
- 🔗 alfagok.diginaut.net 🧩 #778 🥳 52 ⏱️ 0:01:33.345494
- 🔗 alphaguess.com 🧩 #1245 🥳 32 ⏱️ 0:00:31.595843
- 🔗 cemantix.certitudes.org 🧩 #1754 🥳 155 ⏱️ 0:12:36.333207
- 🔗 cemantle.certitudes.org 🧩 #1721 🥳 61 ⏱️ 0:04:35.676201
- 🔗 dontwordle.com 🧩 #1671 🥳 6 ⏱️ 0:01:38.615045
- 🔗 dictionary.com hurdle 🧩 #1814 🥳 20 ⏱️ 0:03:04.823107
- 🔗 Quordle Classic 🧩 #1791 🥳 score:20 ⏱️ 0:01:22.037205
- 🔗 Octordle Classic 🧩 #1791 🥳 score:59 ⏱️ 0:01:55.433517
- 🔗 Sedecordle Classic 🧩 #1771 🥳 score:54 ⏱️ 0:02:31.591227
- 🔗 squareword.org 🧩 #1784 🥳 7 ⏱️ 0:01:55.970706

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



# [spaceword.org](spaceword.org) 🧩 2026-12-19 🏁 score 2168 ranked 52.3% 134/256 ⏱️ 5:43:46.785038

📜 2 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 134/256

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ A L _ _ O _ _ V _   
      _ R A M J E T _ A _   
      _ C H O O S I E R _   
      _ O _ _ _ _ X _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #778 🥳 52 ⏱️ 0:01:33.345494

🤔 52 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+199620 [199620] lijk      q0  ? ␅
    @+199620 [199620] lijk      q1  ? after
    @+199620 [199620] lijk      q2  ? ␅
    @+199620 [199620] lijk      q3  ? after
    @+199620 [199620] lijk      q4  ? ␅
    @+199620 [199620] lijk      q5  ? after
    @+199620 [199620] lijk      q6  ? ␅
    @+199620 [199620] lijk      q7  ? after
    @+199620 [199620] lijk      q8  ? ␅
    @+199620 [199620] lijk      q9  ? after
    @+224497 [224497] moord     q14 ? ␅
    @+224497 [224497] moord     q15 ? after
    @+230417 [230417] neer      q18 ? ␅
    @+230417 [230417] neer      q19 ? after
    @+230799 [230799] nefriet   q26 ? ␅
    @+230799 [230799] nefriet   q27 ? after
    @+230802 [230802] neg       q34 ? ␅
    @+230802 [230802] neg       q35 ? after
    @+230804 [230804] negatief  q42 ? ␅
    @+230804 [230804] negatief  q43 ? 🧩 Puzzel #778
    @+230804 [230804] negatief  q44 ? ␅
    @+230804 [230804] negatief  q45 ? 🤔 18 gokken
    @+230804 [230804] negatief  q46 ? ␅
    @+230804 [230804] negatief  q47 ? ⏱️ 46s
    @+230804 [230804] negatief  q48 ? ␅
    @+230804 [230804] negatief  q49 ? 🔗 alfagok.diginaut.net
    @+230804 [230804] negatief  q50 ? ␅
    @+230804 [230804] negatief  q51 ? it
    @+230804 [230804] negatief  done. it
    @+230805 [230805] negatiefs q41 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1245 🥳 32 ⏱️ 0:00:31.595843

🤔 32 attempts
📜 1 sessions

    @       [    0] aa           
    @+49063 [49063] disturb      q4  ? ␅
    @+49063 [49063] disturb      q5  ? after
    @+73593 [73593] guide        q6  ? ␅
    @+73593 [73593] guide        q7  ? after
    @+74293 [74293] hack         q16 ? ␅
    @+74293 [74293] hack         q17 ? after
    @+74373 [74373] haem         q20 ? ␅
    @+74373 [74373] haem         q21 ? after
    @+74487 [74487] haft         q22 ? ␅
    @+74487 [74487] haft         q23 ? after
    @+74505 [74505] hag          q24 ? ␅
    @+74505 [74505] hag          q25 ? after
    @+74552 [74552] hagiographic q26 ? ␅
    @+74552 [74552] hagiographic q27 ? after
    @+74573 [74573] hah          q28 ? ␅
    @+74573 [74573] hah          q29 ? after
    @+74586 [74586] hail         q30 ? ␅
    @+74586 [74586] hail         q31 ? it
    @+74586 [74586] hail         done. it
    @+74599 [74599] hair         q18 ? ␅
    @+74599 [74599] hair         q19 ? before
    @+75035 [75035] hand         q14 ? ␅
    @+75035 [75035] hand         q15 ? before
    @+76555 [76555] heft         q12 ? ␅
    @+76555 [76555] heft         q13 ? before
    @+79531 [79531] hos          q10 ? ␅
    @+79531 [79531] hos          q11 ? before
    @+85486 [85486] ins          q8  ? ␅
    @+85486 [85486] ins          q9  ? before
    @+98135 [98135] mac          q3  ? before

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1754 🥳 155 ⏱️ 0:12:36.333207

🤔 156 attempts
📜 1 sessions
🫧 12 chat sessions
⁉️ 54 chat prompts
🤖 54 MichelRosselli/apertus-v1.1:latest replies
😱   1 🥵   2 😎  15 🥶 122 🧊  15

      $1 #156 chimique         100.00°C 🥳 1000‰ ~141 used:0  [140]  source:MichelRosselli
      $2  #69 biologique        59.28°C 😱  999‰   ~1 used:73 [0]    source:MichelRosselli
      $3 #109 biodégradation    51.02°C 🥵  973‰  ~14 used:23 [13]   source:MichelRosselli
      $4 #139 bioconversion     46.57°C 🥵  906‰   ~2 used:8  [1]    source:MichelRosselli
      $5 #120 bioaccumulation   46.18°C 😎  891‰  ~16 used:4  [15]   source:MichelRosselli
      $6  #80 organique         44.57°C 😎  851‰  ~17 used:10 [16]   source:MichelRosselli
      $7 #140 bioréacteur       40.83°C 😎  662‰   ~3 used:1  [2]    source:MichelRosselli
      $8 #114 bioénergétique    40.72°C 😎  654‰  ~15 used:3  [14]   source:MichelRosselli
      $9 #128 microorganisme    40.68°C 😎  646‰  ~10 used:2  [9]    source:MichelRosselli
     $10 #129 décomposeur       40.13°C 😎  617‰   ~4 used:0  [3]    source:MichelRosselli
     $11 #127 dégradable        40.01°C 😎  607‰   ~5 used:0  [4]    source:MichelRosselli
     $12 #144 thermique         38.85°C 😎  517‰   ~6 used:0  [5]    source:MichelRosselli
     $20 #111 biologiquement    33.72°C 🥶        ~24 used:0  [23]   source:MichelRosselli
    $142  #11 montagne          -1.35°C 🧊       ~142 used:0  [141]  source:MichelRosselli

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1721 🥳 61 ⏱️ 0:04:35.676201

🤔 62 attempts
📜 1 sessions
🫧 4 chat sessions
⁉️ 18 chat prompts
🤖 18 MichelRosselli/apertus-v1.1:latest replies
😱  1 🔥  5 🥵  9 😎 13 🥶 33

     $1 #62 monster     100.00°C 🥳 1000‰ ~62 used:0  [61]  source:MichelRosselli
     $2 #33 monstrous    69.34°C 😱  999‰  ~3 used:18 [2]   source:MichelRosselli
     $3 #56 beast        65.79°C 🔥  998‰  ~4 used:3  [3]   source:MichelRosselli
     $4 #59 demon        61.38°C 🔥  997‰  ~1 used:0  [0]   source:MichelRosselli
     $5 #31 gigantic     53.84°C 🔥  996‰  ~6 used:9  [5]   source:MichelRosselli
     $6 #50 creature     52.93°C 🔥  994‰  ~5 used:3  [4]   source:MichelRosselli
     $7 #47 fearsome     49.12°C 🔥  990‰  ~2 used:1  [1]   source:MichelRosselli
     $8 #25 gargantuan   48.50°C 🥵  989‰ ~14 used:2  [13]  source:MichelRosselli
     $9 #54 goliath      48.42°C 🥵  988‰  ~7 used:0  [6]   source:MichelRosselli
    $10 #57 behemoth     47.77°C 🥵  985‰  ~8 used:0  [7]   source:MichelRosselli
    $11 #60 dragon       47.09°C 🥵  982‰  ~9 used:0  [8]   source:MichelRosselli
    $12 #40 hideous      42.41°C 🥵  949‰ ~10 used:0  [9]   source:MichelRosselli
    $17 #14 big          38.22°C 😎  876‰ ~27 used:4  [26]  source:MichelRosselli
    $30 #38 formidable   28.55°C 🥶       ~29 used:0  [28]  source:MichelRosselli

# [dontwordle.com](dontwordle.com) 🧩 #1671 🥳 6 ⏱️ 0:01:38.615045

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:SHOOS n n n n n remain:4090
    ⬜⬜⬜⬜⬜ tried:MAMMA n n n n n remain:1641
    ⬜⬜⬜⬜⬜ tried:DEKED n n n n n remain:328
    ⬜⬜⬜⬜⬜ tried:CUTUP n n n n n remain:61
    ⬜🟩⬜⬜⬜ tried:GRRRL n Y n n n remain:2
    ⬜🟩🟩⬜⬜ tried:FRIZZ n Y Y n n remain:1

    Undos used: 4

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1814 🥳 20 ⏱️ 0:03:04.823107

📜 1 sessions
💰 score: 9600

    4/6
    TARES 🟨⬜⬜⬜⬜
    INGOT 🟨🟨⬜⬜🟨
    MINTY ⬜🟩🟨🟩🟩
    NIFTY 🟩🟩🟩🟩🟩
    4/6
    NIFTY ⬜⬜⬜⬜⬜
    PARES ⬜🟨⬜⬜⬜
    DOLMA ⬜🟩🟨⬜🟩
    KOALA 🟩🟩🟩🟩🟩
    5/6
    KOALA ⬜⬜🟩⬜⬜
    HEARD ⬜🟨🟩🟨⬜
    TRACE ⬜🟩🟩⬜🟩
    GRAPE 🟩🟩🟩⬜🟩
    GRAVE 🟩🟩🟩🟩🟩
    5/6
    GRAVE ⬜⬜🟩⬜🟩
    SKATE 🟩⬜🟩⬜🟩
    SHAPE 🟩🟩🟩⬜🟩
    ALMUD 🟨🟨⬜⬜⬜
    SHALE 🟩🟩🟩🟩🟩
    Final 2/2
    PERIL ⬜🟨🟨🟨🟨
    IDLER 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1791 🥳 score:20 ⏱️ 0:01:22.037205

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. DUSKY attempts:5 score:5
2. ROAST attempts:3 score:3
3. OLDER attempts:4 score:4
4. MUMMY attempts:8 score:8

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1791 🥳 score:59 ⏱️ 0:01:55.433517

📜 1 sessions

Octordle Classic

1. TRACK attempts:9 score:9
2. PAPER attempts:11 score:11
3. THIEF attempts:3 score:3
4. BENCH attempts:7 score:7
5. DECRY attempts:8 score:8
6. SEWER attempts:6 score:6
7. AGLOW attempts:5 score:5
8. CURSE attempts:10 score:10

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1771 🥳 score:54 ⏱️ 0:02:31.591227

📜 1 sessions

Sedecordle Classic sedecordle.com

1. SALLY attempts:15 score:1
2. HORSE attempts:3 score:5
3. HIPPO attempts:14 score:1
4. MUDDY attempts:12 score:4
5. CRATE attempts:8 score:0
6. AMASS attempts:17 score:8
7. AMISS attempts:6 score:0
8. STRAY attempts:11 score:6
9. ADMIT attempts:9 score:0
10. CLONE attempts:4 score:9
11. WAXEN attempts:16 score:1
12. AUNTY attempts:7 score:6
13. FLEET attempts:17 score:1
14. PLANT attempts:10 score:7
15. TRICK attempts:5 score:0
16. DROOP attempts:13 score:5

# [squareword.org](squareword.org) 🧩 #1784 🥳 7 ⏱️ 0:01:55.970706

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S P I N S
    C A N O E
    A G L O W
    L E A S E
    D R Y E R
