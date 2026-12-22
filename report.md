# 2026-12-23

- 🔗 spaceword.org 🧩 2026-12-22 🏁 score 2173 ranked 7.3% 20/273 ⏱️ 2:27:02.263666
- 🔗 wordgrid 🧩 #935 🟪 rarity:0.33 ⏱️ 0:02:00.901327
- 🔗 alfagok.diginaut.net 🧩 #781 🥳 36 ⏱️ 0:00:37.818202
- 🔗 alphaguess.com 🧩 #1248 🥳 40 ⏱️ 0:00:53.654081
- 🔗 cemantix.certitudes.org 🧩 #1757 🥳 160 ⏱️ 0:08:50.920535
- 🔗 cemantle.certitudes.org 🧩 #1724 🥳 55 ⏱️ 0:02:45.577847
- 🔗 dontwordle.com 🧩 #1674 🥳 6 ⏱️ 0:01:25.407523
- 🔗 dictionary.com hurdle 🧩 #1817 🥳 16 ⏱️ 0:02:20.878195
- 🔗 Quordle Classic 🧩 #1794 🥳 score:21 ⏱️ 0:01:09.076121
- 🔗 Octordle Classic 🧩 #1794 🥳 score:52 ⏱️ 0:01:55.909016
- 🔗 Sedecordle Classic 🧩 #1774 🥳 score:50 ⏱️ 0:03:01.373640
- 🔗 squareword.org 🧩 #1787 🥳 7 ⏱️ 0:01:58.634656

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






# [spaceword.org](spaceword.org) 🧩 2026-12-22 🏁 score 2173 ranked 7.3% 20/273 ⏱️ 2:27:02.263666

📜 6 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 20/273

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ S _ H A U L O U T   
      _ O V E R M A N _ I   
      _ U _ W E _ H _ _ X   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #935 🟪 rarity:0.33 ⏱️ 0:02:00.901327

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🦄
🦄 🌌 🌌
Rarity: 0.33 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #781 🥳 36 ⏱️ 0:00:37.818202

🤔 36 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+199619 [199619] lijk       q0  ? ␅
    @+199619 [199619] lijk       q1  ? after
    @+199619 [199619] lijk       q2  ? ␅
    @+199619 [199619] lijk       q3  ? after
    @+199619 [199619] lijk       q4  ? ␅
    @+199619 [199619] lijk       q5  ? after
    @+199619 [199619] lijk       q6  ? ␅
    @+199619 [199619] lijk       q7  ? after
    @+199619 [199619] lijk       q8  ? ␅
    @+199619 [199619] lijk       q9  ? after
    @+299494 [299494] schroot    q10 ? ␅
    @+299494 [299494] schroot    q11 ? after
    @+349273 [349273] vakantie   q12 ? ␅
    @+349273 [349273] vakantie   q13 ? after
    @+374003 [374003] vrij       q14 ? ␅
    @+374003 [374003] vrij       q15 ? after
    @+377064 [377064] wandel     q20 ? ␅
    @+377064 [377064] wandel     q21 ? after
    @+378290 [378290] water      q22 ? ␅
    @+378290 [378290] water      q23 ? after
    @+379252 [379252] watervilla q24 ? ␅
    @+379252 [379252] watervilla q25 ? after
    @+379728 [379728] wedstrijd  q26 ? ␅
    @+379728 [379728] wedstrijd  q27 ? after
    @+379899 [379899] wee        q28 ? ␅
    @+379899 [379899] wee        q29 ? after
    @+379971 [379971] weeg       q32 ? ␅
    @+379971 [379971] weeg       q33 ? after
    @+380011 [380011] week       q35 ? it
    @+380011 [380011] week       done. it

