# 2026-12-22

- 🔗 spaceword.org 🧩 2026-12-21 🏁 score 2170 ranked 35.1% 100/285 ⏱️ 3:29:24.314650
- 🔗 wordgrid 🧩 #934 🟪 rarity:0.22 ⏱️ 0:03:48.773254
- 🔗 alphaguess.com 🧩 #1247 🥳 30 ⏱️ 0:00:45.840923
- 🔗 alfagok.diginaut.net 🧩 #780 🥳 40 ⏱️ 0:00:49.641406
- 🔗 dictionary.com hurdle 🧩 #1816 🥳 15 ⏱️ 0:02:18.250659
- 🔗 dontwordle.com 🧩 #1673 😳 6 ⏱️ 0:03:33.160505
- 🔗 Quordle Classic 🧩 #1793 🥳 score:28 ⏱️ 0:01:43.767435
- 🔗 Octordle Classic 🧩 #1793 🥳 score:54 ⏱️ 0:01:32.891423
- 🔗 Sedecordle Classic 🧩 #1773 🥳 score:47 ⏱️ 0:02:43.461124
- 🔗 squareword.org 🧩 #1786 🥳 8 ⏱️ 0:02:41.708597
- 🔗 cemantle.certitudes.org 🧩 #1723 🥳 317 ⏱️ 0:13:47.642819
- 🔗 cemantix.certitudes.org 🧩 #1756 🥳 321 ⏱️ 0:59:07.654769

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





# [spaceword.org](spaceword.org) 🧩 2026-12-21 🏁 score 2170 ranked 35.1% 100/285 ⏱️ 3:29:24.314650

📜 2 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 100/285

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ C _ V _ _   
      _ _ _ E T A _ E _ _   
      _ _ _ W A G O N _ _   
      _ _ _ E X I N G _ _   
      _ _ _ _ _ E _ E _ _   
      _ _ _ D O R _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #934 🟪 rarity:0.22 ⏱️ 0:03:48.773254

📜 4 sessions
🦄 🦄 🦄
🌌 🌌 🦄
🌌 🌌 🌌
Rarity: 0.22 🟪


# [alphaguess.com](alphaguess.com) 🧩 #1247 🥳 30 ⏱️ 0:00:45.840923

🤔 30 attempts
📜 1 sessions

    @       [    0] aa           
    @+698   [  698] acaleph      q16 ? ␅
    @+698   [  698] acaleph      q17 ? after
    @+739   [  739] acaulose     q24 ? ␅
    @+739   [  739] acaulose     q25 ? after
    @+760   [  760] accelerative q26 ? ␅
    @+760   [  760] accelerative q27 ? after
    @+765   [  765] accent       q28 ? ␅
    @+765   [  765] accent       q29 ? it
    @+765   [  765] accent       done. it
    @+780   [  780] accept       q22 ? ␅
    @+780   [  780] accept       q23 ? before
    @+871   [  871] acclimatize  q20 ? ␅
    @+871   [  871] acclimatize  q21 ? before
    @+1048  [ 1048] ace          q18 ? ␅
    @+1048  [ 1048] ace          q19 ? before
    @+1398  [ 1398] acrogen      q14 ? ␅
    @+1398  [ 1398] acrogen      q15 ? before
    @+2802  [ 2802] ag           q12 ? ␅
    @+2802  [ 2802] ag           q13 ? before
    @+6114  [ 6114] anis         q10 ? ␅
    @+6114  [ 6114] anis         q11 ? before
    @+12254 [12254] bail         q8  ? ␅
    @+12254 [12254] bail         q9  ? before
    @+24522 [24522] carabin      q6  ? ␅
    @+24522 [24522] carabin      q7  ? before
    @+49063 [49063] disturb      q4  ? ␅
    @+49063 [49063] disturb      q5  ? before
    @+98135 [98135] mac          q1  ? after
    @+98135 [98135] mac          q2  ? ␅
    @+98135 [98135] mac          q3  ? before

# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #780 🥳 40 ⏱️ 0:00:49.641406

