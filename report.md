# 2026-12-19

- 🔗 spaceword.org 🧩 2026-12-18 🏁 score 2173 ranked 8.1% 21/260 ⏱️ 2:45:05.304564
- 🔗 wordgrid 🧩 #931 🟪 rarity:0.4 ⏱️ 0:03:32.137305
- 🔗 alfagok.diginaut.net 🧩 #777 🥳 26 ⏱️ 0:00:32.545796
- 🔗 alphaguess.com 🧩 #1244 🥳 40 ⏱️ 0:01:15.389682
- 🔗 dontwordle.com 🧩 #1670 🥳 6 ⏱️ 0:02:20.996271
- 🔗 dictionary.com hurdle 🧩 #1813 🥳 21 ⏱️ 0:06:54.972007
- 🔗 Quordle Classic 🧩 #1790 🥳 score:20 ⏱️ 0:01:16.324354
- 🔗 Octordle Classic 🧩 #1790 🥳 score:59 ⏱️ 0:01:42.054629
- 🔗 Sedecordle Classic 🧩 #1770 🥳 score:39 ⏱️ 0:03:13.015895
- 🔗 squareword.org 🧩 #1783 🥳 7 ⏱️ 0:03:04.543089
- 🔗 cemantix.certitudes.org 🧩 #1753 🥳 402 ⏱️ 0:25:46.796444
- 🔗 cemantle.certitudes.org 🧩 #1720 🥳 101 ⏱️ 0:00:18.495105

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


# [spaceword.org](spaceword.org) 🧩 2026-12-18 🏁 score 2173 ranked 8.1% 21/260 ⏱️ 2:45:05.304564

📜 4 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 21/260

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ N _ V _ Z _ B O S   
      _ I _ A L E W I F E   
      _ M U R I N E _ _ I   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #931 🟪 rarity:0.4 ⏱️ 0:03:32.137305

📜 2 sessions
🌌 🌌 🌌
🌌 🦄 🦄
🌌 🦄 🌌
Rarity: 0.4 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #777 🥳 26 ⏱️ 0:00:32.545796

🤔 26 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+1      [     1] &-tekens   
    @+2      [     2] -cijferig  
    @+3      [     3] -e-mail    
    @+24873  [ 24873] bad        q12 ? ␅
    @+24873  [ 24873] bad        q13 ? after
    @+37334  [ 37334] beschermen q14 ? ␅
    @+37334  [ 37334] beschermen q15 ? after
    @+40174  [ 40174] beurst     q18 ? ␅
    @+40174  [ 40174] beurst     q19 ? after
    @+41590  [ 41590] bewonder   q20 ? ␅
    @+41590  [ 41590] bewonder   q21 ? after
    @+41924  [ 41924] bezig      q24 ? ␅
    @+41924  [ 41924] bezig      q25 ? it
    @+41924  [ 41924] bezig      done. it
    @+42262  [ 42262] bezwaar    q22 ? ␅
    @+42262  [ 42262] bezwaar    q23 ? before
    @+43023  [ 43023] bij        q16 ? ␅
    @+43023  [ 43023] bij        q17 ? before
    @+49801  [ 49801] boks       q10 ? ␅
    @+49801  [ 49801] boks       q11 ? before
    @+99671  [ 99671] ex         q8  ? ␅
    @+99671  [ 99671] ex         q9  ? before
    @+199620 [199620] lijk       q0  ? ␅
    @+199620 [199620] lijk       q1  ? after
    @+199620 [199620] lijk       q2  ? ␅
    @+199620 [199620] lijk       q3  ? after
    @+199620 [199620] lijk       q4  ? ␅
    @+199620 [199620] lijk       q5  ? after
    @+199620 [199620] lijk       q6  ? ␅
    @+199620 [199620] lijk       q7  ? before

# [alphaguess.com](alphaguess.com) 🧩 #1244 🥳 40 ⏱️ 0:01:15.389682

