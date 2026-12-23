# 2026-12-24

- 🔗 spaceword.org 🧩 2026-12-23 🏁 score 2170 ranked 30.7% 82/267 ⏱️ 0:14:59.424829
- 🔗 wordgrid 🧩 #936 🟪 rarity:0.38 ⏱️ 0:04:06.412353
- 🔗 alfagok.diginaut.net 🧩 #782 🥳 28 ⏱️ 0:00:36.535963
- 🔗 alphaguess.com 🧩 #1249 🥳 32 ⏱️ 0:10:42.746213
- 🔗 dontwordle.com 🧩 #1675 🥳 6 ⏱️ 0:01:29.893740
- 🔗 dictionary.com hurdle 🧩 #1818 🥳 19 ⏱️ 0:04:08.596216
- 🔗 Quordle Classic 🧩 #1795 🥳 score:18 ⏱️ 0:01:37.561020
- 🔗 Octordle Classic 🧩 #1795 🥳 score:61 ⏱️ 0:01:52.551242
- 🔗 Sedecordle Classic 🧩 #1775 🥳 score:46 ⏱️ 0:03:08.433305
- 🔗 squareword.org 🧩 #1788 🥳 7 ⏱️ 0:02:07.208122
- 🔗 cemantle.certitudes.org 🧩 #1725 🥳 140 ⏱️ 0:04:20.240271
- 🔗 cemantix.certitudes.org 🧩 #1758 🥳 491 ⏱️ 0:30:13.129878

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







# [spaceword.org](spaceword.org) 🧩 2026-12-23 🏁 score 2170 ranked 30.7% 82/267 ⏱️ 0:14:59.424829

📜 4 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 82/267

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ N _ M A Q U I L A   
      J O K E _ _ _ _ A I   
      _ R A N C H O _ _ S   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #936 🟪 rarity:0.38 ⏱️ 0:04:06.412353

📜 2 sessions
🌌 🦄 🌌
🦄 🌌 🦄
🌌 🌌 🌌
Rarity: 0.38 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #782 🥳 28 ⏱️ 0:00:36.535963

🤔 28 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+2      [     2] -cijferig 
    @+49801  [ 49801] boks      q4  ? ␅
    @+49801  [ 49801] boks      q5  ? after
    @+74697  [ 74697] dc        q6  ? ␅
    @+74697  [ 74697] dc        q7  ? after
    @+80829  [ 80829] dijk      q10 ? ␅
    @+80829  [ 80829] dijk      q11 ? after
    @+81180  [ 81180] ding      q18 ? ␅
    @+81180  [ 81180] ding      q19 ? after
    @+81301  [ 81301] dip       q20 ? ␅
    @+81301  [ 81301] dip       q21 ? after
    @+81361  [ 81361] diplomeer q24 ? ␅
    @+81361  [ 81361] diplomeer q25 ? after
    @+81391  [ 81391] direct    q26 ? ␅
    @+81391  [ 81391] direct    q27 ? it
    @+81391  [ 81391] direct    done. it
    @+81426  [ 81426] directie  q22 ? ␅
    @+81426  [ 81426] directie  q23 ? before
    @+81559  [ 81559] dis       q16 ? ␅
    @+81559  [ 81559] dis       q17 ? before
    @+82345  [ 82345] dj        q14 ? ␅
    @+82345  [ 82345] dj        q15 ? before
    @+83935  [ 83935] donor     q12 ? ␅
    @+83935  [ 83935] donor     q13 ? before
    @+87155  [ 87155] draag     q8  ? ␅
    @+87155  [ 87155] draag     q9  ? before
    @+99671  [ 99671] ex        q2  ? ␅
    @+99671  [ 99671] ex        q3  ? before
    @+199620 [199620] lijk      q0  ? ␅
    @+199620 [199620] lijk      q1  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1249 🥳 32 ⏱️ 0:10:42.746213

