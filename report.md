# 2026-12-12

- 🔗 spaceword.org 🧩 2026-12-11 🏁 score 2168 ranked 45.2% 118/261 ⏱️ 3:44:51.510895
- 🔗 wordgrid 🧩 #923 🟪 rarity:0.36 ⏱️ 0:02:05.068167
- 🔗 alfagok.diginaut.net 🧩 #770 🥳 40 ⏱️ 0:00:49.673573
- 🔗 alphaguess.com 🧩 #1237 🥳 34 ⏱️ 0:00:47.600764
- 🔗 dontwordle.com 🧩 #1663 😳 6 ⏱️ 0:02:27.942385
- 🔗 dictionary.com hurdle 🧩 #1806 🥳 18 ⏱️ 0:02:52.939119
- 🔗 Quordle Classic 🧩 #1783 🥳 score:22 ⏱️ 0:01:27.013995
- 🔗 Octordle Classic 🧩 #1783 🥳 score:52 ⏱️ 0:01:48.421191
- 🔗 Sedecordle Classic 🧩 #1763 🥳 score:42 ⏱️ 0:03:01.661492
- 🔗 squareword.org 🧩 #1776 🥳 8 ⏱️ 0:02:27.394180
- 🔗 cemantle.certitudes.org 🧩 #1713 🥳 242 ⏱️ 0:00:55.553195
- 🔗 cemantix.certitudes.org 🧩 #1746 🥳 163 ⏱️ 0:01:53.270091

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










# [spaceword.org](spaceword.org) 🧩 2026-12-11 🏁 score 2168 ranked 45.2% 118/261 ⏱️ 3:44:51.510895

📜 4 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 118/261

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ W _ S E I Z O R _   
      _ E _ O _ _ _ P I _   
      _ R O M A J I _ G _   
      _ T I S _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #923 🟪 rarity:0.36 ⏱️ 0:02:05.068167

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🌌
🌌 🌌 🌌
Rarity: 0.36 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #770 🥳 40 ⏱️ 0:00:49.673573

🤔 40 attempts
📜 1 sessions

    @        [     0] &-teken               
    @+199623 [199623] lijk                  q0  ? ␅
    @+199623 [199623] lijk                  q1  ? after
    @+199623 [199623] lijk                  q2  ? ␅
    @+199623 [199623] lijk                  q3  ? after
    @+199623 [199623] lijk                  q4  ? ␅
    @+199623 [199623] lijk                  q5  ? after
    @+199623 [199623] lijk                  q6  ? ␅
    @+199623 [199623] lijk                  q7  ? after
    @+299498 [299498] schroot               q8  ? ␅
    @+299498 [299498] schroot               q9  ? after
    @+311784 [311784] spiert                q14 ? ␅
    @+311784 [311784] spiert                q15 ? after
    @+317878 [317878] stem                  q16 ? ␅
    @+317878 [317878] stem                  q17 ? after
    @+320851 [320851] straat                q18 ? ␅
    @+320851 [320851] straat                q19 ? after
    @+322357 [322357] stro                  q20 ? ␅
    @+322357 [322357] stro                  q21 ? after
    @+323039 [323039] studenten             q22 ? ␅
    @+323039 [323039] studenten             q23 ? after
    @+323139 [323139] studentenliederen     q28 ? ␅
    @+323139 [323139] studentenliederen     q29 ? after
    @+323189 [323189] studentenstatuut      q30 ? ␅
    @+323189 [323189] studentenstatuut      q31 ? after
    @+323214 [323214] studentenweerbaarheid q32 ? ␅
    @+323214 [323214] studentenweerbaarheid q33 ? after
    @+323227 [323227] studentikoost         q34 ? ␅
    @+323227 [323227] studentikoost         q35 ? after
    @+323233 [323233] studentjes            q36 ? ␅
    @+323233 [323233] studentjes            q37 ? after

# [alphaguess.com](alphaguess.com) 🧩 #1237 🥳 34 ⏱️ 0:00:47.600764

