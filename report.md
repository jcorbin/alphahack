# 2026-12-02

- 🔗 spaceword.org 🧩 2026-12-01 🏁 score 2170 ranked 29.2% 86/295 ⏱️ 1:49:44.807230
- 🔗 wordgrid 🧩 #914 🟪 rarity:0.18 ⏱️ 0:01:59.465930
- 🔗 alfagok.diginaut.net 🧩 #760 🥳 36 ⏱️ 0:00:51.375098
- 🔗 alphaguess.com 🧩 #1227 🥳 26 ⏱️ 0:00:36.147440
- 🔗 dontwordle.com 🧩 #1653 🥳 6 ⏱️ 0:01:35.798196
- 🔗 dictionary.com hurdle 🧩 #1796 🥳 19 ⏱️ 0:03:36.484760
- 🔗 Quordle Classic 🧩 #1773 🥳 score:20 ⏱️ 0:01:25.405663
- 🔗 Octordle Classic 🧩 #1773 😦 score:73 ⏱️ 0:01:37.917055
- 🔗 Sedecordle Classic 🧩 #1753 🥳 score:43 ⏱️ 0:04:05.953358
- 🔗 cemantix.certitudes.org 🧩 #1736 🥳 99 ⏱️ 0:00:36.265106
- 🔗 cemantle.certitudes.org 🧩 #1703 🥳 87 ⏱️ 0:00:27.166499
- 🔗 squareword.org 🧩 #1766 🥳 8 ⏱️ 0:02:30.958480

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



# [spaceword.org](spaceword.org) 🧩 2026-12-01 🏁 score 2170 ranked 29.2% 86/295 ⏱️ 1:49:44.807230

📜 5 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 86/295

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ V _ J _ _ _   
      _ _ G _ O _ O F _ _   
      _ _ I N D O L E _ _   
      _ _ F A K E E R _ _   
      _ _ T E A _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #914 🟪 rarity:0.18 ⏱️ 0:01:59.465930

📜 2 sessions
🌌 🌌 🦄
🌌 🦄 🦄
🌌 🦄 🌌
Rarity: 0.18 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #760 🥳 36 ⏱️ 0:00:51.375098

🤔 36 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+199623 [199623] lijk       q0  ? ␅
    @+199623 [199623] lijk       q1  ? after
    @+199623 [199623] lijk       q2  ? ␅
    @+199623 [199623] lijk       q3  ? after
    @+299310 [299310] schro      q4  ? ␅
    @+299310 [299310] schro      q5  ? after
    @+349281 [349281] vakantie   q6  ? ␅
    @+349281 [349281] vakantie   q7  ? after
    @+352845 [352845] ver        q10 ? ␅
    @+352845 [352845] ver        q11 ? after
    @+363430 [363430] verzout    q12 ? ␅
    @+363430 [363430] verzout    q13 ? after
    @+368437 [368437] voetbal    q14 ? ␅
    @+368437 [368437] voetbal    q15 ? after
    @+370286 [370286] voor       q16 ? ␅
    @+370286 [370286] voor       q17 ? after
    @+370678 [370678] voord      q22 ? ␅
    @+370678 [370678] voord      q23 ? after
    @+370944 [370944] voorgezet  q24 ? ␅
    @+370944 [370944] voorgezet  q25 ? after
    @+370993 [370993] voorhoede  q28 ? ␅
    @+370993 [370993] voorhoede  q29 ? after
    @+371006 [371006] voorhoeven q32 ? ␅
    @+371006 [371006] voorhoeven q33 ? after
    @+371008 [371008] voorhoofd  q34 ? ␅
    @+371008 [371008] voorhoofd  q35 ? it
    @+371008 [371008] voorhoofd  done. it
    @+371019 [371019] voorhoud   q30 ? ␅
    @+371019 [371019] voorhoud   q31 ? before
    @+371050 [371050] voorjaar   q27 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1227 🥳 26 ⏱️ 0:00:36.147440

