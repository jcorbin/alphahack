# 2026-12-18

- 🔗 alfagok.diginaut.net 🧩 #776 🥳 32 ⏱️ 0:00:44.664442
- 🔗 alphaguess.com 🧩 #1243 🥳 38 ⏱️ 0:00:41.209471
- 🔗 dontwordle.com 🧩 #1669 🥳 6 ⏱️ 0:01:25.115430
- 🔗 dictionary.com hurdle 🧩 #1812 🥳 20 ⏱️ 0:02:39.426360
- 🔗 Quordle Classic 🧩 #1789 🥳 score:28 ⏱️ 0:01:44.392438
- 🔗 Octordle Classic 🧩 #1789 🥳 score:53 ⏱️ 0:02:35.420685
- 🔗 Sedecordle Classic 🧩 #1769 🥳 score:40 ⏱️ 0:03:04.565079
- 🔗 squareword.org 🧩 #1782 🥳 8 ⏱️ 0:02:06.985464
- 🔗 cemantle.certitudes.org 🧩 #1719 🥳 27 ⏱️ 0:00:52.580488
- 🔗 cemantix.certitudes.org 🧩 #1752 🥳 264 ⏱️ 0:06:44.274851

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

# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #776 🥳 32 ⏱️ 0:00:44.664442

🤔 32 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+1      [     1] &-tekens  
    @+2      [     2] -cijferig 
    @+3      [     3] -e-mail   
    @+199620 [199620] lijk      q0  ? ␅
    @+199620 [199620] lijk      q1  ? after
    @+199620 [199620] lijk      q2  ? ␅
    @+199620 [199620] lijk      q3  ? after
    @+299495 [299495] schroot   q4  ? ␅
    @+299495 [299495] schroot   q5  ? after
    @+349274 [349274] vakantie  q6  ? ␅
    @+349274 [349274] vakantie  q7  ? after
    @+350084 [350084] van       q14 ? ␅
    @+350084 [350084] van       q15 ? after
    @+350192 [350192] vangst    q20 ? ␅
    @+350192 [350192] vangst    q21 ? after
    @+350250 [350250] vanuit    q30 ? ␅
    @+350250 [350250] vanuit    q31 ? it
    @+350250 [350250] vanuit    done. it
    @+350304 [350304] varia     q18 ? ␅
    @+350304 [350304] varia     q19 ? before
    @+350536 [350536] vast      q16 ? ␅
    @+350536 [350536] vast      q17 ? before
    @+351026 [351026] vecht     q12 ? ␅
    @+351026 [351026] vecht     q13 ? before
    @+352834 [352834] ver       q10 ? ␅
    @+352834 [352834] ver       q11 ? before
    @+374004 [374004] vrij      q8  ? ␅
    @+374004 [374004] vrij      q9  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1243 🥳 38 ⏱️ 0:00:41.209471

🤔 38 attempts
📜 1 sessions

    @        [     0] aa          
    @+98136  [ 98136] mac         q0  ? ␅
    @+98136  [ 98136] mac         q1  ? after
    @+98136  [ 98136] mac         q2  ? ␅
    @+98136  [ 98136] mac         q3  ? after
    @+147296 [147296] rho         q4  ? ␅
    @+147296 [147296] rho         q5  ? after
    @+159578 [159578] slug        q8  ? ␅
    @+159578 [159578] slug        q9  ? after
    @+161106 [161106] sole        q14 ? ␅
    @+161106 [161106] sole        q15 ? after
    @+161269 [161269] solo        q20 ? ␅
    @+161269 [161269] solo        q21 ? after
    @+161340 [161340] soma        q22 ? ␅
    @+161340 [161340] soma        q23 ? after
    @+161380 [161380] some        q24 ? ␅
    @+161380 [161380] some        q25 ? after
    @+161387 [161387] someones    q30 ? ␅
    @+161387 [161387] someones    q31 ? after
    @+161388 [161388] someplace   q36 ? ␅
    @+161388 [161388] someplace   q37 ? it
    @+161388 [161388] someplace   done. it
    @+161389 [161389] someplaces  q34 ? ␅
    @+161389 [161389] someplaces  q35 ? before
    @+161390 [161390] somersault  q32 ? ␅
    @+161390 [161390] somersault  q33 ? before
    @+161394 [161394] somerset    q28 ? ␅
    @+161394 [161394] somerset    q29 ? before
    @+161411 [161411] somewhither q26 ? ␅
    @+161411 [161411] somewhither q27 ? before
    @+161442 [161442] son         q19 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1669 🥳 6 ⏱️ 0:01:25.115430