🤔 32 attempts
📜 1 sessions

    @       [    0] aa      
    @+12254 [12254] bail    q8  ? ␅
    @+12254 [12254] bail    q9  ? after
    @+13801 [13801] be      q12 ? ␅
    @+13801 [13801] be      q13 ? after
    @+15813 [15813] bi      q14 ? ␅
    @+15813 [15813] bi      q15 ? after
    @+17076 [17076] bitch   q16 ? ␅
    @+17076 [17076] bitch   q17 ? after
    @+17391 [17391] blame   q20 ? ␅
    @+17391 [17391] blame   q21 ? after
    @+17551 [17551] blaw    q22 ? ␅
    @+17551 [17551] blaw    q23 ? after
    @+17633 [17633] blemish q24 ? ␅
    @+17633 [17633] blemish q25 ? az
    @+17633 [17633] blemish q26 ? ␅
    @+17633 [17633] blemish q27 ? after
    @+17670 [17670] bless   q28 ? ␅
    @+17670 [17670] bless   q29 ? after
    @+17689 [17689] blew    q30 ? ␅
    @+17689 [17689] blew    q31 ? it
    @+17689 [17689] blew    done. it
    @+17713 [17713] blin    q18 ? ␅
    @+17713 [17713] blin    q19 ? before
    @+18351 [18351] boat    q10 ? ␅
    @+18351 [18351] boat    q11 ? before
    @+24522 [24522] carabin q6  ? ␅
    @+24522 [24522] carabin q7  ? before
    @+49063 [49063] disturb q4  ? ␅
    @+49063 [49063] disturb q5  ? before
    @+98135 [98135] mac     q3  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1675 🥳 6 ⏱️ 0:01:29.893740

📜 1 sessions
💰 score: 7

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:EBBED n n n n n remain:5399
    ⬜⬜⬜⬜⬜ tried:JUGUM n n n n n remain:2792
    ⬜⬜⬜⬜⬜ tried:HALAL n n n n n remain:661
    ⬜⬜⬜⬜⬜ tried:KOOKY n n n n n remain:99
    ⬜🟨⬜⬜⬜ tried:FIXIT n m n n n remain:9
    ⬜⬜🟩🟩⬜ tried:SWISS n n Y Y n remain:1

    Undos used: 3

      1 words remaining
    x 7 unused letters
    = 7 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1818 🥳 19 ⏱️ 0:04:08.596216

📜 1 sessions
💰 score: 9700

    3/6
    LANES ⬜⬜⬜🟨⬜
    REFIT ⬜🟩⬜🟩⬜
    MEDIC 🟩🟩🟩🟩🟩
    6/6
    MEDIC ⬜🟨⬜⬜⬜
    STARE ⬜⬜🟨🟨🟨
    WAGER ⬜🟩⬜🟩🟩
    PAVER ⬜🟩⬜🟩🟩
    FLYBY ⬜⬜⬜🟨⬜
    BAKER 🟩🟩🟩🟩🟩
    4/6
    BAKER ⬜⬜⬜🟩🟨
    TIERS ⬜⬜🟨🟨⬜
    RULED 🟨🟩⬜🟩⬜
    PUREE 🟩🟩🟩🟩🟩
    4/6
    PUREE 🟩⬜⬜⬜⬜
    PINOT 🟩🟩⬜🟩🟩
    CELTS ⬜⬜⬜🟨⬜
    PIVOT 🟩🟩🟩🟩🟩
    Final 2/2
    PIVOT 🟩⬜⬜🟨🟨
    WHORE 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1795 🥳 score:18 ⏱️ 0:01:37.561020

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. CAUSE attempts:3 score:3
2. PANEL attempts:6 score:6
3. SCANT attempts:4 score:4
4. SPURN attempts:5 score:5

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1795 🥳 score:61 ⏱️ 0:01:52.551242

📜 1 sessions

Octordle Classic

1. FIZZY attempts:9 score:9
2. AUGUR attempts:5 score:5
3. FRITZ attempts:8 score:8
4. GLOOM attempts:6 score:6
5. AMAZE attempts:7 score:7
6. FROZE attempts:11 score:12
7. ADULT attempts:3 score:3
8. SLINK attempts:11 score:11

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1775 🥳 score:46 ⏱️ 0:03:08.433305

📜 1 sessions

Sedecordle Classic sedecordle.com

