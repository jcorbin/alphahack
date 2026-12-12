# 2026-12-13

- 🔗 spaceword.org 🧩 2026-12-12 🏁 score 2168 ranked 50.2% 128/255 ⏱️ 0:35:08.589804
- 🔗 wordgrid 🧩 #924 🟪 rarity:0.24 ⏱️ 0:03:09.674272
- 🔗 alfagok.diginaut.net 🧩 #771 🥳 30 ⏱️ 0:00:39.447877
- 🔗 cemantix.certitudes.org 🧩 #1747 🥳 184 ⏱️ 0:01:07.112292
- 🔗 alphaguess.com 🧩 #1238 🥳 30 ⏱️ 0:00:50.465010
- 🔗 dontwordle.com 🧩 #1664 🥳 6 ⏱️ 0:01:29.573865
- 🔗 dictionary.com hurdle 🧩 #1807 🥳 18 ⏱️ 0:02:34.742620
- 🔗 Quordle Classic 🧩 #1784 🥳 score:22 ⏱️ 0:01:44.704184
- 🔗 Octordle Classic 🧩 #1784 🥳 score:63 ⏱️ 0:02:15.893405
- 🔗 Sedecordle Classic 🧩 #1764 🥳 score:40 ⏱️ 0:03:26.457904
- 🔗 squareword.org 🧩 #1777 🥳 8 ⏱️ 0:04:08.387497
- 🔗 cemantle.certitudes.org 🧩 #1714 🥳 53 ⏱️ 0:00:18.321048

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











# [spaceword.org](spaceword.org) 🧩 2026-12-12 🏁 score 2168 ranked 50.2% 128/255 ⏱️ 0:35:08.589804

📜 3 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 128/255

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ G _ W E B B E D _   
      _ E _ A _ I _ _ I _   
      _ E V U L S I O N _   
      _ _ _ K _ _ _ _ T _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #924 🟪 rarity:0.24 ⏱️ 0:03:09.674272

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🌌
🌌 🦄 🌌
Rarity: 0.24 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #771 🥳 30 ⏱️ 0:00:39.447877

🤔 30 attempts
📜 1 sessions

    @        [     0] &-teken   
    @+2      [     2] -cijferig 
    @+8646   [  8646] af        q12 ? ␅
    @+8646   [  8646] af        q13 ? after
    @+16147  [ 16147] am        q14 ? ␅
    @+16147  [ 16147] am        q15 ? after
    @+20508  [ 20508] arglist   q16 ? ␅
    @+20508  [ 20508] arglist   q17 ? after
    @+22669  [ 22669] audit     q18 ? ␅
    @+22669  [ 22669] audit     q19 ? after
    @+23724  [ 23724] avond     q20 ? ␅
    @+23724  [ 23724] avond     q21 ? after
    @+24241  [ 24241] baan      q22 ? ␅
    @+24241  [ 24241] baan      q23 ? after
    @+24526  [ 24526] babbel    q26 ? ␅
    @+24526  [ 24526] babbel    q27 ? after
    @+24575  [ 24575] baby      q28 ? ␅
    @+24575  [ 24575] baby      q29 ? it
    @+24575  [ 24575] baby      done. it
    @+24873  [ 24873] bad       q10 ? ␅
    @+24873  [ 24873] bad       q11 ? before
    @+49801  [ 49801] boks      q8  ? ␅
    @+49801  [ 49801] boks      q9  ? before
    @+99671  [ 99671] ex        q6  ? ␅
    @+99671  [ 99671] ex        q7  ? before
    @+199620 [199620] lijk      q0  ? ␅
    @+199620 [199620] lijk      q1  ? after
    @+199620 [199620] lijk      q2  ? ␅
    @+199620 [199620] lijk      q3  ? after
    @+199620 [199620] lijk      q4  ? ␅
    @+199620 [199620] lijk      q5  ? before

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1747 🥳 184 ⏱️ 0:01:07.112292

