# 2026-12-31

- 🔗 spaceword.org 🧩 2026-12-30 🏁 score 2172 ranked 20.8% 56/269 ⏱️ 2:14:50.167811
- 🔗 wordgrid 🧩 #943 🟪 rarity:0.11 ⏱️ 0:03:04.647030
- 🔗 alfagok.diginaut.net 🧩 #789 🥳 34 ⏱️ 0:00:43.853667
- 🔗 alphaguess.com 🧩 #1256 🥳 24 ⏱️ 0:00:42.618408
- 🔗 dontwordle.com 🧩 #1682 🥳 6 ⏱️ 0:01:30.526871
- 🔗 dictionary.com hurdle 🧩 #1825 🥳 19 ⏱️ 0:03:06.346148
- 🔗 Quordle Classic 🧩 #1802 🥳 score:22 ⏱️ 0:01:41.078123
- 🔗 Octordle Classic 🧩 #1802 🥳 score:57 ⏱️ 0:02:17.210470
- 🔗 Sedecordle Classic 🧩 #1782 🥳 score:50 ⏱️ 0:03:25.089142
- 🔗 squareword.org 🧩 #1795 🥳 8 ⏱️ 0:02:33.697879
- 🔗 cemantle.certitudes.org 🧩 #1732 🥳 364 ⏱️ 0:01:43.588889
- 🔗 cemantix.certitudes.org 🧩 #1765 🥳 79 ⏱️ 0:00:25.958104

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



# [spaceword.org](spaceword.org) 🧩 2026-12-30 🏁 score 2172 ranked 20.8% 56/269 ⏱️ 2:14:50.167811

📜 2 sessions
- tiles: 21/21
- score: 2172 bonus: +72
- rank: 56/269

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ J O _ _ B E L _   
      _ _ I N Q U I R E _   
      _ _ B E I N G _ E _   
      _ _ E _ _ _ S _ K _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #943 🟪 rarity:0.11 ⏱️ 0:03:04.647030

📜 2 sessions
🌌 🌌 🦄
🦄 🌌 🦄
🦄 🌌 🦄
Rarity: 0.11 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #789 🥳 34 ⏱️ 0:00:43.853667

🤔 34 attempts
📜 1 sessions

    @        [     0] &-teken  
    @+199620 [199620] lijk     q0  ? ␅
    @+199620 [199620] lijk     q1  ? after
    @+199620 [199620] lijk     q2  ? ␅
    @+199620 [199620] lijk     q3  ? after
    @+299493 [299493] schroot  q4  ? ␅
    @+299493 [299493] schroot  q5  ? after
    @+349269 [349269] vakantie q6  ? ␅
    @+349269 [349269] vakantie q7  ? after
    @+352829 [352829] ver      q10 ? ␅
    @+352829 [352829] ver      q11 ? after
    @+363414 [363414] verzout  q12 ? ␅
    @+363414 [363414] verzout  q13 ? after
    @+365348 [365348] vis      q16 ? ␅
    @+365348 [365348] vis      q17 ? after
    @+365429 [365429] viseer   q28 ? ␅
    @+365429 [365429] viseer   q29 ? after
    @+365467 [365467] vishaak  q30 ? ␅
    @+365467 [365467] vishaak  q31 ? after
    @+365480 [365480] visie    q32 ? ␅
    @+365480 [365480] visie    q33 ? it
    @+365480 [365480] visie    done. it
    @+365511 [365511] visite   q24 ? ␅
    @+365511 [365511] visite   q25 ? before
    @+365679 [365679] visserij q22 ? ␅
    @+365679 [365679] visserij q23 ? before
    @+366023 [366023] vivat    q20 ? ␅
    @+366023 [366023] vivat    q21 ? before
    @+366699 [366699] vlieg    q18 ? ␅
    @+366699 [366699] vlieg    q19 ? before
    @+368420 [368420] voetbal  q15 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1256 🥳 24 ⏱️ 0:00:42.618408