🤔 40 attempts
📜 1 sessions

    @        [     0] aa       
    @+98135  [ 98135] mac      q0  ? ␅
    @+98135  [ 98135] mac      q1  ? after
    @+98135  [ 98135] mac      q2  ? ␅
    @+98135  [ 98135] mac      q3  ? after
    @+98135  [ 98135] mac      q4  ? ␅
    @+98135  [ 98135] mac      q5  ? after
    @+98135  [ 98135] mac      q6  ? ␅
    @+98135  [ 98135] mac      q7  ? after
    @+147295 [147295] rho      q8  ? ␅
    @+147295 [147295] rho      q9  ? after
    @+153295 [153295] sea      q14 ? ␅
    @+153295 [153295] sea      q15 ? after
    @+153332 [153332] seafowls q28 ? ␅
    @+153332 [153332] seafowls q29 ? after
    @+153336 [153336] seagoing q34 ? ␅
    @+153336 [153336] seagoing q35 ? after
    @+153338 [153338] seagull  q38 ? ␅
    @+153338 [153338] seagull  q39 ? it
    @+153338 [153338] seagull  done. it
    @+153339 [153339] seagulls q32 ? ␅
    @+153339 [153339] seagulls q33 ? before
    @+153347 [153347] seal     q30 ? ␅
    @+153347 [153347] seal     q31 ? before
    @+153368 [153368] seam     q26 ? ␅
    @+153368 [153368] seam     q27 ? before
    @+153447 [153447] season   q24 ? ␅
    @+153447 [153447] season   q25 ? before
    @+153624 [153624] sect     q22 ? ␅
    @+153624 [153624] sect     q23 ? before
    @+154018 [154018] sel      q21 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1670 🥳 6 ⏱️ 0:02:20.996271

📜 1 sessions
💰 score: 8

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:KAYAK n n n n n remain:5564
    ⬜⬜⬜⬜⬜ tried:WIDOW n n n n n remain:1210
    ⬜⬜⬜⬜⬜ tried:BUTUT n n n n n remain:321
    ⬜⬜🟩⬜⬜ tried:JEEZE n n Y n n remain:26
    ⬜⬜🟩🟨⬜ tried:CHESS n n Y m n remain:4
    🟩⬜🟩⬜⬜ tried:SNELL Y n Y n n remain:1

    Undos used: 5

      1 words remaining
    x 8 unused letters
    = 8 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1813 🥳 21 ⏱️ 0:06:54.972007

📜 1 sessions
💰 score: 9500

    4/6
    NARES ⬜⬜🟩🟨🟨
    VERSO ⬜🟨🟩🟩⬜
    BICEP ⬜⬜🟨🟨⬜
    CURSE 🟩🟩🟩🟩🟩
    4/6
    CURSE ⬜⬜🟩🟨🟩
    SARGE 🟩⬜🟩⬜🟩
    PAVID 🟨⬜⬜⬜⬜
    SPREE 🟩🟩🟩🟩🟩
    5/6
    SPREE ⬜⬜⬜🟨⬜
    FECAL ⬜🟩⬜⬜⬜
    DEITY ⬜🟩🟩⬜⬜
    BENCH ⬜🟩⬜⬜🟩
    WEIGH 🟩🟩🟩🟩🟩
    6/6
    WEIGH ⬜⬜⬜⬜⬜
    ARSON ⬜⬜🟨⬜⬜
    SLUMP 🟩⬜🟩⬜⬜
    STUCK 🟩⬜🟩🟨⬜
    FAZED 🟨⬜⬜⬜⬜
    SCUFF 🟩🟩🟩🟩🟩
    Final 2/2
    ARTSY 🟨🟩⬜🟩⬜
    BRASS 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1790 🥳 score:20 ⏱️ 0:01:16.324354

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. DICEY attempts:6 score:6
2. CADET attempts:3 score:3
3. SNACK attempts:4 score:4
4. DRIER attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1790 🥳 score:59 ⏱️ 0:01:42.054629

📜 1 sessions

Octordle Classic

1. RAJAH attempts:10 score:10
2. STEAD attempts:6 score:6
3. WRACK attempts:9 score:9
4. CHEST attempts:8 score:8
5. FEIGN attempts:3 score:3
6. MAPLE attempts:11 score:11
7. SHUNT attempts:7 score:7
8. SHEAR attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1770 🥳 score:39 ⏱️ 0:03:13.015895

📜 1 sessions

Sedecordle Classic sedecordle.com