1. BLOKE attempts:13 score:1
2. QUASH attempts:14 score:3
3. PETAL attempts:10 score:1
4. SQUIB attempts:3 score:0
5. CHEER attempts:17 score:1
6. PINEY attempts:12 score:7
7. BADGE attempts:9 score:0
8. BRUTE attempts:4 score:9
9. CORER attempts:18 score:1
10. BROIL attempts:5 score:8
11. ISSUE attempts:15 score:1
12. SLEPT attempts:8 score:5
13. APRON attempts:7 score:0
14. PRICK attempts:16 score:7
15. ANGST attempts:11 score:1
16. PIXEL attempts:6 score:1

# [squareword.org](squareword.org) 🧩 #1788 🥳 7 ⏱️ 0:02:07.208122

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟨 🟩 🟨 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    L U P I N
    E V A D E
    A U G E R
    P L E A D
    S A D L Y

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1725 🥳 140 ⏱️ 0:04:20.240271

🤔 141 attempts
📜 1 sessions
🫧 7 chat sessions
⁉️ 29 chat prompts
🤖 29 dolphin3:latest replies
🥵   1 😎   7 🥶 120 🧊  12

      $1 #141 plot           100.00°C 🥳 1000‰ ~129 used:0  [128]  source:dolphin3
      $2 #137 scheme          36.54°C 🥵  973‰   ~1 used:7  [0]    source:dolphin3
      $3  #65 plan            29.48°C 😎  859‰   ~8 used:21 [7]    source:dolphin3
      $4  #81 sketch          27.42°C 😎  775‰   ~7 used:14 [6]    source:dolphin3
      $5 #120 schematic       25.99°C 😎  671‰   ~6 used:6  [5]    source:dolphin3
      $6  #93 project         23.99°C 😎  446‰   ~3 used:5  [2]    source:dolphin3
      $7  #83 concept         23.31°C 😎  337‰   ~4 used:5  [3]    source:dolphin3
      $8  #73 blueprint       22.71°C 😎  232‰   ~5 used:5  [4]    source:dolphin3
      $9 #127 idea            21.92°C 😎   62‰   ~2 used:4  [1]    source:dolphin3
     $10 #115 timeline        21.60°C 🥶        ~14 used:0  [13]   source:dolphin3
     $11  #75 strategy        21.35°C 🥶        ~15 used:0  [14]   source:dolphin3
     $12  #77 diagram         19.63°C 🥶        ~16 used:0  [15]   source:dolphin3
     $13  #87 development     18.81°C 🥶        ~17 used:0  [16]   source:dolphin3
    $130  #60 risk            -0.06°C 🧊       ~130 used:0  [129]  source:dolphin3

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1758 🥳 491 ⏱️ 0:30:13.129878

🤔 492 attempts
📜 1 sessions
🫧 31 chat sessions
⁉️ 142 chat prompts
🤖 92 llama3.2:latest replies
🤖 50 dolphin3:latest replies
🔥   3 🥵  24 😎 125 🥶 295 🧊  44

      $1 #492 crucial           100.00°C 🥳 1000‰ ~448 used:0  [447]  source:llama3.2
      $2 #332 enjeu              54.01°C 🔥  996‰  ~21 used:48 [20]   source:llama3.2
      $3 #243 préoccupation      47.01°C 🔥  992‰  ~22 used:50 [21]   source:llama3.2
      $4 #473 nécessité          46.92°C 🔥  991‰   ~1 used:5  [0]    source:llama3.2
      $5 #431 importance         46.03°C 🥵  987‰  ~23 used:6  [22]   source:llama3.2
      $6 #341 majeur             45.88°C 🥵  985‰  ~13 used:4  [12]   source:llama3.2
      $7 #348 difficile          45.11°C 🥵  983‰  ~14 used:4  [13]   source:llama3.2
      $8 #343 problème           44.89°C 🥵  982‰  ~15 used:4  [14]   source:llama3.2
      $9  #87 stratégique        44.48°C 🥵  980‰ ~151 used:70 [150]  source:dolphin3
     $10 #298 avenir             44.26°C 🥵  979‰  ~16 used:4  [15]   source:llama3.2
     $11 #447 problématique      44.11°C 🥵  978‰   ~5 used:3  [4]    source:llama3.2
     $29 #324 futur              35.02°C 😎  899‰  ~24 used:0  [23]   source:llama3.2
    $154 #282 tension            23.05°C 🥶       ~158 used:0  [157]  source:llama3.2
    $449  #10 école              -0.65°C 🧊       ~449 used:0  [448]  source:dolphin3
