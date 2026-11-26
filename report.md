# 2026-11-27

- 🔗 spaceword.org 🧩 2026-11-26 🏁 score 2173 ranked 3.8% 11/293 ⏱️ 2:39:44.217840
- 🔗 wordgrid 🧩 #909 🟪 rarity:0.3 ⏱️ 0:02:14.570002
- 🔗 alfagok.diginaut.net 🧩 #755 🥳 46 ⏱️ 0:01:00.417972
- 🔗 alphaguess.com 🧩 #1222 🥳 6 ⏱️ 0:00:20.574377
- 🔗 dontwordle.com 🧩 #1648 🥳 6 ⏱️ 0:02:30.363594
- 🔗 dictionary.com hurdle 🧩 #1791 🥳 19 ⏱️ 0:04:02.453372
- 🔗 cemantix.certitudes.org 🧩 #1731 🥳 252 ⏱️ 0:01:49.268501
- 🔗 Quordle Classic 🧩 #1768 🥳 score:25 ⏱️ 0:01:48.324071
- 🔗 Octordle Classic 🧩 #1768 🥳 score:60 ⏱️ 0:02:06.177149
- 🔗 Sedecordle Classic 🧩 #1748 🥳 score:35 ⏱️ 0:03:09.307099
- 🔗 squareword.org 🧩 #1761 🥳 7 ⏱️ 0:02:37.334761
- 🔗 cemantle.certitudes.org 🧩 #1698 🥳 30 ⏱️ 0:00:12.816318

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



















# [spaceword.org](spaceword.org) 🧩 2026-11-26 🏁 score 2173 ranked 3.8% 11/293 ⏱️ 2:39:44.217840

📜 4 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 11/293

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ L I B _ _ _   
      _ _ _ _ _ _ E _ _ _   
      _ _ _ _ J A M _ _ _   
      _ _ _ _ O N E _ _ _   
      _ _ _ _ _ T A _ _ _   
      _ _ _ _ V I N _ _ _   
      _ _ _ _ _ Q _ _ _ _   
      _ _ _ _ H U T _ _ _   
      _ _ _ _ O E _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #-1 🟪 rarity:0.3 ⏱️ 0:02:14.570002

📜 2 sessions
🦄 🌌 🌌
🦄 🌌 🌌
🦄 🌌 🌌
Rarity: 0.3 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #755 🥳 46 ⏱️ 0:01:00.417972

🤔 46 attempts
📜 1 sessions

    @        [     0] &-teken                
    @+99672  [ 99672] ex                     q2  ? ␅
    @+99672  [ 99672] ex                     q3  ? after
    @+149358 [149358] huis                   q4  ? ␅
    @+149358 [149358] huis                   q5  ? after
    @+161913 [161913] izabel                 q8  ? ␅
    @+161913 [161913] izabel                 q9  ? after
    @+163454 [163454] jeugd                  q14 ? ␅
    @+163454 [163454] jeugd                  q15 ? after
    @+164235 [164235] joe                    q16 ? ␅
    @+164235 [164235] joe                    q17 ? after
    @+164381 [164381] jol                    q22 ? ␅
    @+164381 [164381] jol                    q23 ? after
    @+164420 [164420] jon                    q28 ? ␅
    @+164420 [164420] jon                    q29 ? after
    @+164439 [164439] jong                   q30 ? ␅
    @+164439 [164439] jong                   q31 ? after
    @+164446 [164446] jonge                  q32 ? ␅
    @+164446 [164446] jonge                  q33 ? after
    @+164460 [164460] jongeling              q36 ? ␅
    @+164460 [164460] jongeling              q37 ? after
    @+164466 [164466] jongelingsverenigingen q38 ? ␅
    @+164466 [164466] jongelingsverenigingen q39 ? after
    @+164468 [164468] jongeman               q44 ? ␅
    @+164468 [164468] jongeman               q45 ? it
    @+164468 [164468] jongeman               done. it
    @+164469 [164469] jongemannen            q42 ? ␅
    @+164469 [164469] jongemannen            q43 ? before
    @+164470 [164470] jongen                 q24 ? ␅
    @+164470 [164470] jongen                 q25 ? before
    @+164568 [164568] jongeren               q21 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1222 🥳 6 ⏱️ 0:00:20.574377