🤔 24 attempts
📜 1 sessions

    @       [    0] aa         
    @+1     [    1] aah        
    @+2     [    2] aahed      
    @+3     [    3] aahing     
    @+24522 [24522] carabin    q4  ? ␅
    @+24522 [24522] carabin    q5  ? after
    @+27555 [27555] chat       q10 ? ␅
    @+27555 [27555] chat       q11 ? after
    @+29069 [29069] chromo     q12 ? ␅
    @+29069 [29069] chromo     q13 ? after
    @+29846 [29846] city       q14 ? ␅
    @+29846 [29846] city       q15 ? after
    @+29862 [29862] civil      q22 ? ␅
    @+29862 [29862] civil      q23 ? it
    @+29862 [29862] civil      done. it
    @+29912 [29912] clad       q20 ? ␅
    @+29912 [29912] clad       q21 ? before
    @+30013 [30013] clan       q18 ? ␅
    @+30013 [30013] clan       q19 ? before
    @+30228 [30228] clavi      q16 ? ␅
    @+30228 [30228] clavi      q17 ? before
    @+30622 [30622] clitorides q8  ? ␅
    @+30622 [30622] clitorides q9  ? before
    @+36722 [36722] cos        q6  ? ␅
    @+36722 [36722] cos        q7  ? before
    @+49063 [49063] disturb    q2  ? ␅
    @+49063 [49063] disturb    q3  ? before
    @+98135 [98135] mac        q0  ? ␅
    @+98135 [98135] mac        q1  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1682 🥳 6 ⏱️ 0:01:30.526871

📜 1 sessions
💰 score: 80

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:SUNNS n n n n n remain:4267
    ⬜⬜⬜⬜⬜ tried:DOODY n n n n n remain:1612
    ⬜⬜⬜⬜⬜ tried:IMMIX n n n n n remain:738
    ⬜⬜⬜⬜⬜ tried:PHPHT n n n n n remain:296
    ⬜⬜🟨⬜⬜ tried:CRACK n n m n n remain:36
    ⬜🟩⬜⬜⬜ tried:QAJAQ n Y n n n remain:10

    Undos used: 3

      10 words remaining
    x 8 unused letters
    = 80 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1825 🥳 19 ⏱️ 0:03:06.346148

📜 1 sessions
💰 score: 9700

    5/6
    RALES ⬜⬜🟨🟨⬜
    LITHE 🟨⬜⬜⬜🟩
    BOULE ⬜⬜🟩🟨🟩
    FLUME ⬜🟩🟩⬜🟩
    ELUDE 🟩🟩🟩🟩🟩
    5/6
    ELUDE ⬜🟩⬜⬜🟩
    PLATE ⬜🟩⬜⬜🟩
    CLIME ⬜🟩⬜⬜🟩
    GLOBE 🟩🟩🟩⬜🟩
    GLOVE 🟩🟩🟩🟩🟩
    4/6
    GLOVE ⬜🟨🟨🟨🟨
    LOVED 🟨🟩🟩🟩⬜
    NOVEL ⬜🟩🟩🟩🟩
    HOVEL 🟩🟩🟩🟩🟩
    4/6
    HOVEL ⬜🟨⬜🟨⬜
    SENOR ⬜🟨⬜🟨⬜
    ABODE ⬜⬜🟩⬜🟩
    QUOTE 🟩🟩🟩🟩🟩
    Final 1/2
    UNTIE 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1802 🥳 score:22 ⏱️ 0:01:41.078123

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. FJORD attempts:7 score:7
2. MERCY attempts:5 score:5
3. MYRRH attempts:4 score:4
4. TAUNT attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1802 🥳 score:57 ⏱️ 0:02:17.210470

📜 1 sessions

Octordle Classic

1. INDEX attempts:10 score:10
2. AFOUL attempts:7 score:7
3. LABOR attempts:5 score:5
4. QUIET attempts:3 score:3
5. BEACH attempts:8 score:8
6. LIVID attempts:9 score:9
7. BUTTE attempts:4 score:4
8. STUNK attempts:11 score:11

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1782 🥳 score:50 ⏱️ 0:03:25.089142

📜 1 sessions

Sedecordle Classic sedecordle.com