1. CURLY attempts:7 score:0
2. ANIME attempts:18 score:7
3. FLOOR attempts:4 score:0
4. IDIOT attempts:10 score:4
5. DRAWL attempts:14 score:1
6. GOOFY attempts:5 score:4
7. HAIRY attempts:8 score:0
8. USUAL attempts:12 score:8
9. TODAY attempts:11 score:1
10. BRAKE attempts:16 score:1
11. CROWD attempts:13 score:1
12. SCOUR attempts:9 score:3
13. CHOIR attempts:3 score:0
14. FLARE attempts:18 score:3
15. CUMIN attempts:6 score:0
16. WEAVE attempts:17 score:6

# [squareword.org](squareword.org) 🧩 #1783 🥳 7 ⏱️ 0:03:04.543089

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟨
    🟨 🟩 🟩 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S E M I S
    P R I N T
    L A S S O
    A S T E R
    T E S T Y

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1753 🥳 402 ⏱️ 0:25:46.796444

🤔 403 attempts
📜 2 sessions
🫧 26 chat sessions
⁉️ 125 chat prompts
🤖 51 glm-5.3-flash:cloud replies
🤖 9 ornith-1.5:35b replies
🤖 65 FirstPrinciples/quark-q8:latest replies
🔥   1 🥵  10 😎  60 🥶 280 🧊  51

      $1 #403 prédécesseur      100.00°C 🥳 1000‰ ~352 used:0   [351]  source:glm            
      $2 #392 devancier          47.11°C 🔥  998‰   ~1 used:1   [0]    source:glm            
      $3 #355 héritier           34.67°C 🥵  964‰   ~5 used:6   [4]    source:glm            
      $4  #85 opiniâtreté        34.29°C 🥵  961‰  ~71 used:112 [70]   source:FirstPrinciples
      $5 #398 postérité          33.60°C 🥵  944‰   ~2 used:0   [1]    source:glm            
      $6 #130 fidèle             33.13°C 🥵  938‰  ~69 used:59  [68]   source:FirstPrinciples
      $7  #68 audacieux          32.95°C 🥵  936‰  ~68 used:37  [67]   source:FirstPrinciples
      $8 #346 héritage           32.71°C 🥵  929‰   ~4 used:4   [3]    source:glm            
      $9 #298 continuité         32.35°C 🥵  918‰  ~28 used:11  [27]   source:glm            
     $10 #352 lignée             32.34°C 🥵  917‰   ~3 used:2   [2]    source:glm            
     $11 #335 volontarisme       31.77°C 🥵  907‰   ~6 used:8   [5]    source:glm            
     $13 #183 énergique          31.41°C 😎  893‰  ~63 used:3   [62]   source:FirstPrinciples
     $73 #176 hâtif              23.03°C 🥶        ~75 used:0   [74]   source:FirstPrinciples
    $353 #275 motivation         -0.09°C 🧊       ~353 used:0   [352]  source:glm            

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1720 🥳 101 ⏱️ 0:00:18.495105

🤔 102 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 11 chat prompts
🤖 11 glm-5.3-flash:cloud replies
🔥  2 🥵  3 😎 12 🥶 76 🧊  8

      $1 #102 crucial       100.00°C 🥳 1000‰  ~94 used:0 [93]   source:glm
      $2 #101 critical       70.96°C 🔥  996‰   ~1 used:0 [0]    source:glm
      $3  #86 essential      65.11°C 🔥  994‰   ~2 used:2 [1]    source:glm
      $4  #90 keystone       39.62°C 🥵  967‰   ~4 used:2 [3]    source:glm
      $5  #67 cornerstone    38.67°C 🥵  962‰   ~5 used:3 [4]    source:glm
      $6  #98 central        32.95°C 🥵  916‰   ~3 used:0 [2]    source:glm
      $7  #96 touchstone     31.22°C 😎  876‰   ~6 used:0 [5]    source:glm
      $8  #92 monumental     30.28°C 😎  863‰   ~7 used:0 [6]    source:glm
      $9  #82 bedrock        29.84°C 😎  850‰   ~8 used:0 [7]    source:glm
     $10  #37 landmark       29.18°C 😎  824‰  ~17 used:5 [16]   source:glm
     $11  #99 component      28.92°C 😎  814‰   ~9 used:0 [8]    source:glm
     $12  #89 historic       27.65°C 😎  760‰  ~10 used:0 [9]    source:glm
     $19  #97 turning        19.95°C 🥶        ~22 used:0 [21]   source:glm
     $95  #31 equator        -0.17°C 🧊        ~95 used:0 [94]   source:glm