📜 1 sessions
💰 score: 7

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:SEXES n n n n n remain:3586
    ⬜⬜⬜⬜⬜ tried:TOROT n n n n n remain:1072
    ⬜⬜⬜⬜⬜ tried:YUKKY n n n n n remain:374
    ⬜⬜⬜🟩⬜ tried:BIFID n n n Y n remain:27
    🟨⬜⬜🟩⬜ tried:ACMIC m n n Y n remain:4
    🟩🟨⬜🟩🟩 tried:PAVIN Y m n Y Y remain:1

    Undos used: 2

      1 words remaining
    x 7 unused letters
    = 7 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1812 🥳 20 ⏱️ 0:02:39.426360

📜 1 sessions
💰 score: 9600

    6/6
    ESCAR 🟨⬜⬜⬜⬜
    LIMED ⬜⬜⬜🟩🟩
    TOPED ⬜⬜⬜🟩🟩
    YUKED ⬜🟨⬜🟩🟩
    UNFED 🟩🟩⬜🟩🟩
    UNWED 🟩🟩🟩🟩🟩
    4/6
    UNWED ⬜⬜⬜🟩⬜
    ROLES ⬜⬜⬜🟩⬜
    CAGEY ⬜🟩⬜🟩🟨
    PAYEE 🟩🟩🟩🟩🟩
    4/6
    PAYEE ⬜🟨⬜⬜⬜
    LIARS ⬜🟨🟩⬜⬜
    CHAIN ⬜⬜🟩🟩🟩
    AGAIN 🟩🟩🟩🟩🟩
    5/6
    AGAIN 🟨⬜⬜⬜⬜
    STEAL ⬜⬜⬜🟩⬜
    CROAK ⬜🟨🟨🟩⬜
    FORAY ⬜🟩🟩🟩🟩
    MORAY 🟩🟩🟩🟩🟩
    Final 1/2
    OVERT 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1789 🥳 score:28 ⏱️ 0:01:44.392438

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. LEERY attempts:5 score:5
2. LOOPY attempts:6 score:6
3. BITTY attempts:8 score:8
4. BAKER attempts:7 score:9

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1789 🥳 score:53 ⏱️ 0:02:35.420685

📜 1 sessions

Octordle Classic

1. STORE attempts:6 score:6
2. CRUMB attempts:9 score:9
3. SNEAK attempts:11 score:11
4. TASTY attempts:7 score:7
5. SLANG attempts:4 score:4
6. TROLL attempts:8 score:8
7. THONG attempts:5 score:5
8. PULSE attempts:3 score:3

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1769 🥳 score:40 ⏱️ 0:03:04.565079

📜 2 sessions

Sedecordle Classic sedecordle.com

1. BASIC attempts:10 score:1
2. TAUNT attempts:21 score:0
3. PADDY attempts:13 score:1
4. POUTY attempts:11 score:3
5. LATER attempts:3 score:0
6. HEART attempts:5 score:3
7. BENCH attempts:6 score:0
8. FRILL attempts:18 score:6
9. SLOPE attempts:9 score:0
10. ETHIC attempts:14 score:9
11. REBUT attempts:4 score:0
12. SPIKE attempts:12 score:4
13. RALLY attempts:16 score:1
14. SCAMP attempts:7 score:6
15. SPELL attempts:15 score:1
16. SNORT attempts:8 score:5