🤔 6 attempts
📜 1 sessions

    @       [    0] aa      
    @+1     [    1] aah     
    @+2     [    2] aahed   
    @+3     [    3] aahing  
    @+49063 [49063] disturb q2 ? ␅
    @+49063 [49063] disturb q3 ? after
    @+73594 [73594] guide   q4 ? ␅
    @+73594 [73594] guide   q5 ? it
    @+73594 [73594] guide   done. it
    @+98136 [98136] mac     q0 ? ␅
    @+98136 [98136] mac     q1 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1648 🥳 6 ⏱️ 0:02:30.363594

📜 2 sessions
💰 score: 12

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:GAMMA n n n n n remain:5731
    ⬜⬜⬜⬜⬜ tried:SHOJO n n n n n remain:1341
    ⬜⬜⬜⬜⬜ tried:VILLI n n n n n remain:433
    ⬜🟨⬜⬜⬜ tried:CRYPT n m n n n remain:39
    ⬜⬜⬜🟩🟩 tried:FEWER n n n Y Y remain:4
    ⬜🟨🟩🟩🟩 tried:RUDER n m Y Y Y remain:2

    Undos used: 4

      2 words remaining
    x 6 unused letters
    = 12 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1791 🥳 19 ⏱️ 0:04:02.453372

📜 2 sessions
💰 score: 9700

    4/6
    STARE 🟩⬜🟩⬜🟩
    SPALE 🟩⬜🟩⬜🟩
    HAWKS ⬜🟨⬜🟩🟨
    SNAKE 🟩🟩🟩🟩🟩
    5/6
    SNAKE ⬜⬜🟨🟨🟨
    RAKED 🟨🟩🟩🟩⬜
    FABLE ⬜🟩⬜⬜🟨
    EMOJI 🟨🟨⬜⬜⬜
    MAKER 🟩🟩🟩🟩🟩
    4/6
    MAKER ⬜🟨⬜⬜⬜
    SLAIN ⬜⬜🟩⬜⬜
    POACH ⬜⬜🟩🟨🟨
    CHAFF 🟩🟩🟩🟩🟩
    5/6
    CHAFF ⬜⬜🟨⬜⬜
    TALES 🟩🟨🟨⬜⬜
    TIDAL 🟩⬜⬜🟩🟩
    BANTY ⬜🟨🟩🟨⬜
    TONAL 🟩🟩🟩🟩🟩
    Final 1/2
    CHEAT 🟩🟩🟩🟩🟩

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1731 🥳 252 ⏱️ 0:01:49.268501

🤔 253 attempts
📜 1 sessions
🫧 12 chat sessions
⁉️ 57 chat prompts
🤖 57 glm-5.3-flash:cloud replies
🔥   2 🥵  19 😎  71 🥶 141 🧊  19

      $1 #253 imminent         100.00°C 🥳 1000‰ ~234 used:0  [233]  source:glm
      $2 #245 menace            39.09°C 🔥  992‰   ~2 used:2  [1]    source:glm
      $3 #251 danger            38.10°C 🔥  991‰   ~1 used:0  [0]    source:glm
      $4  #18 catastrophe       37.36°C 🥵  987‰  ~92 used:53 [91]   source:glm
      $5  #44 effondrement      36.73°C 🥵  986‰  ~91 used:31 [90]   source:glm
      $6  #30 désastre          33.43°C 🥵  975‰  ~89 used:13 [88]   source:glm
      $7 #135 implosion         32.92°C 🥵  970‰  ~14 used:6  [13]   source:glm
      $8 #248 urgence           32.89°C 🥵  969‰   ~3 used:1  [2]    source:glm
      $9  #37 cataclysme        32.67°C 🥵  966‰  ~15 used:6  [14]   source:glm
     $10 #247 panique           31.89°C 🥵  961‰   ~4 used:0  [3]    source:glm
     $11 #242 alarmant          31.26°C 🥵  954‰   ~5 used:1  [4]    source:glm
     $23 #187 banqueroute       26.91°C 😎  878‰  ~19 used:0  [18]   source:glm
     $94 #231 désespérant       17.40°C 🥶        ~93 used:0  [92]   source:glm
    $235   #9 tambour           -0.32°C 🧊       ~235 used:0  [234]  source:glm

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1768 🥳 score:25 ⏱️ 0:01:48.324071