🤔 185 attempts
📜 1 sessions
🫧 6 chat sessions
⁉️ 23 chat prompts
🤖 23 glm-5.3-flash:cloud replies
🔥  3 🥵  9 😎 23 🥶 93 🧊 56

      $1 #185 extension       100.00°C 🥳 1000‰ ~129 used:0 [128]  source:glm
      $2 #161 implantation     48.33°C 🔥  996‰   ~2 used:3 [1]    source:glm
      $3 #183 construction     47.92°C 🔥  995‰   ~1 used:0 [0]    source:glm
      $4 #162 aménagement      43.15°C 🔥  992‰   ~3 used:3 [2]    source:glm
      $5 #172 installation     41.01°C 🥵  988‰   ~4 used:0 [3]    source:glm
      $6 #181 urbanisation     39.34°C 🥵  983‰   ~5 used:0 [4]    source:glm
      $7 #169 équipement       39.17°C 🥵  981‰   ~6 used:0 [5]    source:glm
      $8 #177 développement    36.94°C 🥵  966‰   ~7 used:0 [6]    source:glm
      $9 #151 infrastructure   36.58°C 🥵  963‰  ~10 used:3 [9]    source:glm
     $10 #131 structure        33.61°C 🥵  929‰  ~12 used:6 [11]   source:glm
     $11 #163 bâtiment         32.93°C 🥵  921‰   ~8 used:0 [7]    source:glm
     $14 #152 maillage         31.11°C 😎  874‰  ~13 used:0 [12]   source:glm
     $37  #95 organisation     21.15°C 🥶        ~42 used:0 [41]   source:glm
    $130  #57 encyclopédie     -0.60°C 🧊       ~130 used:0 [129]  source:glm

# [alphaguess.com](alphaguess.com) 🧩 #1238 🥳 30 ⏱️ 0:00:50.465010

🤔 30 attempts
📜 1 sessions

    @       [    0] aa      
    @+2802  [ 2802] ag      q10 ? ␅
    @+2802  [ 2802] ag      q11 ? after
    @+4421  [ 4421] alp     q12 ? ␅
    @+4421  [ 4421] alp     q13 ? after
    @+4619  [ 4619] am      q14 ? ␅
    @+4619  [ 4619] am      q15 ? after
    @+5342  [ 5342] ana     q16 ? ␅
    @+5342  [ 5342] ana     q17 ? after
    @+5714  [ 5714] and     q18 ? ␅
    @+5714  [ 5714] and     q19 ? after
    @+5766  [ 5766] ane     q22 ? ␅
    @+5766  [ 5766] ane     q23 ? after
    @+5825  [ 5825] anes    q24 ? ␅
    @+5825  [ 5825] anes    q25 ? after
    @+5866  [ 5866] anga    q26 ? ␅
    @+5866  [ 5866] anga    q27 ? after
    @+5876  [ 5876] angel   q28 ? ␅
    @+5876  [ 5876] angel   q29 ? it
    @+5876  [ 5876] angel   done. it
    @+5914  [ 5914] angioma q20 ? ␅
    @+5914  [ 5914] angioma q21 ? before
    @+6114  [ 6114] anis    q8  ? ␅
    @+6114  [ 6114] anis    q9  ? before
    @+12254 [12254] bail    q6  ? ␅
    @+12254 [12254] bail    q7  ? before
    @+24522 [24522] carabin q4  ? ␅
    @+24522 [24522] carabin q5  ? before
    @+49063 [49063] disturb q2  ? ␅
    @+49063 [49063] disturb q3  ? before
    @+98136 [98136] mac     q1  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1664 🥳 6 ⏱️ 0:01:29.573865

📜 1 sessions
💰 score: 18

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:NANNA n n n n n remain:5978
    ⬜⬜⬜⬜⬜ tried:DEKED n n n n n remain:2057
    ⬜⬜⬜⬜⬜ tried:COCOS n n n n n remain:305
    ⬜⬜⬜⬜⬜ tried:BUTUT n n n n n remain:64
    ⬜⬜⬜⬜🟨 tried:GRRRL n n n n m remain:12
    ⬜🟩🟩⬜⬜ tried:FILMI n Y Y n n remain:2

    Undos used: 3

      2 words remaining
    x 9 unused letters
    = 18 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1807 🥳 18 ⏱️ 0:02:34.742620