# [alphaguess.com](alphaguess.com) 🧩 #1248 🥳 40 ⏱️ 0:00:53.654081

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
    @+171893 [171893] tag      q10 ? ␅
    @+171893 [171893] tag      q11 ? after
    @+181976 [181976] un       q12 ? ␅
    @+181976 [181976] un       q13 ? after
    @+185606 [185606] unretire q16 ? ␅
    @+185606 [185606] unretire q17 ? after
    @+187387 [187387] us       q18 ? ␅
    @+187387 [187387] us       q19 ? after
    @+187400 [187400] use      q30 ? ␅
    @+187400 [187400] use      q31 ? after
    @+187412 [187412] user     q32 ? ␅
    @+187412 [187412] user     q33 ? after
    @+187415 [187415] users    q36 ? ␅
    @+187415 [187415] users    q37 ? after
    @+187416 [187416] uses     q38 ? ␅
    @+187416 [187416] uses     q39 ? it
    @+187416 [187416] uses     done. it
    @+187417 [187417] usher    q34 ? ␅
    @+187417 [187417] usher    q35 ? before
    @+187424 [187424] usnea    q29 ? before

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1757 🥳 160 ⏱️ 0:08:50.920535

🤔 161 attempts
📜 2 sessions
🫧 11 chat sessions
⁉️ 45 chat prompts
🤖 40 dolphin3:latest replies
🤖 5 muse-glimmer-1.5:latest replies
🔥  5 🥵 12 😎 32 🥶 68 🧊 43

      $1 #161 rigoureux        100.00°C 🥳 1000‰ ~118 used:0  [117]  source:dolphin3
      $2  #99 méthodique        64.13°C 🔥  998‰  ~13 used:29 [12]   source:dolphin3
      $3 #150 exigeant          56.15°C 🔥  997‰   ~3 used:5  [2]    source:dolphin3
      $4 #156 minutieux         51.90°C 🔥  995‰   ~1 used:1  [0]    source:dolphin3
      $5 #137 méticuleux        50.75°C 🔥  994‰   ~4 used:6  [3]    source:dolphin3
      $6 #153 scrupuleux        48.58°C 🔥  991‰   ~2 used:1  [1]    source:dolphin3
      $7 #134 précis            48.27°C 🥵  988‰  ~15 used:4  [14]   source:dolphin3
      $8 #141 systématique      45.68°C 🥵  986‰   ~5 used:0  [4]    source:dolphin3
      $9  #90 méthode           44.33°C 🥵  980‰  ~46 used:11 [45]   source:dolphin3
     $10 #158 attentif          43.69°C 🥵  975‰   ~6 used:0  [5]    source:dolphin3
     $11 #139 rationnel         42.90°C 🥵  972‰   ~7 used:0  [6]    source:dolphin3
     $19  #66 critère           35.21°C 😎  890‰  ~49 used:5  [48]   source:dolphin3
     $51 #155 exact             23.18°C 🥶        ~57 used:0  [56]   source:dolphin3
    $119  #19 crête             -0.23°C 🧊       ~119 used:0  [118]  source:muse    

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1724 🥳 55 ⏱️ 0:02:45.577847

🤔 56 attempts
📜 3 sessions
🫧 3 chat sessions
⁉️ 15 chat prompts
🤖 15 dolphin3:latest replies
🥵  6 😎 11 🥶 29 🧊  9

     $1 #56 dedicate        100.00°C 🥳 1000‰ ~47 used:0 [46]  source:dolphin3
     $2 #32 honor            45.89°C 🥵  989‰  ~5 used:6 [4]   source:dolphin3
     $3 #52 celebrate        44.96°C 🥵  988‰  ~3 used:3 [2]   source:dolphin3
     $4 #49 dedication       41.88°C 🥵  982‰  ~6 used:6 [5]   source:dolphin3
     $5 #54 cherish          37.42°C 🥵  965‰  ~1 used:0 [0]   source:dolphin3
     $6 #36 tribute          36.79°C 🥵  961‰  ~4 used:5 [3]   source:dolphin3
     $7 #50 applaud          35.06°C 🥵  939‰  ~2 used:1 [1]   source:dolphin3
     $8 #31 gratitude        31.92°C 😎  881‰  ~7 used:0 [6]   source:dolphin3
     $9 #53 acknowledge      28.46°C 😎  776‰  ~8 used:0 [7]   source:dolphin3
    $10 #26 award            26.57°C 😎  674‰  ~9 used:0 [8]   source:dolphin3
    $11 #55 commemoration    25.51°C 😎  594‰ ~10 used:0 [9]   source:dolphin3
    $12 #27 commendation     24.63°C 😎  525‰ ~11 used:0 [10]  source:dolphin3
    $19 #33 recognition      20.74°C 🥶       ~18 used:0 [17]  source:dolphin3
    $48  #7 quantum          -0.91°C 🧊       ~48 used:0 [47]  source:dolphin3

