# 2026-12-06

- 🔗 spaceword.org 🧩 2026-12-05 🏁 score 2170 ranked 30.6% 82/268 ⏱️ 2:55:19.432865
- 🔗 wordgrid 🧩 #917 🟪 rarity:0.18 ⏱️ 0:02:02.666464
- 🔗 alfagok.diginaut.net 🧩 #764 🥳 34 ⏱️ 0:00:56.352007
- 🔗 alphaguess.com 🧩 #1231 🥳 42 ⏱️ 0:00:58.689248
- 🔗 dontwordle.com 🧩 #1657 🥳 6 ⏱️ 0:01:38.041715
- 🔗 dictionary.com hurdle 🧩 #1800 🥳 19 ⏱️ 0:03:30.813771
- 🔗 Quordle Classic 🧩 #1777 😦 score:30 ⏱️ 0:02:09.792334
- 🔗 Octordle Classic 🧩 #1777 🥳 score:56 ⏱️ 0:04:04.132707
- 🔗 Sedecordle Classic 🧩 #1757 🥳 score:51 ⏱️ 0:02:56.268996
- 🔗 squareword.org 🧩 #1770 🥳 8 ⏱️ 0:01:58.925878
- 🔗 cemantle.certitudes.org 🧩 #1707 🥳 130 ⏱️ 0:00:30.513048
- 🔗 cemantix.certitudes.org 🧩 #1740 🥳 212 ⏱️ 0:01:18.816735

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




# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #917 🟪 rarity:0.18 ⏱️ 0:02:02.666464

📜 2 sessions
🦄 🦄 🦄
🌌 🌌 🦄
🌌 🌌 🌌
Rarity: 0.18 🟪

# [spaceword.org](spaceword.org) 🧩 2026-12-05 🏁 score 2170 ranked 30.6% 82/268 ⏱️ 2:55:19.432865

📜 3 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 82/268

      _ _ _ _ E W _ _ _ _   
      _ _ _ _ D E V _ _ _   
      _ _ _ _ I _ _ _ _ _   
      _ _ _ _ T A U _ _ _   
      _ _ _ _ O _ _ _ _ _   
      _ _ _ _ R A M _ _ _   
      _ _ _ _ S _ _ _ _ _   
      _ _ _ _ H E X _ _ _   
      _ _ _ _ I _ _ _ _ _   
      _ _ _ _ P U N _ _ _   



# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #764 🥳 34 ⏱️ 0:00:56.352007

🤔 34 attempts
📜 1 sessions

    @        [     0] &-teken         
    @+199623 [199623] lijk            q0  ? ␅
    @+199623 [199623] lijk            q1  ? after
    @+199623 [199623] lijk            q2  ? ␅
    @+199623 [199623] lijk            q3  ? after
    @+199623 [199623] lijk            q4  ? ␅
    @+199623 [199623] lijk            q5  ? after
    @+223481 [223481] molen           q10 ? ␅
    @+223481 [223481] molen           q11 ? after
    @+235487 [235487] octrooi         q12 ? ␅
    @+235487 [235487] octrooi         q13 ? after
    @+235605 [235605] oefen           q22 ? ␅
    @+235605 [235605] oefen           q23 ? after
    @+235628 [235628] oefende         q28 ? ␅
    @+235628 [235628] oefende         q29 ? after
    @+235640 [235640] oefengewonden   q30 ? ␅
    @+235640 [235640] oefengewonden   q31 ? after
    @+235644 [235644] oefening        q32 ? ␅
    @+235644 [235644] oefening        q33 ? it
    @+235644 [235644] oefening        done. it
    @+235651 [235651] oefeninterlands q26 ? ␅
    @+235651 [235651] oefeninterlands q27 ? before
    @+235697 [235697] oefent          q24 ? ␅
    @+235697 [235697] oefent          q25 ? before
    @+235792 [235792] oer             q20 ? ␅
    @+235792 [235792] oer             q21 ? before
    @+236248 [236248] ogen            q18 ? ␅
    @+236248 [236248] ogen            q19 ? before
    @+237041 [237041] ombouw          q16 ? ␅
    @+237041 [237041] ombouw          q17 ? before
    @+238601 [238601] on              q15 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1231 🥳 42 ⏱️ 0:00:58.689248

