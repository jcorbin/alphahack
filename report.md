# 2026-12-11

- 🔗 spaceword.org 🧩 2026-12-10 🏁 score 2168 ranked 42.3% 112/265 ⏱️ 2:01:20.746609
- 🔗 wordgrid 🧩 #922 🟪 rarity:0.31 ⏱️ 0:01:57.285684
- 🔗 alfagok.diginaut.net 🧩 #769 🥳 30 ⏱️ 0:00:40.583566
- 🔗 alphaguess.com 🧩 #1236 🥳 40 ⏱️ 0:00:50.570932
- 🔗 dontwordle.com 🧩 #1662 🥳 6 ⏱️ 0:01:44.966206
- 🔗 dictionary.com hurdle 🧩 #1805 😦 15 ⏱️ 0:03:07.141921
- 🔗 Quordle Classic 🧩 #1782 🥳 score:23 ⏱️ 0:01:45.687672
- 🔗 Octordle Classic 🧩 #1782 🥳 score:53 ⏱️ 0:02:05.468814
- 🔗 Sedecordle Classic 🧩 #1762 🥳 score:39 ⏱️ 0:03:12.495047
- 🔗 squareword.org 🧩 #1775 🥳 8 ⏱️ 0:02:06.704836
- 🔗 cemantle.certitudes.org 🧩 #1712 🥳 100 ⏱️ 0:00:33.672682
- 🔗 cemantix.certitudes.org 🧩 #1745 🥳 368 ⏱️ 0:02:39.704526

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









# [spaceword.org](spaceword.org) 🧩 2026-12-10 🏁 score 2168 ranked 42.3% 112/265 ⏱️ 2:01:20.746609

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 112/265

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ O M _ _ _ _   
      _ K _ _ S I _ J O _   
      _ I _ Y A N Q U I _   
      _ T H E R E I N _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #922 🟪 rarity:0.31 ⏱️ 0:01:57.285684

📜 2 sessions
🌌 🌌 🦄
🌌 🦄 🌌
🌌 🌌 🌌
Rarity: 0.31 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #769 🥳 30 ⏱️ 0:00:40.583566

🤔 30 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+1      [     1] &-tekens  
    @+2      [     2] -cijferig 
    @+3      [     3] -e-mail   
    @+99672  [ 99672] ex        q4  ? ␅
    @+99672  [ 99672] ex        q5  ? after
    @+149358 [149358] huis      q6  ? ␅
    @+149358 [149358] huis      q7  ? after
    @+161910 [161910] izabel    q12 ? ␅
    @+161910 [161910] izabel    q13 ? after
    @+165011 [165011] ju        q16 ? ␅
    @+165011 [165011] ju        q17 ? after
    @+165148 [165148] judo      q24 ? ␅
    @+165148 [165148] judo      q25 ? after
    @+165236 [165236] juk       q26 ? ␅
    @+165236 [165236] juk       q27 ? after
    @+165254 [165254] juli      q28 ? ␅
    @+165254 [165254] juli      q29 ? it
    @+165254 [165254] juli      done. it
    @+165333 [165333] jungle    q22 ? ␅
    @+165333 [165333] jungle    q23 ? before
    @+165659 [165659] ka        q18 ? ␅
    @+165659 [165659] ka        q19 ? before
    @+168175 [168175] kano      q14 ? ␅
    @+168175 [168175] kano      q15 ? before
    @+174458 [174458] kind      q8  ? ␅
    @+174458 [174458] kind      q9  ? before
    @+199621 [199621] lijk      q0  ? ␅
    @+199621 [199621] lijk      q1  ? after
    @+199621 [199621] lijk      q2  ? ␅
    @+199621 [199621] lijk      q3  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1236 🥳 40 ⏱️ 0:00:50.570932