🤔 40 attempts
📜 1 sessions

    @        [     0] &-teken            
    @+199620 [199620] lijk               q0  ? ␅
    @+199620 [199620] lijk               q1  ? after
    @+199620 [199620] lijk               q2  ? ␅
    @+199620 [199620] lijk               q3  ? after
    @+199620 [199620] lijk               q4  ? ␅
    @+199620 [199620] lijk               q5  ? after
    @+199620 [199620] lijk               q6  ? ␅
    @+199620 [199620] lijk               q7  ? after
    @+249514 [249514] opi                q10 ? ␅
    @+249514 [249514] opi                q11 ? after
    @+250055 [250055] oplos              q22 ? ␅
    @+250055 [250055] oplos              q23 ? after
    @+250108 [250108] opmaak             q28 ? ␅
    @+250108 [250108] opmaak             q29 ? after
    @+250156 [250156] opmerk             q34 ? ␅
    @+250156 [250156] opmerk             q35 ? after
    @+250164 [250164] opmerken           q38 ? ␅
    @+250164 [250164] opmerken           q39 ? it
    @+250164 [250164] opmerken           done. it
    @+250172 [250172] opmerking          q36 ? ␅
    @+250172 [250172] opmerking          q37 ? before
    @+250200 [250200] opname             q26 ? ␅
    @+250200 [250200] opname             q27 ? before
    @+250357 [250357] oppensioenstelling q24 ? ␅
    @+250357 [250357] oppensioenstelling q25 ? before
    @+250660 [250660] opricht            q20 ? ␅
    @+250660 [250660] opricht            q21 ? before
    @+251816 [251816] opvijzel           q18 ? ␅
    @+251816 [251816] opvijzel           q19 ? before
    @+254133 [254133] over               q17 ? before

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1816 🥳 15 ⏱️ 0:02:18.250659

📜 1 sessions
💰 score: 10100

    3/6
    NEATS ⬜⬜⬜🟨🟨
    PROST 🟨⬜⬜🟨🟩
    SPLIT 🟩🟩🟩🟩🟩
    4/6
    SPLIT ⬜⬜⬜⬜⬜
    ADORN 🟨⬜⬜⬜🟩
    MAVEN ⬜🟨🟨🟨🟩
    VEGAN 🟩🟩🟩🟩🟩
    3/6
    VEGAN ⬜🟨🟩⬜⬜
    URGED ⬜🟨🟩🟩⬜
    TIGER 🟩🟩🟩🟩🟩
    4/6
    TIGER ⬜⬜🟨🟨🟨
    SARGE ⬜⬜🟩🟩🟩
    FORGE ⬜⬜🟩🟩🟩
    PURGE 🟩🟩🟩🟩🟩
    Final 1/2
    MINOR 🟩🟩🟩🟩🟩

# [dontwordle.com](dontwordle.com) 🧩 #1673 😳 6 ⏱️ 0:03:33.160505

📜 2 sessions
💰 score: 0

WORDLED
> I must admit that I Wordled!

    ⬜⬜⬜⬜⬜ tried:HALAL n n n n n remain:4961
    ⬜⬜⬜⬜⬜ tried:BOOBS n n n n n remain:1177
    ⬜⬜⬜⬜⬜ tried:IMMIX n n n n n remain:466
    ⬜🟨⬜⬜⬜ tried:CRYPT n m n n n remain:46
    🟩🟩⬜⬜⬜ tried:REWED Y Y n n n remain:2
    🟩🟩🟩🟩🟩 tried:RERUN Y Y Y Y Y remain:0

    Undos used: 5

      0 words remaining
    x 0 unused letters
    = 0 total score

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1793 🥳 score:28 ⏱️ 0:01:43.767435

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. STILT attempts:8 score:8
2. BREED attempts:6 score:6
3. SHUSH attempts:5 score:5
4. MURAL attempts:9 score:9

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1793 🥳 score:54 ⏱️ 0:01:32.891423

📜 1 sessions

Octordle Classic

1. PARSE attempts:11 score:11
2. EARTH attempts:4 score:4
3. GUISE attempts:6 score:6
4. GUPPY attempts:10 score:10
5. BLEAK attempts:7 score:7
6. DRAIN attempts:8 score:8
7. TOWEL attempts:3 score:3
8. HURRY attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1773 🥳 score:47 ⏱️ 0:02:43.461124

📜 1 sessions

Sedecordle Classic sedecordle.com

1. SPELT attempts:5 score:0
2. VENOM attempts:17 score:5
3. BRAWL attempts:12 score:1
4. FEWER attempts:10 score:2
5. BEZEL attempts:18 score:1
6. HUMAN attempts:7 score:8
7. FLARE attempts:8 score:0
8. MEDIA attempts:14 score:8
9. DWARF attempts:9 score:0
10. RULER attempts:16 score:9
11. JOINT attempts:3 score:0
12. FICUS attempts:6 score:3
13. BIGOT attempts:15 score:1
14. SWELL attempts:11 score:5
15. BEING attempts:13 score:1
16. PLUSH attempts:4 score:3

