# 2026-12-10

- 🔗 spaceword.org 🧩 2026-12-09 🏁 score 2165 ranked 37.2% 103/277 ⏱️ 0:46:06.627796
- 🔗 wordgrid 🧩 #921 🟪 rarity:0.21 ⏱️ 0:02:05.917276
- 🔗 alfagok.diginaut.net 🧩 #768 🥳 32 ⏱️ 0:00:38.019455
- 🔗 alphaguess.com 🧩 #1235 🥳 28 ⏱️ 0:00:26.150407
- 🔗 cemantix.certitudes.org 🧩 #1744 🥳 82 ⏱️ 0:00:28.342927
- 🔗 cemantle.certitudes.org 🧩 #1711 🥳 293 ⏱️ 0:01:21.692408
- 🔗 dontwordle.com 🧩 #1661 🥳 6 ⏱️ 0:01:24.828448
- 🔗 dictionary.com hurdle 🧩 #1804 🥳 19 ⏱️ 0:02:47.761328
- 🔗 Quordle Classic 🧩 #1781 🥳 score:23 ⏱️ 0:01:55.158395
- 🔗 Octordle Classic 🧩 #1781 🥳 score:67 ⏱️ 0:01:34.471328
- 🔗 Sedecordle Classic 🧩 #1761 🥳 score:42 ⏱️ 0:03:57.629615
- 🔗 squareword.org 🧩 #1774 🥳 8 ⏱️ 0:02:09.789183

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








# [spaceword.org](spaceword.org) 🧩 2026-12-09 🏁 score 2165 ranked 37.2% 103/277 ⏱️ 0:46:06.627796

📜 3 sessions
- tiles: 21/21
- score: 2165 bonus: +65
- rank: 103/277

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ U _ _ _ _ _   
      _ _ C I N Q _ _ _ _   
      _ _ _ _ C _ F _ D _   
      _ _ V E L O U T E _   
      _ _ _ W E E N I E _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #921 🟪 rarity:0.21 ⏱️ 0:02:05.917276

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🦄
🦄 🦄 🦄
Rarity: 0.21 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #768 🥳 32 ⏱️ 0:00:38.019455

🤔 32 attempts
📜 1 sessions

    @        [     0] &-teken        
    @+786    [   786] aan            q12 ? ␅
    @+786    [   786] aan            q13 ? after
    @+893    [   893] aanbid         q24 ? ␅
    @+893    [   893] aanbid         q25 ? after
    @+958    [   958] aanblik        q26 ? ␅
    @+958    [   958] aanblik        q27 ? after
    @+963    [   963] aanbod         q28 ? ␅
    @+963    [   963] aanbod         q29 ? igt
    @+963    [   963] aanbod         q30 ? ␅
    @+963    [   963] aanbod         q31 ? it
    @+963    [   963] aanbod         done. it
    @+1029   [  1029] aanbrand       q22 ? ␅
    @+1029   [  1029] aanbrand       q23 ? before
    @+1273   [  1273] aandik         q20 ? ␅
    @+1273   [  1273] aandik         q21 ? before
    @+1767   [  1767] aangemonsterde q18 ? ␅
    @+1767   [  1767] aangemonsterde q19 ? before
    @+2747   [  2747] aanlokkelijk   q16 ? ␅
    @+2747   [  2747] aanlokkelijk   q17 ? before
    @+4713   [  4713] aardappelschil q14 ? ␅
    @+4713   [  4713] aardappelschil q15 ? before
    @+8646   [  8646] af             q10 ? ␅
    @+8646   [  8646] af             q11 ? before
    @+24874  [ 24874] bad            q8  ? ␅
    @+24874  [ 24874] bad            q9  ? before
    @+49802  [ 49802] boks           q6  ? ␅
    @+49802  [ 49802] boks           q7  ? before
    @+99672  [ 99672] ex             q4  ? ␅
    @+99672  [ 99672] ex             q5  ? before
    @+199623 [199623] lijk           q3  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1235 🥳 28 ⏱️ 0:00:26.150407