1. OUNCE attempts:9 score:0
2. FORTH attempts:12 score:9
3. CACHE attempts:6 score:0
4. LILAC attempts:10 score:6
5. SONIC attempts:18 score:1
6. STEAM attempts:7 score:9
7. GREEN attempts:13 score:1
8. SPAWN attempts:14 score:3
9. LOFTY attempts:11 score:1
10. ABODE attempts:17 score:1
11. CURVE attempts:4 score:0
12. JUMBO attempts:18 score:4
13. CREAM attempts:8 score:0
14. WORSE attempts:15 score:8
15. MOODY attempts:16 score:1
16. PEACH attempts:5 score:6

# [squareword.org](squareword.org) 🧩 #1795 🥳 8 ⏱️ 0:02:33.697879

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟨 🟩 🟩 🟨
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟩 🟨 🟩
    🟨 🟩 🟩 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S N A I L
    T O N N E
    E V O K E
    W A D E R
    S E E D Y

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1732 🥳 364 ⏱️ 0:01:43.588889

🤔 365 attempts
📜 1 sessions
🫧 12 chat sessions
⁉️ 56 chat prompts
🤖 56 glm-5.3-flash:cloud replies
🥵   9 😎  35 🥶 272 🧊  48

      $1 #365 availability        100.00°C 🥳 1000‰ ~317 used:0  [316]  source:glm
      $2 #344 compatibility        38.61°C 🥵  984‰   ~6 used:4  [5]    source:glm
      $3 #297 adaptability         37.38°C 🥵  980‰  ~30 used:16 [29]   source:glm
      $4 #301 mobility             33.79°C 🥵  960‰  ~29 used:12 [28]   source:glm
      $5 #343 interchangeability   33.72°C 🥵  958‰   ~4 used:3  [3]    source:glm
      $6 #350 substitutability     33.04°C 🥵  953‰   ~2 used:2  [1]    source:glm
      $7 #331 responsiveness       32.95°C 🥵  951‰   ~5 used:3  [4]    source:glm
      $8 #281 flexibility          31.90°C 🥵  940‰   ~7 used:7  [6]    source:glm
      $9 #336 transferability      31.24°C 🥵  926‰   ~3 used:2  [2]    source:glm
     $10 #352 readiness            29.84°C 🥵  910‰   ~1 used:1  [0]    source:glm
     $11 #225 variability          28.65°C 😎  882‰  ~41 used:8  [40]   source:glm
     $12 #361 interoperability     28.52°C 😎  876‰   ~8 used:0  [7]    source:glm
     $46 #278 spread               18.68°C 🥶        ~49 used:0  [48]   source:glm
    $318 #126 force                -0.08°C 🧊       ~318 used:0  [317]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1765 🥳 79 ⏱️ 0:00:25.958104

🤔 80 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 10 chat prompts
🤖 10 glm-5.3-flash:cloud replies
🥵  1 😎 24 🥶 46 🧊  8

     $1 #80 réacteur      100.00°C 🥳 1000‰ ~72 used:0 [71]  source:glm
     $2 #29 combustion     39.85°C 🥵  960‰  ~1 used:9 [0]   source:glm
     $3 #49 soupape        34.91°C 😎  894‰ ~23 used:2 [22]  source:glm
     $4 #64 carburateur    34.52°C 😎  881‰  ~2 used:1 [1]   source:glm
     $5 #66 cylindre       32.84°C 😎  837‰  ~3 used:0 [2]   source:glm
     $6 #20 gaz            32.36°C 😎  813‰ ~25 used:3 [24]  source:glm
     $7 #41 kérosène       32.24°C 😎  810‰  ~4 used:0 [3]   source:glm
     $8 #55 échappement    31.91°C 😎  798‰  ~5 used:0 [4]   source:glm
     $9 #65 culasse        30.91°C 😎  758‰  ~6 used:0 [5]   source:glm
    $10 #24 vanne          30.61°C 😎  742‰ ~24 used:2 [23]  source:glm
    $11 #52 moteur         30.14°C 😎  717‰  ~7 used:0 [6]   source:glm
    $12 #33 carburant      29.98°C 😎  702‰  ~8 used:0 [7]   source:glm
    $27 #71 vilebrequin    23.34°C 🥶       ~27 used:0 [26]  source:glm
    $73  #9 parapluie      -0.13°C 🧊       ~73 used:0 [72]  source:glm
