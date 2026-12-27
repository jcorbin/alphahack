# 2026-12-28

- 🔗 spaceword.org 🧩 2026-12-27 🏁 score 2173 ranked 7.1% 19/267 ⏱️ 1:13:30.750375
- 🔗 wordgrid 🧩 #940 🟪 rarity:0.19 ⏱️ 0:02:48.484900
- 🔗 alphaguess.com 🧩 #1253 🥳 26 ⏱️ 0:00:28.543652
- 🔗 dontwordle.com 🧩 #1679 🥳 6 ⏱️ 0:01:31.087697
- 🔗 dictionary.com hurdle 🧩 #1822 🥳 16 ⏱️ 0:02:04.767930
- 🔗 Quordle Classic 🧩 #1799 🥳 score:27 ⏱️ 0:01:31.494069
- 🔗 Octordle Classic 🧩 #1799 🥳 score:63 ⏱️ 0:02:09.600827
- 🔗 squareword.org 🧩 #1792 🥳 8 ⏱️ 0:01:55.462866
- 🔗 cemantle.certitudes.org 🧩 #1729 🥳 165 ⏱️ 0:07:49.859880
- 🔗 cemantix.certitudes.org 🧩 #1762 🥳 69 ⏱️ 0:01:48.621759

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











# [spaceword.org](spaceword.org) 🧩 2026-12-27 🏁 score 2173 ranked 7.1% 19/267 ⏱️ 1:13:30.750375

📜 5 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 19/267

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ T O N _ _ _   
      _ _ _ _ _ _ E _ _ _   
      _ _ _ _ J A W _ _ _   
      _ _ _ _ _ Q I _ _ _   
      _ _ _ _ P U S _ _ _   
      _ _ _ _ _ A H _ _ _   
      _ _ _ _ E R _ _ _ _   
      _ _ _ _ O I _ _ _ _   
      _ _ _ _ N A Y _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #940 🟪 rarity:0.19 ⏱️ 0:02:48.484900

📜 2 sessions
🦄 🦄 🦄
🌌 🌌 🌌
🌌 🌌 🦄
Rarity: 0.19 🟪


# [alphaguess.com](alphaguess.com) 🧩 #1253 🥳 26 ⏱️ 0:00:28.543652

🤔 26 attempts
📜 1 sessions

    @       [    0] aa          
    @+1     [    1] aah         
    @+2     [    2] aahed       
    @+3     [    3] aahing      
    @+698   [  698] acaleph     q16 ? ␅
    @+698   [  698] acaleph     q17 ? after
    @+780   [  780] accept      q22 ? ␅
    @+780   [  780] accept      q23 ? after
    @+805   [  805] access      q24 ? ␅
    @+805   [  805] access      q25 ? it
    @+805   [  805] access      done. it
    @+871   [  871] acclimatize q20 ? ␅
    @+871   [  871] acclimatize q21 ? before
    @+1048  [ 1048] ace         q18 ? ␅
    @+1048  [ 1048] ace         q19 ? before
    @+1398  [ 1398] acrogen     q14 ? ␅
    @+1398  [ 1398] acrogen     q15 ? before
    @+2802  [ 2802] ag          q12 ? ␅
    @+2802  [ 2802] ag          q13 ? before
    @+6114  [ 6114] anis        q10 ? ␅
    @+6114  [ 6114] anis        q11 ? before
    @+12254 [12254] bail        q8  ? ␅
    @+12254 [12254] bail        q9  ? before
    @+24522 [24522] carabin     q6  ? ␅
    @+24522 [24522] carabin     q7  ? before
    @+49063 [49063] disturb     q4  ? ␅
    @+49063 [49063] disturb     q5  ? before
    @+98135 [98135] mac         q0  ? ␅
    @+98135 [98135] mac         q1  ? after
    @+98135 [98135] mac         q2  ? ␅
    @+98135 [98135] mac         q3  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1679 🥳 6 ⏱️ 0:01:31.087697

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:NANNA n n n n n remain:5978
    ⬜⬜⬜⬜⬜ tried:XYLYL n n n n n remain:3440
    ⬜⬜⬜⬜⬜ tried:BOFFO n n n n n remain:1525
    ⬜⬜⬜🟩⬜ tried:CRWTH n n n Y n remain:60
    ⬜⬜🟩🟩🟩 tried:EVITE n n Y Y Y remain:5
    ⬜🟩🟩🟩🟩 tried:QUITE n Y Y Y Y remain:1

    Undos used: 4

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1822 🥳 16 ⏱️ 0:02:04.767930