# [squareword.org](squareword.org) 🧩 #1786 🥳 8 ⏱️ 0:02:41.708597

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟩 🟨 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    L A W N S
    A S H E N
    S P A R E
    S E R V E
    I N F E R

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1723 🥳 317 ⏱️ 0:13:47.642819

🤔 318 attempts
📜 1 sessions
🫧 17 chat sessions
⁉️ 74 chat prompts
🤖 40 ornith-1.5:35b replies
🤖 23 dolphin3:latest replies
🤖 10 mistral-5-nano:latest replies
🔥   2 🥵   5 😎  39 🥶 251 🧊  20

      $1 #318 convenience    100.00°C 🥳 1000‰ ~298 used:0  [297]  source:ornith  
      $2 #233 convenient      62.47°C 🔥  998‰   ~4 used:22 [3]    source:ornith  
      $3 #249 hassle          49.13°C 🔥  996‰   ~1 used:18 [0]    source:ornith  
      $4 #293 inconvenience   40.74°C 🥵  986‰   ~6 used:4  [5]    source:ornith  
      $5 #303 service         37.09°C 🥵  971‰   ~2 used:2  [1]    source:ornith  
      $6 #205 ambiance        35.88°C 🥵  965‰  ~35 used:16 [34]   source:ornith  
      $7 #245 conveniently    32.15°C 🥵  923‰   ~5 used:3  [4]    source:ornith  
      $8 #311 customer        32.07°C 🥵  920‰   ~3 used:2  [2]    source:ornith  
      $9 #221 dining          30.83°C 😎  895‰  ~44 used:7  [43]   source:ornith  
     $10 #244 accessible      29.06°C 😎  839‰   ~7 used:0  [6]    source:ornith  
     $11 #257 simplified      28.90°C 😎  832‰   ~8 used:0  [7]    source:ornith  
     $12 #237 refreshment     28.88°C 😎  830‰   ~9 used:0  [8]    source:ornith  
     $48 #317 centric         21.16°C 🥶        ~55 used:0  [54]   source:ornith  
    $299  #94 cordon          -0.18°C 🧊       ~299 used:0  [298]  source:dolphin3

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1756 🥳 321 ⏱️ 0:59:07.654769

🤔 322 attempts
📜 1 sessions
🫧 18 chat sessions
⁉️ 84 chat prompts
🤖 5 glm-5.3-flash:cloud replies
🤖 78 dolphin3:latest replies
😱   1 🔥   2 🥵  16 😎  81 🥶 164 🧊  57

      $1 #322 dispositif        100.00°C 🥳 1000‰ ~265 used:0  [264]  source:glm     
      $2 #202 mesure             61.23°C 😱  999‰   ~1 used:77 [0]    source:dolphin3
      $3 #143 mise               55.57°C 🔥  993‰  ~16 used:42 [15]   source:dolphin3
      $4 #236 action             54.51°C 🔥  991‰   ~3 used:14 [2]    source:dolphin3
      $5 #286 renforcer          53.76°C 🥵  989‰   ~4 used:2  [3]    source:dolphin3
      $6 #178 objectif           53.05°C 🥵  988‰  ~17 used:8  [16]   source:dolphin3
      $7 #234 renforcement       51.03°C 🥵  983‰   ~5 used:2  [4]    source:dolphin3
      $8 #132 évaluation         50.22°C 🥵  978‰  ~91 used:11 [90]   source:dolphin3
      $9 #147 œuvre              49.66°C 🥵  974‰  ~13 used:4  [12]   source:dolphin3
     $10 #111 formation          48.38°C 🥵  966‰  ~18 used:8  [17]   source:dolphin3
     $11 #137 suivi              47.36°C 🥵  959‰  ~14 used:4  [13]   source:dolphin3
     $21 #193 pilotage           42.61°C 😎  892‰  ~19 used:0  [18]   source:dolphin3
    $102 #304 promotion          26.63°C 🥶       ~105 used:0  [104]  source:dolphin3
    $266  #61 vélo               -0.24°C 🧊       ~266 used:0  [265]  source:dolphin3