📜 2 sessions

Quordle Classic m-w.com/games/quordle/

1. CRANE attempts:7 score:7
2. STEAM attempts:4 score:4
3. NINJA attempts:8 score:8
4. CHUCK attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1768 🥳 score:60 ⏱️ 0:02:06.177149

📜 1 sessions

Octordle Classic

1. BROIL attempts:6 score:6
2. TWEET attempts:12 score:12
3. STUFF attempts:5 score:5
4. TASTE attempts:3 score:3
5. PINTO attempts:10 score:10
6. PROBE attempts:7 score:7
7. TAMER attempts:9 score:9
8. SMALL attempts:8 score:8

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1748 🥳 score:35 ⏱️ 0:03:09.307099

📜 1 sessions

Sedecordle Classic sedecordle.com

1. AWASH attempts:15 score:1
2. HAIRY attempts:9 score:5
3. STEAL attempts:13 score:1
4. ALONE attempts:3 score:3
5. SHAVE attempts:15 score:1
6. HOIST attempts:15 score:6
7. MEANT attempts:4 score:0
8. UNLIT attempts:8 score:4
9. PLEAD attempts:11 score:1
10. THYME attempts:12 score:1
11. WELSH attempts:6 score:0
12. SHOVE attempts:7 score:6
13. ACRID attempts:10 score:1
14. POINT attempts:15 score:0
15. GOLEM attempts:5 score:0
16. TRAMP attempts:14 score:5

# [squareword.org](squareword.org) 🧩 #1761 🥳 7 ⏱️ 0:02:37.334761

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟩 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    W I D E N
    A N O D E
    R E N E W
    P R O M S
    S T R A Y

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1698 🥳 30 ⏱️ 0:00:12.816318

🤔 31 attempts
📜 2 sessions
🫧 2 chat sessions
⁉️ 5 chat prompts
🤖 5 glm-5.3-flash:cloud replies
🥵  1 😎  1 🥶 27 🧊  1

     $1 #31 fantasy    100.00°C 🥳 1000‰ ~30 used:0 [29]  source:glm
     $2 #18 dream       39.02°C 🥵  987‰  ~1 used:2 [0]   source:glm
     $3 #19 fluff       29.72°C 😎  781‰  ~2 used:2 [1]   source:glm
     $4 #26 duvet       17.63°C 🥶        ~4 used:1 [3]   source:glm
     $5  #6 pillow      17.53°C 🥶        ~3 used:4 [2]   source:glm
     $6 #22 spice       17.21°C 🥶        ~5 used:0 [4]   source:glm
     $7 #27 bedtime     15.54°C 🥶        ~6 used:0 [5]   source:glm
     $8 #16 comfort     15.02°C 🥶        ~7 used:0 [6]   source:glm
     $9  #2 cinnamon    13.80°C 🥶        ~8 used:1 [7]   source:glm
    $10 #24 cloud       13.43°C 🥶        ~9 used:0 [8]   source:glm
    $11 #17 cozy        12.49°C 🥶       ~10 used:0 [9]   source:glm
    $12 #23 bedding     12.34°C 🥶       ~11 used:0 [10]  source:glm
    $13 #21 scent       11.42°C 🥶       ~12 used:0 [11]  source:glm
    $31  #9 umbrella    -3.06°C 🧊       ~31 used:0 [30]  source:glm