📜 1 sessions
💰 score: 10000

    3/6
    AROSE ⬜🟨⬜⬜🟨
    TILER ⬜🟨🟨🟨🟨
    PERIL 🟩🟩🟩🟩🟩
    4/6
    PERIL 🟨⬜🟨⬜⬜
    SPORT 🟨🟨⬜🟨⬜
    RAMPS 🟩🟩⬜🟩🟨
    RASPY 🟩🟩🟩🟩🟩
    4/6
    RASPY ⬜⬜⬜⬜🟩
    MONEY ⬜🟩⬜⬜🟩
    GODLY ⬜🟩⬜🟩🟩
    HOTLY 🟩🟩🟩🟩🟩
    4/6
    HOTLY ⬜⬜⬜⬜⬜
    RAIDS 🟩🟨⬜⬜⬜
    REMAP 🟩🟩⬜🟩🟩
    RECAP 🟩🟩🟩🟩🟩
    Final 1/2
    PEACE 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1799 🥳 score:27 ⏱️ 0:01:31.494069

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. PIXEL attempts:8 score:8
2. SCONE attempts:4 score:4
3. YOUTH attempts:6 score:6
4. JOKER attempts:9 score:9

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1799 🥳 score:63 ⏱️ 0:02:09.600827

📜 1 sessions

Octordle Classic

1. OZONE attempts:8 score:8
2. SPEAK attempts:6 score:6
3. RUMOR attempts:4 score:4
4. FREAK attempts:12 score:12
5. DICEY attempts:11 score:11
6. EQUAL attempts:7 score:7
7. DAUNT attempts:10 score:10
8. TWANG attempts:5 score:5

# [squareword.org](squareword.org) 🧩 #1792 🥳 8 ⏱️ 0:01:55.462866

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S H A R P
    T I G E R
    A P A C E
    S P I C Y
    H O N E S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1729 🥳 165 ⏱️ 0:07:49.859880

🤔 166 attempts
📜 1 sessions
🫧 13 chat sessions
⁉️ 65 chat prompts
🤖 65 dolphin3:latest replies
🔥   2 🥵  10 😎  26 🥶 123 🧊   4

      $1 #166 stack          100.00°C 🥳 1000‰ ~162 used:0  [161]  source:dolphin3
      $2  #96 rack            49.44°C 🔥  996‰   ~3 used:57 [2]    source:dolphin3
      $3  #39 drawer          39.65°C 🔥  991‰   ~2 used:55 [1]    source:dolphin3
      $4  #80 bookcase        38.48°C 🥵  986‰  ~38 used:15 [37]   source:dolphin3
      $5 #107 tray            37.13°C 🥵  984‰   ~4 used:6  [3]    source:dolphin3
      $6  #82 bookshelf       36.99°C 🥵  982‰   ~5 used:6  [4]    source:dolphin3
      $7  #17 table           36.91°C 🥵  981‰  ~37 used:13 [36]   source:dolphin3
      $8 #150 binder          36.74°C 🥵  979‰   ~6 used:6  [5]    source:dolphin3
      $9  #75 drawers         36.07°C 🥵  978‰   ~7 used:6  [6]    source:dolphin3
     $10  #87 workbench       35.75°C 🥵  972‰   ~8 used:6  [7]    source:dolphin3
     $11  #35 shelf           35.15°C 🥵  969‰  ~10 used:9  [9]    source:dolphin3
     $14  #79 folder          30.33°C 😎  890‰  ~11 used:0  [10]   source:dolphin3
     $40  #54 layout          22.36°C 🥶        ~39 used:0  [38]   source:dolphin3
    $163  #62 organizer       -0.08°C 🧊       ~163 used:0  [162]  source:dolphin3

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1762 🥳 69 ⏱️ 0:01:48.621759

🤔 70 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 11 chat prompts
🤖 11 dolphin3:latest replies
🔥  2 🥵  7 😎 25 🥶 27 🧊  8

     $1 #70 correspondance   100.00°C 🥳 1000‰ ~62 used:0  [61]  source:dolphin3
     $2 #25 manuscrit         41.27°C 🔥  996‰  ~6 used:11 [5]   source:dolphin3
     $3 #21 document          38.92°C 🔥  993‰  ~1 used:10 [0]   source:dolphin3
     $4 #34 copie             33.94°C 🥵  978‰  ~7 used:2  [6]   source:dolphin3
     $5 #31 archive           33.92°C 🥵  977‰  ~8 used:2  [7]   source:dolphin3
     $6 #53 documentation     31.52°C 🥵  958‰  ~2 used:0  [1]   source:dolphin3
     $7 #26 publication       31.44°C 🥵  956‰  ~3 used:0  [2]   source:dolphin3
     $8 #58 écriture          29.93°C 🥵  941‰  ~4 used:0  [3]   source:dolphin3
     $9 #19 texte             28.98°C 🥵  927‰  ~9 used:2  [8]   source:dolphin3
    $10 #50 transcription     28.92°C 🥵  925‰  ~5 used:0  [4]   source:dolphin3
    $11 #60 rédaction         26.96°C 😎  885‰ ~10 used:0  [9]   source:dolphin3
    $12 #30 écrit             25.68°C 😎  837‰ ~11 used:0  [10]  source:dolphin3
    $36 #14 illustration      17.35°C 🥶       ~35 used:0  [34]  source:dolphin3
    $63  #4 jardin            -0.07°C 🧊       ~63 used:0  [62]  source:dolphin3