🤔 42 attempts
📜 1 sessions

    @        [     0] aa         
    @+98136  [ 98136] mac        q0  ? ␅
    @+98136  [ 98136] mac        q1  ? after
    @+98136  [ 98136] mac        q2  ? ␅
    @+98136  [ 98136] mac        q3  ? after
    @+98136  [ 98136] mac        q4  ? ␅
    @+98136  [ 98136] mac        q5  ? after
    @+104000 [104000] minis      q12 ? ␅
    @+104000 [104000] minis      q13 ? after
    @+106923 [106923] mora       q14 ? ␅
    @+106923 [106923] mora       q15 ? after
    @+108402 [108402] mun        q16 ? ␅
    @+108402 [108402] mun        q17 ? after
    @+108909 [108909] my         q18 ? ␅
    @+108909 [108909] my         q19 ? after
    @+109082 [109082] myosin     q22 ? ␅
    @+109082 [109082] myosin     q23 ? after
    @+109125 [109125] myrtles    q26 ? ␅
    @+109125 [109125] myrtles    q27 ? after
    @+109126 [109126] myself     q40 ? ␅
    @+109126 [109126] myself     q41 ? it
    @+109126 [109126] myself     done. it
    @+109127 [109127] mysid      q38 ? ␅
    @+109127 [109127] mysid      q39 ? before
    @+109128 [109128] mysids     q36 ? ␅
    @+109128 [109128] mysids     q37 ? before
    @+109130 [109130] mysophobia q34 ? ␅
    @+109130 [109130] mysophobia q35 ? before
    @+109134 [109134] mysost     q30 ? ␅
    @+109134 [109134] mysost     q31 ? before
    @+109143 [109143] mysterious q29 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1657 🥳 6 ⏱️ 0:01:38.041715

📜 1 sessions
💰 score: 7

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:GOGOS n n n n n remain:4103
    ⬜⬜⬜⬜⬜ tried:IMMIX n n n n n remain:2130
    ⬜⬜⬜⬜⬜ tried:YUPPY n n n n n remain:932
    ⬜⬜⬜⬜⬜ tried:TAZZA n n n n n remain:147
    ⬜🟨⬜⬜⬜ tried:BEDEW n m n n n remain:6
    🟩⬜🟩⬜🟩 tried:CHECK Y n Y n Y remain:1

    Undos used: 3

      1 words remaining
    x 7 unused letters
    = 7 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1800 🥳 19 ⏱️ 0:03:30.813771

📜 1 sessions
💰 score: 9700

    5/6
    ASKER ⬜⬜⬜⬜🟨
    INTRO ⬜⬜⬜🟨🟨
    PROUD ⬜🟨🟨⬜🟨
    WORDY 🟨🟩🟨🟩🟩
    ROWDY 🟩🟩🟩🟩🟩
    5/6
    ROWDY ⬜🟩⬜⬜🟩
    BONEY ⬜🟩⬜⬜🟩
    LOFTY ⬜🟩🟨⬜🟩
    COMFY ⬜🟩⬜🟩🟩
    GOOFY 🟩🟩🟩🟩🟩
    4/6
    GOOFY ⬜⬜🟩⬜⬜
    SCORN ⬜🟨🟩⬜⬜
    CLOTH 🟩⬜🟩⬜🟨
    CHOKE 🟩🟩🟩🟩🟩
    4/6
    CHOKE ⬜⬜⬜⬜🟨
    LARES 🟩🟨⬜🟨⬜
    LEANT 🟩🟩🟩⬜🟩
    LEAPT 🟩🟩🟩🟩🟩
    Final 1/2
    SKIMP 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1777 😦 score:30 ⏱️ 0:02:09.792334

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. _O_ER -ABCDGHIJKLMNPSTVY attempts:9 score:-1
2. GIVER attempts:7 score:7
3. GEEKY attempts:8 score:8
4. CLANG attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1777 🥳 score:56 ⏱️ 0:04:04.132707

📜 1 sessions

Octordle Classic

1. SPICE attempts:11 score:12
2. TIMER attempts:4 score:4
3. LEMUR attempts:3 score:3
4. VENOM attempts:5 score:5
5. VEGAN attempts:7 score:7
6. BUNCH attempts:11 score:11
7. CHOKY attempts:8 score:8
8. NAIVE attempts:6 score:6

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1757 🥳 score:51 ⏱️ 0:02:56.268996

📜 1 sessions

Sedecordle Classic sedecordle.com