🤔 34 attempts
📜 1 sessions

    @        [     0] aa            
    @+98136  [ 98136] mac           q0  ? ␅
    @+98136  [ 98136] mac           q1  ? after
    @+98136  [ 98136] mac           q2  ? ␅
    @+98136  [ 98136] mac           q3  ? after
    @+122711 [122711] parol         q6  ? ␅
    @+122711 [122711] parol         q7  ? after
    @+128829 [128829] play          q10 ? ␅
    @+128829 [128829] play          q11 ? after
    @+130043 [130043] poly          q14 ? ␅
    @+130043 [130043] poly          q15 ? after
    @+130971 [130971] possess       q16 ? ␅
    @+130971 [130971] possess       q17 ? after
    @+131350 [131350] pot           q18 ? ␅
    @+131350 [131350] pot           q19 ? after
    @+131390 [131390] potent        q24 ? ␅
    @+131390 [131390] potent        q25 ? after
    @+131393 [131393] potential     q32 ? ␅
    @+131393 [131393] potential     q33 ? it
    @+131393 [131393] potential     done. it
    @+131398 [131398] potentiate    q30 ? ␅
    @+131398 [131398] potentiate    q31 ? before
    @+131408 [131408] potentiometer q28 ? ␅
    @+131408 [131408] potentiometer q29 ? before
    @+131426 [131426] pothole       q26 ? ␅
    @+131426 [131426] pothole       q27 ? before
    @+131468 [131468] pots          q22 ? ␅
    @+131468 [131468] pots          q23 ? before
    @+131609 [131609] power         q20 ? ␅
    @+131609 [131609] power         q21 ? before
    @+131909 [131909] prealter      q13 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1663 😳 6 ⏱️ 0:02:27.942385

📜 1 sessions
💰 score: 0

WORDLED
> I must admit that I Wordled!

    ⬜⬜⬜⬜⬜ tried:DEWED n n n n n remain:5734
    ⬜⬜⬜⬜⬜ tried:AYAYA n n n n n remain:2222
    ⬜⬜⬜⬜⬜ tried:ZIZIT n n n n n remain:834
    ⬜⬜🟨⬜⬜ tried:BRUSK n n m n n remain:27
    🟨🟨⬜⬜⬜ tried:HUMPH m m n n n remain:2
    🟩🟩🟩🟩🟩 tried:GHOUL Y Y Y Y Y remain:0

    Undos used: 5

      0 words remaining
    x 0 unused letters
    = 0 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1806 🥳 18 ⏱️ 0:02:52.939119

📜 1 sessions
💰 score: 9800

    3/6
    RHEAS ⬜🟨⬜⬜⬜
    CLOTH ⬜⬜🟩🟩🟩
    BOOTH 🟩🟩🟩🟩🟩
    4/6
    BOOTH ⬜🟨⬜⬜⬜
    PASEO ⬜⬜⬜🟨🟨
    ENROL 🟨⬜🟩🟩⬜
    XEROX 🟩🟩🟩🟩🟩
    4/6
    XEROX ⬜⬜🟩⬜⬜
    BURNS ⬜⬜🟩⬜⬜
    MIRTH ⬜🟩🟩⬜⬜
    VIRAL 🟩🟩🟩🟩🟩
    5/6
    VIRAL ⬜⬜🟨⬜⬜
    SWORD ⬜⬜🟩🟨⬜
    PROBE 🟨🟩🟩⬜⬜
    GROUP ⬜🟩🟩⬜🟩
    TROOP 🟩🟩🟩🟩🟩
    Final 2/2
    SYNOD 🟨⬜⬜🟩🟨
    KUDOS 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1783 🥳 score:22 ⏱️ 0:01:27.013995

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. DEUCE attempts:5 score:5
2. DRILL attempts:6 score:6
3. DRYLY attempts:4 score:4
4. SLUMP attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1783 🥳 score:52 ⏱️ 0:01:48.421191

📜 1 sessions

Octordle Classic

1. ITCHY attempts:3 score:3
2. CRIME attempts:6 score:6
3. TRASH attempts:5 score:5
4. GAWKY attempts:10 score:10
5. TEMPO attempts:7 score:7
6. SKILL attempts:9 score:9
7. HUMUS attempts:4 score:4
8. OUTER attempts:8 score:8

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1763 🥳 score:42 ⏱️ 0:03:01.661492

📜 1 sessions

Sedecordle Classic sedecordle.com

