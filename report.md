# 2026-12-25

- 🔗 spaceword.org 🧩 2026-12-24 🏁 score 2170 ranked 33.6% 86/256 ⏱️ 0:06:50.099298
- 🔗 wordgrid 🧩 #937 🟪 rarity:0.17 ⏱️ 0:02:17.322013
- 🔗 alfagok.diginaut.net 🧩 #783 🥳 26 ⏱️ 0:00:34.317679
- 🔗 alphaguess.com 🧩 #1250 🥳 28 ⏱️ 0:00:30.672431
- 🔗 dontwordle.com 🧩 #1676 🥳 6 ⏱️ 0:01:40.050524
- 🔗 dictionary.com hurdle 🧩 #1819 🥳 16 ⏱️ 0:02:20.793150
- 🔗 Quordle Classic 🧩 #1796 🥳 score:26 ⏱️ 0:01:23.245039
- 🔗 Octordle Classic 🧩 #1796 🥳 score:54 ⏱️ 0:01:33.887091
- 🔗 Sedecordle Classic 🧩 #1776 🥳 score:44 ⏱️ 0:02:26.092441
- 🔗 squareword.org 🧩 #1789 🥳 8 ⏱️ 0:02:09.762632
- 🔗 cemantle.certitudes.org 🧩 #1726 🥳 188 ⏱️ 0:17:03.488949
- 🔗 cemantix.certitudes.org 🧩 #1759 🥳 161 ⏱️ 0:00:52.869677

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








# [spaceword.org](spaceword.org) 🧩 2026-12-24 🏁 score 2170 ranked 33.6% 86/256 ⏱️ 0:06:50.099298

📜 2 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 86/256

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ S A F E S _ _   
      _ _ _ _ N O _ E _ _   
      _ _ _ C O Z _ V _ _   
      _ _ _ _ X I _ _ _ _   
      _ _ _ G I E N _ _ _   
      _ _ _ O A R _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #937 🟪 rarity:0.17 ⏱️ 0:02:17.322013

📜 2 sessions
🌌 🌌 🌌
🌌 🦄 🦄
🌌 🦄 🦄
Rarity: 0.17 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #783 🥳 26 ⏱️ 0:00:34.317679

🤔 26 attempts
📜 1 sessions

    @        [     0] &-teken      
    @+1      [     1] &-tekens     
    @+2      [     2] -cijferig    
    @+3      [     3] -e-mail      
    @+199620 [199620] lijk         q0  ? ␅
    @+199620 [199620] lijk         q1  ? after
    @+199620 [199620] lijk         q2  ? ␅
    @+199620 [199620] lijk         q3  ? after
    @+224497 [224497] moord        q8  ? ␅
    @+224497 [224497] moord        q9  ? after
    @+236985 [236985] om           q10 ? ␅
    @+236985 [236985] om           q11 ? after
    @+243232 [243232] ont          q12 ? ␅
    @+243232 [243232] ont          q13 ? after
    @+246363 [246363] onze         q14 ? ␅
    @+246363 [246363] onze         q15 ? after
    @+246838 [246838] oorlog       q18 ? ␅
    @+246838 [246838] oorlog       q19 ? after
    @+247189 [247189] oorverdovend q20 ? ␅
    @+247189 [247189] oorverdovend q21 ? after
    @+247204 [247204] oorzaak      q24 ? ␅
    @+247204 [247204] oorzaak      q25 ? it
    @+247204 [247204] oorzaak      done. it
    @+247219 [247219] oost         q22 ? ␅
    @+247219 [247219] oost         q23 ? before
    @+247544 [247544] op           q16 ? ␅
    @+247544 [247544] op           q17 ? before
    @+249514 [249514] opi          q6  ? ␅
    @+249514 [249514] opi          q7  ? before
    @+299493 [299493] schroot      q4  ? ␅
    @+299493 [299493] schroot      q5  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1250 🥳 28 ⏱️ 0:00:30.672431