🤔 40 attempts
📜 1 sessions

    @       [    0] aa            
    @+49063 [49063] disturb       q4  ? ␅
    @+49063 [49063] disturb       q5  ? after
    @+50446 [50446] down          q14 ? ␅
    @+50446 [50446] down          q15 ? after
    @+50635 [50635] doze          q20 ? ␅
    @+50635 [50635] doze          q21 ? after
    @+50716 [50716] drag          q22 ? ␅
    @+50716 [50716] drag          q23 ? after
    @+50766 [50766] drain         q24 ? ␅
    @+50766 [50766] drain         q25 ? after
    @+50782 [50782] drama         q26 ? ␅
    @+50782 [50782] drama         q27 ? after
    @+50804 [50804] dramaturg     q28 ? ␅
    @+50804 [50804] dramaturg     q29 ? after
    @+50815 [50815] drammed       q30 ? ␅
    @+50815 [50815] drammed       q31 ? after
    @+50819 [50819] drams         q32 ? ␅
    @+50819 [50819] drams         q33 ? after
    @+50821 [50821] dramshops     q36 ? ␅
    @+50821 [50821] dramshops     q37 ? after
    @+50822 [50822] drank         q38 ? ␅
    @+50822 [50822] drank         q39 ? it
    @+50822 [50822] drank         done. it
    @+50823 [50823] drapabilities q34 ? ␅
    @+50823 [50823] drapabilities q35 ? before
    @+50826 [50826] drape         q18 ? ␅
    @+50826 [50826] drape         q19 ? before
    @+51212 [51212] drop          q16 ? ␅
    @+51212 [51212] drop          q17 ? before
    @+51984 [51984] dusk          q13 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1662 🥳 6 ⏱️ 0:01:44.966206

📜 1 sessions
💰 score: 18

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:WANNA n n n n n remain:5495
    ⬜⬜⬜⬜⬜ tried:MIMIC n n n n n remain:2546
    ⬜⬜⬜⬜⬜ tried:BOOBS n n n n n remain:433
    ⬜⬜⬜⬜🟨 tried:PHPHT n n n n m remain:52
    ⬜🟩🟨⬜⬜ tried:GUTTY n Y m n n remain:3
    🟩🟩⬜⬜🟩 tried:TUQUE Y Y n n Y remain:2

    Undos used: 4

      2 words remaining
    x 9 unused letters
    = 18 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1805 😦 15 ⏱️ 0:03:07.141921

📜 1 sessions
💰 score: 2390

    4/6
    AROSE ⬜🟩⬜⬜🟨
    TRIED 🟨🟩⬜🟨⬜
    CREPT ⬜🟩🟨🟩🟩
    ERUPT 🟩🟩🟩🟩🟩
    5/6
    ERUPT 🟨⬜⬜⬜🟩
    LEAST 🟨🟨⬜⬜🟩
    FILET ⬜⬜🟨🟨🟩
    BAKED ⬜⬜🟨🟨⬜
    KNELT 🟩🟩🟩🟩🟩
    6/6
    ????? ⬜⬜🟨🟨⬜
    ????? 🟨🟩⬜🟩⬜
    ????? 🟩🟩⬜🟩🟩
    ????? ⬜⬜🟨⬜⬜
    ????? 🟩🟩⬜🟩🟩
    ????? 🟩🟩⬜🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1782 🥳 score:23 ⏱️ 0:01:45.687672

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. ROTOR attempts:4 score:4
2. STEEP attempts:8 score:8
3. OCCUR attempts:5 score:5
4. JUROR attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1782 🥳 score:53 ⏱️ 0:02:05.468814

📜 1 sessions

Octordle Classic

1. SHADY attempts:4 score:4
2. MOULT attempts:6 score:6
3. BASIS attempts:11 score:11
4. RAPID attempts:9 score:9
5. TWIXT attempts:3 score:3
6. MANGY attempts:7 score:7
7. OZONE attempts:8 score:8
8. SPEAK attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1762 🥳 score:39 ⏱️ 0:03:12.495047

📜 1 sessions

Sedecordle Classic sedecordle.com