1. COAST attempts:15 score:1
2. TROPE attempts:7 score:5
3. SERIF attempts:3 score:0
4. SHOAL attempts:13 score:3
5. CORAL attempts:16 score:1
6. MERIT attempts:4 score:7
7. BIOME attempts:5 score:0
8. WROTE attempts:14 score:5
9. SAUCY attempts:11 score:1
10. DINGY attempts:16 score:1
11. HOIST attempts:12 score:1
12. CRISP attempts:8 score:2
13. PROVE attempts:9 score:0
14. UDDER attempts:16 score:9
15. PROBE attempts:6 score:0
16. TOUGH attempts:10 score:6

# [squareword.org](squareword.org) 🧩 #1776 🥳 8 ⏱️ 0:02:27.394180

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    B R A T S
    R E L I C
    A N I M E
    S E V E N
    S W E D E

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1713 🥳 242 ⏱️ 0:00:55.553195

🤔 243 attempts
📜 1 sessions
🫧 7 chat sessions
⁉️ 29 chat prompts
🤖 29 glm-5.3-flash:cloud replies
🔥   3 🥵  17 😎  48 🥶 168 🧊   6

      $1 #243 cartoon         100.00°C 🥳 1000‰ ~237 used:0  [236]  source:glm
      $2 #204 caricature       57.89°C 🔥  997‰   ~3 used:6  [2]    source:glm
      $3 #183 parody           51.13°C 🔥  995‰   ~2 used:4  [1]    source:glm
      $4 #185 satirical        50.45°C 🔥  993‰   ~1 used:1  [0]    source:glm
      $5 #214 skit             44.84°C 🥵  983‰   ~4 used:0  [3]    source:glm
      $6 #206 satire           43.30°C 🥵  981‰   ~5 used:0  [4]    source:glm
      $7 #118 whimsical        40.54°C 🥵  970‰  ~18 used:8  [17]   source:glm
      $8 #136 zany             40.53°C 🥵  969‰  ~17 used:7  [16]   source:glm
      $9 #145 comical          40.11°C 🥵  965‰  ~15 used:3  [14]   source:glm
     $10  #25 monkey           39.79°C 🥵  961‰  ~67 used:13 [66]   source:glm
     $11 #167 campy            39.65°C 🥵  960‰   ~6 used:0  [5]    source:glm
     $22 #143 wacky            35.17°C 😎  895‰  ~19 used:0  [18]   source:glm
     $70 #122 eccentric        25.30°C 🥶        ~73 used:0  [72]   source:glm
    $238 #165 adjacent         -0.21°C 🧊       ~238 used:0  [237]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1746 🥳 163 ⏱️ 0:01:53.270091

🤔 164 attempts
📜 2 sessions
🫧 8 chat sessions
⁉️ 33 chat prompts
🤖 33 glm-5.3-flash:cloud replies
🔥   1 🥵  10 😎  30 🥶 107 🧊  15

      $1 #164 humeur           100.00°C 🥳 1000‰ ~149 used:0  [148]  source:glm
      $2 #163 grognon           35.40°C 🔥  990‰   ~1 used:0  [0]    source:glm
      $3  #57 tristesse         35.06°C 🥵  988‰  ~40 used:20 [39]   source:glm
      $4  #53 mélancolie        34.62°C 🥵  982‰  ~39 used:14 [38]   source:glm
      $5 #160 bilieux           33.16°C 🥵  977‰   ~2 used:0  [1]    source:glm
      $6  #61 déprime           32.71°C 🥵  975‰   ~9 used:6  [8]    source:glm
      $7 #110 triste            31.78°C 🥵  968‰   ~4 used:4  [3]    source:glm
      $8 #126 maussade          31.40°C 🥵  964‰   ~8 used:5  [7]    source:glm
      $9 #159 atrabilaire       30.73°C 🥵  957‰   ~3 used:0  [2]    source:glm
     $10  #79 tristounet        29.72°C 🥵  942‰   ~5 used:4  [4]    source:glm
     $11  #65 spleen            28.98°C 🥵  925‰   ~6 used:4  [5]    source:glm
     $13  #91 neurasthénie      26.71°C 😎  856‰  ~10 used:0  [9]    source:glm
     $43  #81 accablement       20.05°C 🥶        ~45 used:0  [44]   source:glm
    $150 #121 sinistre          -0.22°C 🧊       ~150 used:0  [149]  source:glm