🤔 28 attempts
📜 1 sessions

    @        [     0] aa      
    @+2      [     2] aahed   
    @+98136  [ 98136] mac     q0  ? ␅
    @+98136  [ 98136] mac     q1  ? after
    @+98136  [ 98136] mac     q2  ? ␅
    @+98136  [ 98136] mac     q3  ? after
    @+98136  [ 98136] mac     q4  ? ␅
    @+98136  [ 98136] mac     q5  ? after
    @+98136  [ 98136] mac     q6  ? ␅
    @+98136  [ 98136] mac     q7  ? after
    @+98136  [ 98136] mac     q8  ? ␅
    @+98136  [ 98136] mac     q9  ? after
    @+122711 [122711] parol   q12 ? ␅
    @+122711 [122711] parol   q13 ? after
    @+134989 [134989] prop    q14 ? ␅
    @+134989 [134989] prop    q15 ? after
    @+137995 [137995] quetzal q18 ? ␅
    @+137995 [137995] quetzal q19 ? after
    @+139495 [139495] rate    q20 ? ␅
    @+139495 [139495] rate    q21 ? after
    @+139799 [139799] re      q22 ? ␅
    @+139799 [139799] re      q23 ? after
    @+139993 [139993] real    q26 ? ␅
    @+139993 [139993] real    q27 ? it
    @+139993 [139993] real    done. it
    @+140312 [140312] reb     q24 ? ␅
    @+140312 [140312] reb     q25 ? before
    @+141002 [141002] recon   q16 ? ␅
    @+141002 [141002] recon   q17 ? before
    @+147296 [147296] rho     q10 ? ␅
    @+147296 [147296] rho     q11 ? before

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1744 🥳 82 ⏱️ 0:00:28.342927

🤔 83 attempts
📜 2 sessions
🫧 3 chat sessions
⁉️ 8 chat prompts
🤖 8 glm-5.3-flash:cloud replies
🔥  3 🥵 10 😎 21 🥶 31 🧊 17

     $1 #83 urbain           100.00°C 🥳 1000‰ ~66 used:0 [65]  source:glm
     $2 #79 ville             59.77°C 🔥  995‰  ~1 used:0 [0]   source:glm
     $3 #72 urbanisation      58.92°C 🔥  992‰  ~2 used:1 [1]   source:glm
     $4 #78 métropolisation   58.33°C 🔥  991‰  ~3 used:0 [2]   source:glm
     $5 #80 agglomération     53.08°C 🥵  978‰  ~4 used:0 [3]   source:glm
     $6 #40 aménagement       50.93°C 🥵  973‰ ~12 used:3 [11]  source:glm
     $7 #71 territoire        50.89°C 🥵  972‰  ~5 used:0 [4]   source:glm
     $8 #53 paysager          50.14°C 🥵  971‰  ~6 used:1 [5]   source:glm
     $9 #73 urbanisme         49.52°C 🥵  968‰  ~7 used:0 [6]   source:glm
    $10 #62 espace            48.49°C 🥵  966‰  ~8 used:0 [7]   source:glm
    $11 #82 quartier          47.78°C 🥵  965‰  ~9 used:0 [8]   source:glm
    $15 #69 revitalisation    37.85°C 😎  893‰ ~14 used:0 [13]  source:glm
    $36 #51 nature            19.09°C 🥶       ~36 used:0 [35]  source:glm
    $67  #6 girafe            -0.75°C 🧊       ~67 used:0 [66]  source:glm

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1711 🥳 293 ⏱️ 0:01:21.692408

🤔 294 attempts
📜 1 sessions
🫧 11 chat sessions
⁉️ 52 chat prompts
🤖 52 glm-5.3-flash:cloud replies
🔥   3 🥵   6 😎  83 🥶 187 🧊  14

      $1 #294 tremendous         100.00°C 🥳 1000‰ ~280 used:0  [279]  source:glm
      $2 #278 immense             76.22°C 🔥  998‰   ~2 used:4  [1]    source:glm
      $3 #281 enormous            74.43°C 🔥  997‰   ~1 used:2  [0]    source:glm
      $4 #260 immeasurable        63.07°C 🔥  990‰   ~3 used:4  [2]    source:glm
      $5 #275 vast                47.68°C 🥵  973‰   ~4 used:0  [3]    source:glm
      $6 #290 massive             47.60°C 🥵  972‰   ~5 used:0  [4]    source:glm
      $7 #280 colossal            43.12°C 🥵  951‰   ~6 used:0  [5]    source:glm
      $8 #253 boundless           41.86°C 🥵  946‰   ~9 used:2  [8]    source:glm
      $9 #265 limitless           40.37°C 🥵  938‰   ~7 used:0  [6]    source:glm
     $10 #284 extensive           38.60°C 🥵  919‰   ~8 used:0  [7]    source:glm
     $11 #109 dedication          35.63°C 😎  885‰  ~92 used:35 [91]   source:glm
     $12 #249 unstinting          35.04°C 😎  878‰  ~86 used:5  [85]   source:glm
     $94 #156 indefatigability    20.23°C 🥶        ~93 used:0  [92]   source:glm
    $281   #3 compass             -0.12°C 🧊       ~281 used:0  [280]  source:glm

