# 2026-12-26

- 🔗 spaceword.org 🧩 2026-12-25 🏁 score 2173 ranked 12.2% 27/222 ⏱️ 2:21:40.948543
- 🔗 wordgrid 🧩 #938 🟪 rarity:0.12 ⏱️ 0:02:07.695414
- 🔗 alfagok.diginaut.net 🧩 #784 🥳 30 ⏱️ 0:00:40.765527
- 🔗 alphaguess.com 🧩 #1251 🥳 38 ⏱️ 0:00:36.683581
- 🔗 dontwordle.com 🧩 #1677 🥳 6 ⏱️ 0:01:32.315283
- 🔗 dictionary.com hurdle 🧩 #1820 😦 19 ⏱️ 0:02:55.496781
- 🔗 cemantix.certitudes.org 🧩 #1760 🥳 87 ⏱️ 0:00:29.731424
- 🔗 Quordle Classic 🧩 #1797 🥳 score:23 ⏱️ 0:01:52.541833
- 🔗 Octordle Classic 🧩 #1797 🥳 score:52 ⏱️ 0:01:58.758061
- 🔗 Sedecordle Classic 🧩 #1777 🥳 score:54 ⏱️ 0:02:35.901171
- 🔗 squareword.org 🧩 #1790 🥳 7 ⏱️ 0:01:50.641273
- 🔗 cemantle.certitudes.org 🧩 #1727 🥳 131 ⏱️ 0:05:39.161586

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









# [spaceword.org](spaceword.org) 🧩 2026-12-25 🏁 score 2173 ranked 12.2% 27/222 ⏱️ 2:21:40.948543

📜 3 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 27/222

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ W _ _ _ _   
      _ _ _ _ K A _ _ _ _   
      _ _ _ _ _ T O _ _ _   
      _ _ _ _ D A B _ _ _   
      _ _ _ _ O P E _ _ _   
      _ _ _ _ C E L _ _ _   
      _ _ _ _ _ _ I _ _ _   
      _ _ _ _ S E Z _ _ _   
      _ _ _ _ I R E _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #938 🟪 rarity:0.12 ⏱️ 0:02:07.695414

📜 2 sessions
🌌 🌌 🌌
🦄 🦄 🦄
🦄 🦄 🌌
Rarity: 0.12 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #784 🥳 30 ⏱️ 0:00:40.765527

🤔 30 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+199620 [199620] lijk      q0  ? ␅
    @+199620 [199620] lijk      q1  ? after
    @+199620 [199620] lijk      q2  ? ␅
    @+199620 [199620] lijk      q3  ? after
    @+199620 [199620] lijk      q4  ? ␅
    @+199620 [199620] lijk      q5  ? after
    @+299493 [299493] schroot   q6  ? ␅
    @+299493 [299493] schroot   q7  ? after
    @+349272 [349272] vakantie  q8  ? ␅
    @+349272 [349272] vakantie  q9  ? after
    @+374002 [374002] vrij      q10 ? ␅
    @+374002 [374002] vrij      q11 ? after
    @+386527 [386527] wind      q12 ? ␅
    @+386527 [386527] wind      q13 ? after
    @+389736 [389736] wrik      q18 ? ␅
    @+389736 [389736] wrik      q19 ? after
    @+390403 [390403] zaad      q22 ? ␅
    @+390403 [390403] zaad      q23 ? after
    @+390549 [390549] zaai      q26 ? ␅
    @+390549 [390549] zaai      q27 ? after
    @+390626 [390626] zaal      q28 ? ␅
    @+390626 [390626] zaal      q29 ? it
    @+390626 [390626] zaal      done. it
    @+390754 [390754] zadel     q24 ? ␅
    @+390754 [390754] zadel     q25 ? before
    @+391158 [391158] zand      q20 ? ␅
    @+391158 [391158] zand      q21 ? before
    @+392944 [392944] zelfmoord q15 ? hb
    @+392944 [392944] zelfmoord q16 ? ␅
    @+392944 [392944] zelfmoord q17 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1251 🥳 38 ⏱️ 0:00:36.683581