📜 1 sessions
💰 score: 9800

    3/6
    TASED ⬜⬜⬜🟨⬜
    OLEIN ⬜🟨🟨🟩⬜
    RELIC 🟩🟩🟩🟩🟩
    2/6
    RELIC 🟨⬜🟨🟩🟩
    LYRIC 🟩🟩🟩🟩🟩
    6/6
    LYRIC ⬜⬜🟩⬜⬜
    FARES ⬜⬜🟩🟨⬜
    PURGE ⬜⬜🟩⬜🟩
    HORDE ⬜🟩🟩⬜🟩
    BORNE ⬜🟩🟩⬜🟩
    TORTE 🟩🟩🟩🟩🟩
    5/6
    TORTE ⬜⬜⬜⬜🟩
    AGILE ⬜⬜⬜⬜🟩
    DUNCE ⬜⬜🟩🟩🟩
    CHAFE 🟨⬜⬜⬜🟩
    PENCE 🟩🟩🟩🟩🟩
    Final 2/2
    HYMEN 🟩🟩⬜🟨🟨
    HYENA 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1784 🥳 score:22 ⏱️ 0:01:44.704184

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. ETHER attempts:4 score:4
2. THUMP attempts:5 score:5
3. GUARD attempts:7 score:7
4. SPOIL attempts:6 score:6

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1784 🥳 score:63 ⏱️ 0:02:15.893405

📜 1 sessions

Octordle Classic

1. SLANT attempts:3 score:3
2. CLEAN attempts:4 score:4
3. SLOSH attempts:7 score:7
4. CROCK attempts:9 score:9
5. LATHE attempts:6 score:6
6. OTTER attempts:11 score:11
7. WHIFF attempts:10 score:10
8. BERRY attempts:13 score:13

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1764 🥳 score:40 ⏱️ 0:03:26.457904

📜 1 sessions

Sedecordle Classic sedecordle.com

1. SPOUT attempts:15 score:1
2. SUAVE attempts:9 score:5
3. FIELD attempts:18 score:1
4. OCTET attempts:5 score:8
5. SAPPY attempts:12 score:1
6. BLIMP attempts:7 score:2
7. LYNCH attempts:14 score:1
8. UPPER attempts:10 score:4
9. SLICE attempts:6 score:0
10. SHUSH attempts:13 score:6
11. EVOKE attempts:11 score:1
12. POSIT attempts:4 score:1
13. BLIND attempts:16 score:1
14. SUNNY attempts:8 score:6
15. WIGHT attempts:20 score:2
16. LASSO attempts:3 score:0

# [squareword.org](squareword.org) 🧩 #1777 🥳 8 ⏱️ 0:04:08.387497

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟨 🟨 🟨 🟨
    🟩 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟨 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    H E A T H
    A L P H A
    L U R I D
    A D O R E
    L E N D S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1714 🥳 53 ⏱️ 0:00:18.321048

🤔 54 attempts
📜 1 sessions
🫧 2 chat sessions
⁉️ 7 chat prompts
🤖 7 glm-5.3-flash:cloud replies
🥵  6 😎  4 🥶 41 🧊  2

     $1 #54 interpret      100.00°C 🥳 1000‰ ~52 used:0 [51]  source:glm
     $2 #52 infer           54.25°C 🥵  989‰  ~1 used:0 [0]   source:glm
     $3 #45 analyze         53.54°C 🥵  986‰  ~2 used:0 [1]   source:glm
     $4 #34 extrapolate     49.08°C 🥵  979‰  ~3 used:1 [2]   source:glm
     $5 #53 interpolate     48.19°C 🥵  975‰  ~4 used:0 [3]   source:glm
     $6 #47 calibrate       47.94°C 🥵  974‰  ~5 used:0 [4]   source:glm
     $7 #33 evaluate        41.99°C 🥵  924‰  ~6 used:1 [5]   source:glm
     $8 #29 assess          36.63°C 😎  768‰  ~7 used:1 [6]   source:glm
     $9 #49 determine       32.29°C 😎  422‰  ~8 used:0 [7]   source:glm
    $10 #48 conclude        30.86°C 😎  256‰  ~9 used:0 [8]   source:glm
    $11 #50 extrapolation   29.67°C 😎   47‰ ~10 used:0 [9]   source:glm
    $12 #28 approximation   28.56°C 🥶       ~14 used:1 [13]  source:glm
    $13 #51 hypothesize     28.46°C 🥶       ~15 used:0 [14]  source:glm
    $53  #2 cactus          -2.73°C 🧊       ~53 used:0 [52]  source:glm