🤔 28 attempts
📜 1 sessions

    @       [    0] aa       
    @+2     [    2] aahed    
    @+49063 [49063] disturb  q4  ? ␅
    @+49063 [49063] disturb  q5  ? after
    @+73593 [73593] guide    q6  ? ␅
    @+73593 [73593] guide    q7  ? after
    @+76555 [76555] heft     q12 ? ␅
    @+76555 [76555] heft     q13 ? after
    @+78035 [78035] hip      q14 ? ␅
    @+78035 [78035] hip      q15 ? after
    @+78654 [78654] hom      q16 ? ␅
    @+78654 [78654] hom      q17 ? after
    @+78993 [78993] hon      q18 ? ␅
    @+78993 [78993] hon      q19 ? after
    @+79248 [79248] hop      q20 ? ␅
    @+79248 [79248] hop      q21 ? after
    @+79315 [79315] horizon  q24 ? ␅
    @+79315 [79315] horizon  q25 ? after
    @+79336 [79336] horn     q26 ? ␅
    @+79336 [79336] horn     q27 ? it
    @+79336 [79336] horn     done. it
    @+79390 [79390] horologe q22 ? ␅
    @+79390 [79390] horologe q23 ? before
    @+79531 [79531] hos      q10 ? ␅
    @+79531 [79531] hos      q11 ? before
    @+85486 [85486] ins      q8  ? ␅
    @+85486 [85486] ins      q9  ? before
    @+98135 [98135] mac      q0  ? ␅
    @+98135 [98135] mac      q1  ? after
    @+98135 [98135] mac      q2  ? ␅
    @+98135 [98135] mac      q3  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1676 🥳 6 ⏱️ 0:01:40.050524

📜 1 sessions
💰 score: 5

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:VERVE n n n n n remain:5059
    ⬜⬜⬜⬜⬜ tried:JAMMY n n n n n remain:1572
    ⬜⬜⬜⬜⬜ tried:SWISS n n n n n remain:201
    ⬜⬜⬜⬜⬜ tried:PHPHT n n n n n remain:70
    ⬜⬜🟩⬜⬜ tried:CLUCK n n Y n n remain:2
    ⬜🟩🟩🟩🟩 tried:FOUND n Y Y Y Y remain:1

    Undos used: 5

      1 words remaining
    x 5 unused letters
    = 5 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1819 🥳 16 ⏱️ 0:02:20.793150

📜 1 sessions
💰 score: 10000

    4/6
    SPEAR ⬜⬜⬜🟩⬜
    TONAL ⬜⬜⬜🟩⬜
    UMIAK ⬜⬜⬜🟩🟩
    KAYAK 🟩🟩🟩🟩🟩
    3/6
    KAYAK ⬜⬜⬜⬜⬜
    LIONS ⬜⬜🟩🟨⬜
    CROWN 🟩🟩🟩🟩🟩
    2/6
    CROWN 🟩🟩⬜⬜⬜
    CRUST 🟩🟩🟩🟩🟩
    5/6
    CRUST ⬜⬜⬜⬜🟨
    OFTEN ⬜⬜🟨⬜⬜
    MALTY ⬜⬜🟨🟩⬜
    BLITZ ⬜🟩🟩🟩🟩
    GLITZ 🟩🟩🟩🟩🟩
    Final 2/2
    BLOCK ⬜🟩🟩🟩🟩
    FLOCK 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1796 🥳 score:26 ⏱️ 0:01:23.245039

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. PLUMP attempts:6 score:6
2. AWARD attempts:5 score:5
3. DROVE attempts:8 score:8
4. CRICK attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1796 🥳 score:54 ⏱️ 0:01:33.887091

📜 1 sessions

Octordle Classic

1. UDDER attempts:11 score:11
2. CLAIM attempts:6 score:6
3. LYING attempts:8 score:8
4. CAMEO attempts:3 score:3
5. PSALM attempts:4 score:4
6. SCONE attempts:7 score:7
7. SWIFT attempts:10 score:10
8. SPOKE attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1776 🥳 score:44 ⏱️ 0:02:26.092441

📜 1 sessions

Sedecordle Classic sedecordle.com