# [dontwordle.com](dontwordle.com) 🧩 #1674 🥳 6 ⏱️ 0:01:25.407523

📜 1 sessions
💰 score: 5

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:BACCA n n n n n remain:5655
    ⬜⬜⬜⬜⬜ tried:HOLLO n n n n n remain:2237
    ⬜⬜⬜⬜⬜ tried:FIZZY n n n n n remain:775
    ⬜⬜🟨⬜⬜ tried:DRUNK n n m n n remain:54
    ⬜🟩⬜⬜⬜ tried:JUGUM n Y n n n remain:10
    ⬜🟩🟨⬜🟨 tried:PUTTS n Y m n m remain:1

    Undos used: 3

      1 words remaining
    x 5 unused letters
    = 5 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1817 🥳 16 ⏱️ 0:02:20.878195

📜 1 sessions
💰 score: 10000

    2/6
    ANISE ⬜🟨⬜⬜⬜
    BURNT 🟩🟩🟩🟩🟩
    4/6
    BURNT ⬜⬜⬜⬜🟨
    TAELS 🟩⬜🟨⬜⬜
    TYPED 🟩⬜⬜🟨⬜
    TWICE 🟩🟩🟩🟩🟩
    5/6
    TWICE 🟨⬜🟩⬜⬜
    SKIRT 🟨⬜🟩⬜🟩
    MOIST ⬜🟩🟩🟩🟩
    CHAFE ⬜🟨⬜⬜⬜
    HOIST 🟩🟩🟩🟩🟩
    4/6
    HOIST ⬜⬜⬜⬜🟨
    ULTRA ⬜🟨🟩⬜🟨
    FETAL ⬜🟩🟩🟩🟩
    METAL 🟩🟩🟩🟩🟩
    Final 1/2
    CIVIL 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1794 🥳 score:21 ⏱️ 0:01:09.076121

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. PETTY attempts:5 score:5
2. COBRA attempts:6 score:6
3. CABLE attempts:7 score:7
4. BLIND attempts:3 score:3

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1794 🥳 score:52 ⏱️ 0:01:55.909016

📜 1 sessions

Octordle Classic

1. SIREN attempts:5 score:5
2. MOTIF attempts:7 score:7
3. WIDOW attempts:6 score:6
4. TULIP attempts:4 score:4
5. CHURN attempts:8 score:8
6. VALET attempts:3 score:3
7. ADORE attempts:9 score:9
8. RELAX attempts:10 score:10

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1774 🥳 score:50 ⏱️ 0:03:01.373640

📜 1 sessions

Sedecordle Classic sedecordle.com

1. VOILA attempts:15 score:1
2. COACH attempts:9 score:5
3. KNIFE attempts:16 score:1
4. DAUNT attempts:4 score:6
5. CLOWN attempts:3 score:0
6. PHONY attempts:13 score:3
7. PLAIT attempts:8 score:0
8. DIGIT attempts:11 score:8
9. LOWER attempts:17 score:1
10. SPECK attempts:5 score:7
11. HUTCH attempts:19 score:1
12. MOTTO attempts:7 score:9
13. GREED attempts:12 score:1
14. WHERE attempts:6 score:2
15. DRYLY attempts:14 score:1
16. EXILE attempts:10 score:4

# [squareword.org](squareword.org) 🧩 #1787 🥳 7 ⏱️ 0:01:58.634656

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟨 🟩
    🟨 🟨 🟩 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    C H E S T
    H E N N A
    O A S I S
    P R U D E
    S T E E R