🤔 26 attempts
📜 1 sessions

    @        [     0] aa     
    @+1      [     1] aah    
    @+2      [     2] aahed  
    @+3      [     3] aahing 
    @+98136  [ 98136] mac    q0  ? ␅
    @+98136  [ 98136] mac    q1  ? after
    @+98136  [ 98136] mac    q2  ? ␅
    @+98136  [ 98136] mac    q3  ? after
    @+98136  [ 98136] mac    q4  ? ␅
    @+98136  [ 98136] mac    q5  ? after
    @+109918 [109918] ne     q10 ? ␅
    @+109918 [109918] ne     q11 ? after
    @+111468 [111468] no     q14 ? ␅
    @+111468 [111468] no     q15 ? after
    @+113831 [113831] nu     q16 ? ␅
    @+113831 [113831] nu     q17 ? after
    @+115061 [115061] odor   q18 ? ␅
    @+115061 [115061] odor   q19 ? after
    @+115191 [115191] office q24 ? ␅
    @+115191 [115191] office q25 ? it
    @+115191 [115191] office done. it
    @+115332 [115332] oil    q22 ? ␅
    @+115332 [115332] oil    q23 ? before
    @+115663 [115663] on     q20 ? ␅
    @+115663 [115663] on     q21 ? before
    @+116312 [116312] orb    q12 ? ␅
    @+116312 [116312] orb    q13 ? before
    @+122712 [122712] parol  q8  ? ␅
    @+122712 [122712] parol  q9  ? before
    @+147297 [147297] rho    q6  ? ␅
    @+147297 [147297] rho    q7  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1653 🥳 6 ⏱️ 0:01:35.798196

📜 1 sessions
💰 score: 40

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:EBBED n n n n n remain:5399
    ⬜⬜⬜⬜⬜ tried:HALAL n n n n n remain:1552
    ⬜⬜⬜⬜⬜ tried:IMMIX n n n n n remain:712
    ⬜⬜⬜⬜⬜ tried:YUKKY n n n n n remain:206
    ⬜🟨⬜⬜🟨 tried:FORGO n m n n m remain:11
    🟨⬜⬜🟩🟨 tried:OTTOS m n n Y m remain:5

    Undos used: 3

      5 words remaining
    x 8 unused letters
    = 40 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1796 🥳 19 ⏱️ 0:03:36.484760

📜 1 sessions
💰 score: 9700

    4/6
    ARISE ⬜⬜🟨⬜🟩
    TINGE ⬜🟩⬜🟩🟩
    BEDIM ⬜🟨⬜🟨⬜
    LIEGE 🟩🟩🟩🟩🟩
    5/6
    LIEGE 🟨⬜⬜⬜⬜
    SULFO ⬜🟨🟨⬜⬜
    ALBUM ⬜🟩⬜🟨⬜
    CAPIZ 🟨⬜🟨⬜⬜
    PLUCK 🟩🟩🟩🟩🟩
    4/6
    PLUCK ⬜⬜⬜⬜🟨
    KIERS 🟨⬜🟨⬜⬜
    OAKED 🟨⬜🟨🟨⬜
    EVOKE 🟩🟩🟩🟩🟩
    4/6
    EVOKE ⬜⬜🟩⬜⬜
    THORN ⬜⬜🟩🟩⬜
    SWORD ⬜⬜🟩🟩⬜
    GLORY 🟩🟩🟩🟩🟩
    Final 2/2
    CUTER 🟨🟨⬜🟨🟩
    RECUR 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1773 🥳 score:20 ⏱️ 0:01:25.405663

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. VAPOR attempts:4 score:4
2. VISTA attempts:3 score:3
3. SURGE attempts:6 score:6
4. LOGIC attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1773 😦 score:73 ⏱️ 0:01:37.917055

📜 1 sessions

Octordle Classic

1. HAVEN attempts:5 score:5
2. HUNCH attempts:13 score:-1
3. MANGO attempts:6 score:6
4. TIGHT attempts:13 score:13
5. QUILT attempts:11 score:11
6. FISHY attempts:7 score:7
7. INNER attempts:8 score:8
8. LLAMA attempts:9 score:9

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1753 🥳 score:43 ⏱️ 0:04:05.953358

📜 1 sessions

Sedecordle Classic sedecordle.com