1. SPEAR attempts:13 score:1
2. MADLY attempts:11 score:3
3. BLAZE attempts:16 score:1
4. COWER attempts:14 score:6
5. GRAVY attempts:4 score:0
6. EXERT attempts:15 score:4
7. MACHO attempts:10 score:1
8. ROACH attempts:8 score:0
9. BOUND attempts:17 score:1
10. NOVEL attempts:3 score:7
11. SEGUE attempts:6 score:0
12. FIERY attempts:7 score:6
13. COUGH attempts:9 score:0
14. SCOUR attempts:12 score:9
15. VALUE attempts:5 score:0
16. SPORE attempts:17 score:5

# [squareword.org](squareword.org) 🧩 #1789 🥳 8 ⏱️ 0:02:09.762632

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟩 🟩 🟨
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S C R A P
    A R O M A
    H O M E R
    I N A N E
    B E N D S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1726 🥳 188 ⏱️ 0:17:03.488949

🤔 189 attempts
📜 1 sessions
🫧 15 chat sessions
⁉️ 42 chat prompts
🤖 10 glm-5.3-flash:cloud replies
🤖 32 mistral-5-nano:latest replies
🥵   8 😎  38 🥶 134 🧊   8

      $1 #189 warranty        100.00°C 🥳 1000‰ ~181 used:0  [180]  source:glm    
      $2 #162 repair           36.76°C 🥵  986‰   ~5 used:6  [4]    source:glm    
      $3 #170 serviceability   33.87°C 🥵  973‰   ~1 used:1  [0]    source:glm    
      $4  #94 gasket           33.07°C 🥵  965‰  ~45 used:28 [44]   source:mistral
      $5 #125 maintenance      31.63°C 🥵  943‰   ~6 used:7  [5]    source:mistral
      $6 #112 corrosion        31.18°C 🥵  937‰   ~4 used:5  [3]    source:mistral
      $7 #111 automotive       29.98°C 🥵  917‰   ~2 used:4  [1]    source:mistral
      $8 #115 installation     29.97°C 🥵  916‰   ~3 used:4  [2]    source:mistral
      $9  #73 waterproof       29.76°C 🥵  907‰   ~7 used:10 [6]    source:mistral
     $10  #82 waterproofing    29.01°C 😎  892‰   ~8 used:1  [7]    source:mistral
     $11 #187 troubleshoot     28.81°C 😎  889‰   ~9 used:0  [8]    source:glm    
     $12  #92 vinyl            28.01°C 😎  862‰  ~10 used:0  [9]    source:mistral
     $48  #83 watertight       19.88°C 🥶        ~51 used:0  [50]   source:mistral
    $182 #180 wrenching        -0.24°C 🧊       ~182 used:0  [181]  source:glm    

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1759 🥳 161 ⏱️ 0:00:52.869677

🤔 162 attempts
📜 1 sessions
🫧 5 chat sessions
⁉️ 18 chat prompts
🤖 18 glm-5.3-flash:cloud replies
😱   1 🔥   1 🥵   5 😎  24 🥶 101 🧊  29

      $1 #162 phrase          100.00°C 🥳 1000‰ ~133 used:0 [132]  source:glm
      $2 #160 mot              61.55°C 😱  999‰   ~1 used:0 [0]    source:glm
      $3 #156 syllabe          57.40°C 🔥  997‰   ~2 used:1 [1]    source:glm
      $4 #139 allitération     48.68°C 🥵  981‰   ~3 used:0 [2]    source:glm
      $5 #140 assonance        48.28°C 🥵  979‰   ~4 used:0 [3]    source:glm
      $6 #110 strophe          44.01°C 🥵  941‰   ~6 used:6 [5]    source:glm
      $7 #108 poème            42.75°C 🥵  925‰   ~7 used:6 [6]    source:glm
      $8 #126 hémistiche       42.34°C 🥵  911‰   ~5 used:3 [4]    source:glm
      $9 #137 verset           41.18°C 😎  887‰   ~8 used:0 [7]    source:glm
     $10  #70 couplet          39.89°C 😎  855‰  ~30 used:4 [29]   source:glm
     $11 #150 scansion         38.55°C 😎  816‰   ~9 used:0 [8]    source:glm
     $12 #123 tercet           38.51°C 😎  811‰  ~10 used:0 [9]    source:glm
     $33  #57 plume            27.21°C 🥶        ~35 used:0 [34]   source:glm
    $134  #20 rainette         -0.23°C 🧊       ~134 used:0 [133]  source:glm