# [squareword.org](squareword.org) 🧩 #1782 🥳 8 ⏱️ 0:02:06.985464

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟩 🟨 🟩 🟩
    🟩 🟩 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    M A T E D
    A B O D E
    R A N G E
    S T E E D
    H E R D S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1719 🥳 27 ⏱️ 0:00:52.580488

🤔 28 attempts
📜 1 sessions
🫧 2 chat sessions
⁉️ 4 chat prompts
🤖 4 qwen4:latest replies
😎  3 🥶 21 🧊  3

     $1 #28 loop         100.00°C 🥳 1000‰ ~25 used:0 [24]  source:qwen4
     $2 #22 chute         31.18°C 😎  876‰  ~1 used:0 [0]   source:qwen4
     $3 #18 ripcord       28.27°C 😎  701‰  ~2 used:1 [1]   source:qwen4
     $4 #27 line          27.37°C 😎  621‰  ~3 used:0 [2]   source:qwen4
     $5 #19 bag           23.25°C 🥶        ~6 used:0 [5]   source:qwen4
     $6  #3 parachute     20.56°C 🥶        ~4 used:3 [3]   source:qwen4
     $7 #11 harness       19.63°C 🥶        ~5 used:2 [4]   source:qwen4
     $8 #26 leg           18.09°C 🥶        ~7 used:0 [6]   source:qwen4
     $9  #5 quantum       18.05°C 🥶        ~8 used:0 [7]   source:qwen4
    $10 #10 base          16.08°C 🥶        ~9 used:0 [8]   source:qwen4
    $11 #16 container     15.59°C 🥶       ~10 used:0 [9]   source:qwen4
    $12  #1 algorithm     14.15°C 🥶       ~11 used:0 [10]  source:qwen4
    $13 #24 cutaway       14.05°C 🥶       ~12 used:0 [11]  source:qwen4
    $26  #8 velvet        -0.13°C 🧊       ~26 used:0 [25]  source:qwen4

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1752 🥳 264 ⏱️ 0:06:44.274851

🤔 265 attempts
📜 1 sessions
🫧 11 chat sessions
⁉️ 51 chat prompts
🤖 51 qwen4:latest replies
🥵   5 😎  34 🥶 187 🧊  38

      $1 #265 rejet             100.00°C 🥳 1000‰ ~227 used:0  [226]  source:qwen4
      $2 #250 élimination        36.61°C 🥵  980‰   ~1 used:6  [0]    source:qwen4
      $3  #77 mesure             34.73°C 🥵  967‰  ~37 used:41 [36]   source:qwen4
      $4 #229 limitation         33.81°C 🥵  952‰  ~25 used:11 [24]   source:qwen4
      $5 #227 exclusion          32.48°C 🥵  921‰   ~2 used:10 [1]    source:qwen4
      $6  #84 systématique       32.02°C 🥵  904‰  ~26 used:20 [25]   source:qwen4
      $7 #196 traitement         31.17°C 😎  879‰  ~34 used:3  [33]   source:qwen4
      $8 #150 exigence           29.90°C 😎  821‰  ~35 used:3  [34]   source:qwen4
      $9 #162 norme              29.73°C 😎  812‰  ~27 used:2  [26]   source:qwen4
     $10 #234 réduction          29.33°C 😎  801‰   ~3 used:0  [2]    source:qwen4
     $11 #184 prescription       29.30°C 😎  799‰  ~28 used:2  [27]   source:qwen4
     $12 #180 limite             28.88°C 😎  771‰  ~29 used:2  [28]   source:qwen4
     $41 #254 suppression        22.27°C 🥶        ~43 used:0  [42]   source:qwen4
    $228  #75 espionnage         -0.64°C 🧊       ~228 used:0  [227]  source:qwen4