1. ICILY attempts:18 score:1
2. CHINA attempts:3 score:8
3. INLAY attempts:15 score:1
4. VOICE attempts:9 score:5
5. BONEY attempts:13 score:1
6. CLICK attempts:7 score:3
7. CHAMP attempts:10 score:1
8. GRAVE attempts:17 score:0
9. SHUNT attempts:4 score:0
10. CHUNK attempts:5 score:4
11. LABOR attempts:14 score:1
12. GLAND attempts:16 score:4
13. PEACE attempts:6 score:0
14. FAINT attempts:11 score:6
15. TOXIC attempts:8 score:0
16. MADLY attempts:12 score:8

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1736 🥳 99 ⏱️ 0:00:36.265106

🤔 100 attempts
📜 2 sessions
🫧 3 chat sessions
⁉️ 12 chat prompts
🤖 12 glm-5.3-flash:cloud replies
🥵  2 😎  7 🥶 42 🧊 48

      $1 #100 répression      100.00°C 🥳 1000‰  ~52 used:0 [51]   source:glm
      $2  #86 coercition       39.90°C 🥵  975‰   ~1 used:0 [0]    source:glm
      $3  #99 oppression       37.31°C 🥵  952‰   ~2 used:0 [1]    source:glm
      $4  #78 blocus           31.95°C 😎  861‰   ~3 used:1 [2]    source:glm
      $5  #58 force            28.89°C 😎  715‰   ~9 used:4 [8]    source:glm
      $6  #94 emprisonnement   27.00°C 😎  588‰   ~4 used:0 [3]    source:glm
      $7  #75 entrave          25.74°C 😎  459‰   ~8 used:2 [7]    source:glm
      $8  #85 embargo          25.67°C 😎  454‰   ~5 used:0 [4]    source:glm
      $9  #97 enfermement      25.14°C 😎  407‰   ~6 used:0 [5]    source:glm
     $10  #95 encerclement     23.74°C 😎  256‰   ~7 used:0 [6]    source:glm
     $11  #29 blocage          21.88°C 🥶        ~10 used:5 [9]    source:glm
     $12  #93 sabordage        18.86°C 🥶        ~16 used:0 [15]   source:glm
     $13  #92 limitation       16.65°C 🥶        ~17 used:0 [16]   source:glm
     $53  #45 point            -0.22°C 🧊        ~53 used:0 [52]   source:glm

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1703 🥳 87 ⏱️ 0:00:27.166499

🤔 88 attempts
📜 1 sessions
🫧 4 chat sessions
⁉️ 14 chat prompts
🤖 14 glm-5.3-flash:cloud replies
😱  1 🔥  7 🥵 14 😎 25 🥶 39 🧊  1

     $1 #88 luxury        100.00°C 🥳 1000‰ ~87 used:0  [86]  source:glm
     $2 #70 luxurious      73.05°C 😱  999‰  ~4 used:12 [3]   source:glm
     $3 #20 opulent        58.21°C 🔥  997‰  ~8 used:9  [7]   source:glm
     $4 #42 upscale        54.33°C 🔥  996‰  ~7 used:4  [6]   source:glm
     $5 #33 opulence       53.22°C 🔥  995‰  ~5 used:2  [4]   source:glm
     $6 #60 ritzy          52.04°C 🔥  993‰  ~6 used:2  [5]   source:glm
     $7 #48 deluxe         51.06°C 🔥  992‰  ~1 used:1  [0]   source:glm
     $8 #71 plush          49.71°C 🔥  991‰  ~2 used:0  [1]   source:glm
     $9 #77 palatial       49.57°C 🔥  990‰  ~3 used:0  [2]   source:glm
    $10 #58 posh           49.47°C 🥵  989‰  ~9 used:0  [8]   source:glm
    $11 #63 swanky         48.05°C 🥵  987‰ ~10 used:0  [9]   source:glm
    $24 #49 elegant        34.16°C 😎  899‰ ~23 used:0  [22]  source:glm
    $49 #61 star           20.50°C 🥶       ~48 used:0  [47]  source:glm
    $88  #6 stapler        -8.18°C 🧊       ~88 used:0  [87]  source:glm

# [squareword.org](squareword.org) 🧩 #1766 🥳 8 ⏱️ 0:02:30.958480

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    T A M E D
    U S A G E
    B I N G E
    E D G E D
    R E E D S
