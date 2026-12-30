# 2026-12-30

- 🔗 spaceword.org 🧩 2026-12-29 🏁 score 2158 ranked 68.8% 192/279 ⏱️ 2:13:53.521095
- 🔗 wordgrid 🧩 #942 🟪 rarity:0.34 ⏱️ 0:02:02.871161
- 🔗 alfagok.diginaut.net 🧩 #788 🥳 34 ⏱️ 0:00:44.943309
- 🔗 alphaguess.com 🧩 #1255 🥳 34 ⏱️ 0:00:59.737042
- 🔗 dontwordle.com 🧩 #1681 🥳 6 ⏱️ 0:01:29.464369
- 🔗 dictionary.com hurdle 🧩 #1824 🥳 20 ⏱️ 0:03:06.740022
- 🔗 cemantle.certitudes.org 🧩 #1731 🥳 205 ⏱️ 0:01:02.837941
- 🔗 Quordle Classic 🧩 #1801 🥳 score:22 ⏱️ 0:01:34.599732
- 🔗 Octordle Classic 🧩 #1801 🥳 score:63 ⏱️ 0:03:37.799608
- 🔗 Sedecordle Classic 🧩 #1781 🥳 score:40 ⏱️ 0:04:01.069179
- 🔗 squareword.org 🧩 #1794 🥳 7 ⏱️ 0:02:47.517290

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












# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-12-28 🤔 rarity:nan ⏱️ 0:04:29.306026

📜 1 sessions
🌌 🌌 🌌
🌌 🦄 🌌
🌌 🌌 🦄


# [spaceword.org](spaceword.org) 🧩 2026-12-29 🏁 score 2158 ranked 68.8% 192/279 ⏱️ 2:13:53.521095

📜 3 sessions
- tiles: 21/21
- score: 2158 bonus: +58
- rank: 192/279

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ B E C K _ _ _ _   
      _ _ E _ _ _ _ _ _ _   
      _ _ Z I P _ _ _ _ _   
      _ _ I T _ _ _ _ _ _   
      _ _ Q _ _ _ _ _ _ _   
      _ _ U S E D _ _ _ _   
      _ _ E I D O L A _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #942 🟪 rarity:0.34 ⏱️ 0:02:02.871161

📜 2 sessions
🌌 🌌 🌌
🦄 🌌 🦄
🌌 🦄 🌌
Rarity: 0.34 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #788 🥳 34 ⏱️ 0:00:44.943309

🤔 34 attempts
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
    @+299493 [299493] schroot   q8  ? ␅
    @+299493 [299493] schroot   q9  ? after
    @+324075 [324075] sub       q12 ? ␅
    @+324075 [324075] sub       q13 ? after
    @+330258 [330258] televisie q16 ? ␅
    @+330258 [330258] televisie q17 ? after
    @+333461 [333461] thesis    q18 ? ␅
    @+333461 [333461] thesis    q19 ? after
    @+333867 [333867] ti        q20 ? ␅
    @+333867 [333867] ti        q21 ? after
    @+335265 [335265] tjingel   q22 ? ␅
    @+335265 [335265] tjingel   q23 ? after
    @+335316 [335316] to        q28 ? ␅
    @+335316 [335316] to        q29 ? after
    @+335363 [335363] toch      q32 ? ␅
    @+335363 [335363] toch      q33 ? it
    @+335363 [335363] toch      done. it
    @+335416 [335416] toe       q30 ? ␅
    @+335416 [335416] toe       q31 ? before
    @+335559 [335559] toegang   q26 ? ␅
    @+335559 [335559] toegang   q27 ? before
    @+335911 [335911] toekomst  q25 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1255 🥳 34 ⏱️ 0:00:59.737042

🤔 34 attempts
📜 1 sessions

    @        [     0] aa         
    @+98135  [ 98135] mac        q0  ? ␅
    @+98135  [ 98135] mac        q1  ? after
    @+147295 [147295] rho        q2  ? ␅
    @+147295 [147295] rho        q3  ? after
    @+153433 [153433] seas       q10 ? ␅
    @+153433 [153433] seas       q11 ? after
    @+153564 [153564] second     q20 ? ␅
    @+153564 [153564] second     q21 ? after
    @+153639 [153639] sectional  q22 ? ␅
    @+153639 [153639] sectional  q23 ? after
    @+153665 [153665] secular    q24 ? ␅
    @+153665 [153665] secular    q25 ? after
    @+153695 [153695] secure     q26 ? ␅
    @+153695 [153695] secure     q27 ? after
    @+153708 [153708] securitise q28 ? ␅
    @+153708 [153708] securitise q29 ? after
    @+153714 [153714] securitize q30 ? ␅
    @+153714 [153714] securitize q31 ? after
    @+153718 [153718] security   q32 ? ␅
    @+153718 [153718] security   q33 ? it
    @+153718 [153718] security   done. it
    @+153722 [153722] sedate     q18 ? ␅
    @+153722 [153722] sedate     q19 ? before
    @+154018 [154018] sel        q16 ? ␅
    @+154018 [154018] sel        q17 ? before
    @+154847 [154847] ser        q14 ? ␅
    @+154847 [154847] ser        q15 ? before
    @+156502 [156502] shiver     q12 ? ␅
    @+156502 [156502] shiver     q13 ? before
    @+159576 [159576] slug       q9  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1681 🥳 6 ⏱️ 0:01:29.464369

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:LOTTO n n n n n remain:5016
    ⬜⬜⬜⬜⬜ tried:JINNI n n n n n remain:2476
    ⬜⬜⬜⬜⬜ tried:PAMPA n n n n n remain:666
    ⬜⬜⬜⬜⬜ tried:BUBUS n n n n n remain:129
    ⬜🟨🟩⬜⬜ tried:DEEDY n m Y n n remain:13
    🟩🟩🟩🟩⬜ tried:CHEEK Y Y Y Y n remain:1

    Undos used: 2

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1824 🥳 20 ⏱️ 0:03:06.740022