# [dontwordle.com](dontwordle.com) 🧩 #1661 🥳 6 ⏱️ 0:01:24.828448

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:PEEVE n n n n n remain:5924
    ⬜⬜⬜⬜⬜ tried:SHOOS n n n n n remain:1420
    ⬜⬜⬜⬜⬜ tried:WUDDY n n n n n remain:464
    ⬜⬜⬜🟩⬜ tried:GRRRL n n n Y n remain:19
    🟨🟨⬜🟩⬜ tried:ANTRA m m n Y n remain:2
    ⬜🟩🟩🟩🟩 tried:BAIRN n Y Y Y Y remain:1

    Undos used: 2

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1804 🥳 19 ⏱️ 0:02:47.761328

📜 2 sessions
💰 score: 9700

    4/6
    SAGER 🟩⬜⬜🟨⬜
    STOKE 🟩🟨⬜⬜🟨
    SPENT 🟩🟨🟩⬜🟩
    SLEPT 🟩🟩🟩🟩🟩
    4/6
    SLEPT ⬜⬜🟨⬜⬜
    MADRE 🟨⬜⬜🟨🟨
    HOMER ⬜⬜🟨🟩🟩
    EMBER 🟩🟩🟩🟩🟩
    4/6
    EMBER 🟨⬜⬜⬜⬜
    TENDS ⬜🟨⬜⬜⬜
    OLIVE ⬜🟨🟩⬜🟩
    AGILE 🟩🟩🟩🟩🟩
    5/6
    AGILE ⬜⬜⬜⬜⬜
    BRUNT ⬜⬜🟨⬜⬜
    MODUS 🟨⬜🟨🟨⬜
    DUMPY 🟩🟩🟩⬜🟩
    DUMMY 🟩🟩🟩🟩🟩
    Final 2/2
    VOICE 🟨🟨🟩⬜🟩
    OVINE 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1781 🥳 score:23 ⏱️ 0:01:55.158395

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. MYRRH attempts:6 score:6
2. OUNCE attempts:5 score:5
3. SANDY attempts:4 score:4
4. BUDDY attempts:8 score:8

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1781 🥳 score:67 ⏱️ 0:01:34.471328

📜 1 sessions

Octordle Classic

1. METER attempts:10 score:10
2. PETAL attempts:9 score:9
3. SWING attempts:8 score:8
4. SNAKE attempts:6 score:6
5. STINT attempts:12 score:12
6. MUSHY attempts:11 score:11
7. SWEEP attempts:7 score:7
8. VALOR attempts:4 score:4

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1761 🥳 score:42 ⏱️ 0:03:57.629615

📜 1 sessions

Sedecordle Classic sedecordle.com

1. KNOWN attempts:16 score:1
2. SATYR attempts:10 score:6
3. QUEER attempts:13 score:1
4. THEME attempts:7 score:3
5. SPELT attempts:8 score:0
6. SHUSH attempts:16 score:8
7. EBONY attempts:4 score:0
8. SLIMY attempts:16 score:4
9. TULLE attempts:6 score:0
10. APTLY attempts:12 score:6
11. CLING attempts:15 score:1
12. BLUNT attempts:3 score:5
13. TREND attempts:11 score:1
14. PRICK attempts:9 score:1
15. AWASH attempts:14 score:1
16. BATTY attempts:5 score:4

# [squareword.org](squareword.org) 🧩 #1774 🥳 8 ⏱️ 0:02:09.789183

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟩 🟩 🟨
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S E A R S
    H A B I T
    A T O N E
    V E R S E
    E N T E R