1. DYING attempts:15 score:1
2. PROSE attempts:9 score:5
3. DUMPY attempts:17 score:1
4. ROAST attempts:3 score:7
5. SCREE attempts:7 score:0
6. ERODE attempts:18 score:7
7. NEIGH attempts:12 score:1
8. BREAD attempts:16 score:2
9. REBAR attempts:13 score:1
10. MEDAL attempts:19 score:3
11. FETCH attempts:20 score:2
12. COVET attempts:5 score:0
13. ROUTE attempts:10 score:1
14. BUGLE attempts:14 score:0
15. SETUP attempts:8 score:0
16. VERSO attempts:4 score:8

# [squareword.org](squareword.org) 🧩 #1775 🥳 8 ⏱️ 0:02:06.704836

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟨
    🟨 🟨 🟨 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    R E M I T
    A L O N E
    D I C T A
    O T H E R
    N E A R S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1712 🥳 100 ⏱️ 0:00:33.672682

🤔 101 attempts
📜 1 sessions
🫧 4 chat sessions
⁉️ 14 chat prompts
🤖 14 glm-5.3-flash:cloud replies
🥵  2 😎  9 🥶 77 🧊 12

      $1 #101 advertisement    100.00°C 🥳 1000‰  ~89 used:0 [88]   source:glm
      $2  #90 logo              38.92°C 🥵  972‰   ~1 used:3 [0]    source:glm
      $3  #84 banner            34.45°C 🥵  957‰   ~2 used:3 [1]    source:glm
      $4  #75 memo              27.10°C 😎  830‰   ~3 used:0 [2]    source:glm
      $5  #58 emblem            26.96°C 😎  826‰   ~8 used:3 [7]    source:glm
      $6  #97 brand             26.27°C 😎  796‰   ~4 used:0 [3]    source:glm
      $7  #17 horoscope         24.14°C 😎  688‰  ~11 used:8 [10]   source:glm
      $8  #60 memorandum        23.68°C 😎  666‰   ~7 used:2 [6]    source:glm
      $9  #32 daybook           22.18°C 😎  534‰   ~9 used:3 [8]    source:glm
     $10  #95 stamp             20.35°C 😎  276‰   ~5 used:0 [4]    source:glm
     $11  #67 catalog           20.13°C 😎  248‰   ~6 used:0 [5]    source:glm
     $12  #41 sign              19.44°C 😎  116‰  ~10 used:3 [9]    source:glm
     $13  #88 icon              18.88°C 🥶        ~15 used:0 [14]   source:glm
     $90  #23 prognostication   -0.13°C 🧊        ~90 used:0 [89]   source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1745 🥳 368 ⏱️ 0:02:39.704526

🤔 369 attempts
📜 1 sessions
🫧 16 chat sessions
⁉️ 71 chat prompts
🤖 71 glm-5.3-flash:cloud replies
🔥   2 🥵   9 😎  54 🥶 257 🧊  46

      $1 #369 touriste            100.00°C 🥳 1000‰ ~323 used:0  [322]  source:glm
      $2 #366 visiteur             46.28°C 🔥  994‰   ~1 used:1  [0]    source:glm
      $3 #361 promeneur            44.61°C 🔥  993‰   ~2 used:0  [1]    source:glm
      $4  #83 accueillant          42.08°C 🥵  985‰  ~65 used:62 [64]   source:glm
      $5 #294 pittoresque          38.60°C 🥵  969‰  ~41 used:15 [40]   source:glm
      $6 #341 passant              38.12°C 🥵  964‰   ~5 used:2  [4]    source:glm
      $7 #325 village              37.48°C 🥵  959‰   ~6 used:2  [5]    source:glm
      $8 #330 habitant             37.29°C 🥵  955‰   ~7 used:2  [6]    source:glm
      $9 #348 flâneur              34.01°C 🥵  920‰   ~3 used:0  [2]    source:glm
     $10 #117 hospitalité          33.65°C 🥵  914‰  ~63 used:31 [62]   source:glm
     $11 #120 charmant             33.17°C 🥵  909‰  ~42 used:17 [41]   source:glm
     $13 #334 balade               32.27°C 😎  897‰   ~8 used:0  [7]    source:glm
     $67 #256 enchanter            21.05°C 🥶        ~72 used:0  [71]   source:glm
    $324 #189 magnétique           -0.17°C 🧊       ~324 used:0  [323]  source:glm