📜 1 sessions
💰 score: 9600

    4/6
    STARE 🟩⬜🟩⬜⬜
    SCALP 🟩⬜🟩🟩⬜
    SMALL 🟩⬜🟩🟩🟩
    SHALL 🟩🟩🟩🟩🟩
    5/6
    SHALL ⬜⬜🟨⬜⬜
    CARED ⬜🟩⬜🟩⬜
    MAVEN ⬜🟩⬜🟩🟩
    TAKEN 🟨🟩⬜🟩🟩
    EATEN 🟩🟩🟩🟩🟩
    4/6
    EATEN 🟨⬜⬜⬜⬜
    CURSE ⬜⬜⬜⬜🟨
    FIELD ⬜⬜🟩🟩🟨
    DWELL 🟩🟩🟩🟩🟩
    5/6
    DWELL ⬜⬜🟨⬜⬜
    RATES 🟨🟩🟨🟩⬜
    TAKER 🟩🟩⬜🟩🟩
    ABAMP 🟨⬜⬜⬜🟨
    TAPER 🟩🟩🟩🟩🟩
    Final 2/2
    LINGO 🟩⬜🟨⬜🟨
    LOONY 🟩🟩🟩🟩🟩

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1731 🥳 205 ⏱️ 0:01:02.837941

🤔 206 attempts
📜 1 sessions
🫧 9 chat sessions
⁉️ 40 chat prompts
🤖 40 glm-5.3-flash:cloud replies
🥵   4 😎  51 🥶 130 🧊  20

      $1 #206 convert           100.00°C 🥳 1000‰ ~186 used:0  [185]  source:glm
      $2 #124 segregate          39.79°C 🥵  979‰  ~53 used:26 [52]   source:glm
      $3 #204 transmute          36.98°C 🥵  963‰   ~1 used:1  [0]    source:glm
      $4 #203 subdivide          35.53°C 🥵  945‰   ~2 used:0  [1]    source:glm
      $5  #69 dissociate         33.45°C 🥵  911‰  ~52 used:24 [51]   source:glm
      $6 #100 bifurcate          32.34°C 😎  888‰  ~54 used:6  [53]   source:glm
      $7 #174 classify           32.29°C 😎  884‰  ~41 used:2  [40]   source:glm
      $8 #177 categorize         30.63°C 😎  829‰  ~42 used:2  [41]   source:glm
      $9 #165 extract            30.62°C 😎  828‰  ~43 used:2  [42]   source:glm
     $10  #54 break              30.28°C 😎  807‰  ~55 used:7  [54]   source:glm
     $11 #164 vaporize           30.15°C 😎  803‰  ~44 used:2  [43]   source:glm
     $12 #149 distill            29.93°C 😎  790‰  ~45 used:2  [44]   source:glm
     $57 #109 untie              21.77°C 🥶        ~59 used:0  [58]   source:glm
    $187   #8 umbrella           -0.17°C 🧊       ~187 used:0  [186]  source:glm

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1801 🥳 score:22 ⏱️ 0:01:34.599732

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. MEDAL attempts:6 score:6
2. HOWDY attempts:7 score:7
3. MANGO attempts:5 score:5
4. INTRO attempts:4 score:4

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1801 🥳 score:63 ⏱️ 0:03:37.799608

📜 1 sessions

Octordle Classic

1. PLAIT attempts:6 score:6
2. COYLY attempts:13 score:13
3. AMITY attempts:5 score:5
4. NATAL attempts:7 score:7
5. AORTA attempts:4 score:4
6. TRIBE attempts:9 score:9
7. REBEL attempts:8 score:8
8. SHARP attempts:11 score:11

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1781 🥳 score:40 ⏱️ 0:04:01.069179

📜 1 sessions

Sedecordle Classic sedecordle.com

1. FUGUE attempts:16 score:1
2. CREEK attempts:11 score:6
3. MANIC attempts:5 score:0
4. VALVE attempts:8 score:5
5. SEWER attempts:12 score:1
6. FIELD attempts:16 score:2
7. PERCH attempts:9 score:0
8. HOTEL attempts:6 score:9
9. BLISS attempts:13 score:1
10. BYLAW attempts:10 score:3
11. SATIN attempts:4 score:0
12. FLECK attempts:16 score:4
13. SMELT attempts:2 score:0
14. SKULL attempts:7 score:2
15. BRAND attempts:15 score:1
16. GIANT attempts:14 score:5

# [squareword.org](squareword.org) 🧩 #1794 🥳 7 ⏱️ 0:02:47.517290

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟩 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    N A V A L
    E L I D E
    S E P I A
    T R E E S
    S T R U T