🤔 38 attempts
📜 1 sessions

    @       [    0] aa        
    @+12254 [12254] bail      q12 ? ␅
    @+12254 [12254] bail      q13 ? after
    @+18351 [18351] boat      q14 ? ␅
    @+18351 [18351] boat      q15 ? after
    @+21417 [21417] buck      q16 ? ␅
    @+21417 [21417] buck      q17 ? after
    @+21579 [21579] bug       q24 ? ␅
    @+21579 [21579] bug       q25 ? after
    @+21629 [21629] build     q28 ? ␅
    @+21629 [21629] build     q29 ? after
    @+21637 [21637] buildings q32 ? ␅
    @+21637 [21637] buildings q33 ? after
    @+21641 [21641] buildup   q34 ? ␅
    @+21641 [21641] buildup   q35 ? after
    @+21643 [21643] built     q36 ? ␅
    @+21643 [21643] built     q37 ? it
    @+21643 [21643] built     done. it
    @+21645 [21645] bulb      q30 ? ␅
    @+21645 [21645] bulb      q31 ? before
    @+21685 [21685] bulk      q26 ? ␅
    @+21685 [21685] bulk      q27 ? before
    @+21791 [21791] bulls     q22 ? ␅
    @+21791 [21791] bulls     q23 ? before
    @+22182 [22182] burn      q20 ? ␅
    @+22182 [22182] burn      q21 ? before
    @+22956 [22956] cade      q18 ? ␅
    @+22956 [22956] cade      q19 ? before
    @+24522 [24522] carabin   q10 ? ␅
    @+24522 [24522] carabin   q11 ? before
    @+49063 [49063] disturb   q9  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1677 🥳 6 ⏱️ 0:01:32.315283

📜 1 sessions
💰 score: 7

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:JUJUS n n n n n remain:5557
    ⬜⬜⬜⬜⬜ tried:LLAMA n n n n n remain:1830
    ⬜⬜⬜⬜⬜ tried:COCKY n n n n n remain:479
    ⬜⬜⬜⬜🟩 tried:PHPHT n n n n Y remain:44
    ⬜⬜⬜🟩🟩 tried:DIGIT n n n Y Y remain:5
    ⬜🟩🟩🟩🟩 tried:REFIT n Y Y Y Y remain:1

    Undos used: 3

      1 words remaining
    x 7 unused letters
    = 7 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1820 😦 19 ⏱️ 0:02:55.496781

📜 1 sessions
💰 score: 4780

    5/6
    RAISE ⬜⬜⬜⬜🟩
    LODGE 🟨🟨⬜⬜🟩
    CLONE ⬜🟩🟩⬜🟩
    BLOKE ⬜🟩🟩⬜🟩
    ELOPE 🟩🟩🟩🟩🟩
    4/6
    ELOPE ⬜⬜🟨🟩⬜
    SOUPY ⬜🟨⬜🟩⬜
    CAMPO ⬜🟨⬜🟩🟨
    OKAPI 🟩🟩🟩🟩🟩
    4/6
    OKAPI 🟨⬜⬜⬜⬜
    LOSER 🟨🟨⬜⬜⬜
    CLOUD ⬜🟩🟩🟩⬜
    FLOUT 🟩🟩🟩🟩🟩
    4/6
    FLOUT ⬜⬜⬜⬜🟨
    STRAW ⬜🟨🟨⬜⬜
    THEIR 🟨⬜🟨🟨🟩
    INTER 🟩🟩🟩🟩🟩
    Final 2/2
    ????? ⬜🟩⬜⬜🟨
    ????? ⬜🟩🟩🟩🟩

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1760 🥳 87 ⏱️ 0:00:29.731424