1. QUALM attempts:6 score:0
2. JOUST attempts:10 score:6
3. ROWER attempts:16 score:1
4. MOWER attempts:18 score:6
5. THIGH attempts:12 score:1
6. DECAY attempts:3 score:2
7. SCOUR attempts:4 score:0
8. ROGUE attempts:11 score:4
9. MEDAL attempts:8 score:0
10. GROVE attempts:15 score:8
11. USURP attempts:9 score:0
12. MAJOR attempts:7 score:9
13. FLACK attempts:18 score:1
14. HOMER attempts:13 score:8
15. GULLY attempts:14 score:1
16. CRANK attempts:5 score:4

# [squareword.org](squareword.org) 🧩 #1770 🥳 8 ⏱️ 0:01:58.925878

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟨 🟨 🟩
    🟨 🟨 🟩 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    A B B O T
    G R A P E
    L A S E R
    O V E N S
    W O R S E

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1707 🥳 130 ⏱️ 0:00:30.513048

🤔 131 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 12 chat prompts
🤖 12 glm-5.3-flash:cloud replies
🔥  1 🥵  6 😎 22 🥶 99 🧊  2

      $1 #131 exhibit          100.00°C 🥳 1000‰ ~129 used:0 [128]  source:glm
      $2  #77 curator           45.93°C 🔥  991‰   ~1 used:6 [0]    source:glm
      $3  #74 vitrine           44.50°C 🥵  986‰   ~7 used:6 [6]    source:glm
      $4 #126 showcase          41.09°C 🥵  978‰   ~2 used:0 [1]    source:glm
      $5 #128 collection        36.97°C 🥵  953‰   ~3 used:0 [2]    source:glm
      $6 #130 docent            36.87°C 🥵  952‰   ~4 used:0 [3]    source:glm
      $7  #82 artifact          35.61°C 🥵  939‰   ~6 used:4 [5]    source:glm
      $8  #83 antique           33.40°C 🥵  904‰   ~5 used:1 [4]    source:glm
      $9 #108 ephemera          31.38°C 😎  862‰   ~8 used:0 [7]    source:glm
     $10  #73 terrarium         31.36°C 😎  860‰   ~9 used:1 [8]    source:glm
     $11  #92 paleontology      30.61°C 😎  849‰  ~10 used:0 [9]    source:glm
     $12 #118 memorabilia       30.26°C 😎  839‰  ~11 used:0 [10]   source:glm
     $31  #64 sundial           20.84°C 🥶        ~32 used:0 [31]   source:glm
    $130 #119 no                -2.40°C 🧊       ~130 used:0 [129]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1740 🥳 212 ⏱️ 0:01:18.816735

🤔 213 attempts
📜 1 sessions
🫧 5 chat sessions
⁉️ 22 chat prompts
🤖 22 glm-5.3-flash:cloud replies
🔥   1 🥵  10 😎  24 🥶 142 🧊  35

      $1 #213 indication      100.00°C 🥳 1000‰ ~178 used:0 [177]  source:glm
      $2 #165 mention          50.81°C 🔥  991‰   ~1 used:9 [0]    source:glm
      $3 #184 détailler        47.59°C 🥵  986‰   ~8 used:3 [7]    source:glm
      $4 #181 spécifier        45.40°C 🥵  979‰   ~9 used:3 [8]    source:glm
      $5 #209 déterminer       43.91°C 🥵  976‰   ~2 used:0 [1]    source:glm
      $6 #210 expliciter       41.68°C 🥵  960‰   ~3 used:0 [2]    source:glm
      $7 #155 référence        41.29°C 🥵  956‰  ~10 used:3 [9]    source:glm
      $8 #132 appréciation     41.20°C 🥵  955‰  ~11 used:4 [10]   source:glm
      $9 #135 critère          39.45°C 🥵  931‰   ~7 used:2 [6]    source:glm
     $10 #169 recommandation   39.31°C 🥵  928‰   ~4 used:0 [3]    source:glm
     $11 #182 énumérer         39.29°C 🥵  926‰   ~5 used:0 [4]    source:glm
     $13 #183 définir          37.09°C 😎  891‰  ~12 used:0 [11]   source:glm
     $37 #143 analyse          25.35°C 🥶        ~44 used:0 [43]   source:glm
    $179 #189 développer       -0.40°C 🧊       ~179 used:0 [178]  source:glm