🤔 88 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 9 chat prompts
🤖 9 glm-5.3-flash:cloud replies
🔥  1 🥵  5 😎 17 🥶 60 🧊  4

     $1 #88 vitre         100.00°C 🥳 1000‰ ~84 used:0 [83]  source:glm
     $2 #52 persienne      46.67°C 🔥  997‰  ~1 used:5 [0]   source:glm
     $3 #68 fenêtre        43.51°C 🥵  987‰  ~2 used:1 [1]   source:glm
     $4 #87 vitrage        42.75°C 🥵  982‰  ~3 used:0 [2]   source:glm
     $5 #76 rideau         42.41°C 🥵  980‰  ~4 used:0 [3]   source:glm
     $6 #80 coulissant     35.81°C 🥵  914‰  ~5 used:0 [4]   source:glm
     $7 #45 givre          35.59°C 🥵  910‰  ~6 used:0 [5]   source:glm
     $8 #38 auvent         35.10°C 😎  894‰  ~7 used:0 [6]   source:glm
     $9  #3 escalier       33.99°C 😎  859‰ ~22 used:5 [21]  source:glm
    $10 #25 balcon         31.75°C 😎  747‰ ~21 used:2 [20]  source:glm
    $11  #7 nuage          30.49°C 😎  665‰ ~23 used:5 [22]  source:glm
    $12 #73 carrelage      30.23°C 😎  640‰  ~8 used:0 [7]   source:glm
    $25 #84 meneau         25.47°C 🥶       ~24 used:0 [23]  source:glm
    $85  #1 bibliothèque   -1.73°C 🧊       ~85 used:0 [84]  source:glm

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1797 🥳 score:23 ⏱️ 0:01:52.541833

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. TABLE attempts:5 score:5
2. FILER attempts:4 score:4
3. WRATH attempts:6 score:6
4. SHUSH attempts:8 score:8

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1797 🥳 score:52 ⏱️ 0:01:58.758061

📜 1 sessions

Octordle Classic

1. CREEK attempts:7 score:7
2. KRILL attempts:4 score:4
3. WROTE attempts:10 score:10
4. SPOIL attempts:5 score:5
5. CHALK attempts:6 score:6
6. CHUCK attempts:8 score:8
7. KNEAD attempts:3 score:3
8. STEIN attempts:9 score:9

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1777 🥳 score:54 ⏱️ 0:02:35.901171

📜 1 sessions

Sedecordle Classic sedecordle.com

1. FEWER attempts:17 score:1
2. MANGE attempts:4 score:7
3. TOTAL attempts:19 score:1
4. PROOF attempts:11 score:9
5. FLAKY attempts:10 score:1
6. FIFTY attempts:12 score:0
7. NOTCH attempts:7 score:0
8. BOXER attempts:18 score:7
9. HERON attempts:8 score:0
10. BANAL attempts:13 score:8
11. SAPPY attempts:14 score:1
12. RANGE attempts:5 score:4
13. SMELL attempts:15 score:1
14. UNMET attempts:6 score:5
15. SHUCK attempts:9 score:0
16. MICRO attempts:3 score:9

# [squareword.org](squareword.org) 🧩 #1790 🥳 7 ⏱️ 0:01:50.641273

📜 2 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟨 🟩 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    D R A G S
    R E F I T
    O L I V E
    S I R E N
    S C E N T

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1727 🥳 131 ⏱️ 0:05:39.161586

🤔 132 attempts
📜 1 sessions
🫧 9 chat sessions
⁉️ 44 chat prompts
🤖 44 dolphin3:latest replies
🥵  5 😎 20 🥶 97 🧊  9

      $1 #132 counseling      100.00°C 🥳 1000‰ ~123 used:0  [122]  source:dolphin3
      $2 #124 therapy          43.93°C 🥵  986‰   ~1 used:9  [0]    source:dolphin3
      $3  #44 meditation       35.64°C 🥵  944‰  ~21 used:34 [20]   source:dolphin3
      $4  #82 prayer           35.36°C 🥵  939‰  ~19 used:17 [18]   source:dolphin3
      $5 #105 spiritual        35.30°C 🥵  937‰   ~2 used:9  [1]    source:dolphin3
      $6  #96 care             34.71°C 🥵  929‰   ~3 used:10 [2]    source:dolphin3
      $7 #100 holistic         31.82°C 😎  884‰   ~4 used:1  [3]    source:dolphin3
      $8  #45 mindfulness      31.78°C 😎  883‰  ~25 used:7  [24]   source:dolphin3
      $9  #76 healing          30.57°C 😎  853‰  ~20 used:2  [19]   source:dolphin3
     $10  #88 wellness         29.89°C 😎  836‰   ~5 used:1  [4]    source:dolphin3
     $11 #131 aromatherapy     29.18°C 😎  813‰   ~6 used:0  [5]    source:dolphin3
     $12  #73 spirituality     28.75°C 😎  792‰  ~24 used:5  [23]   source:dolphin3
     $27  #26 comfort          19.90°C 🥶        ~30 used:3  [29]   source:dolphin3
    $124  #15 accomplishment   -1.93°C 🧊       ~124 used:0  [123]  source:dolphin3
