# 2026-12-08

- 🔗 spaceword.org 🧩 2026-12-07 🏁 score 2168 ranked 45.1% 121/268 ⏱️ 0:08:16.718163
- 🔗 wordgrid 🧩 #919 🟪 rarity:0.42 ⏱️ 0:02:47.311718
- 🔗 alfagok.diginaut.net 🧩 #766 🥳 40 ⏱️ 0:00:46.210683
- 🔗 alphaguess.com 🧩 #1233 🥳 30 ⏱️ 0:00:32.331833
- 🔗 dontwordle.com 🧩 #1659 🥳 6 ⏱️ 0:01:37.892460
- 🔗 dictionary.com hurdle 🧩 #1802 😦 15 ⏱️ 0:02:19.424127
- 🔗 Quordle Classic 🧩 #1779 🥳 score:20 ⏱️ 0:01:19.378194
- 🔗 Octordle Classic 🧩 #1779 🥳 score:60 ⏱️ 0:02:35.708696
- 🔗 Sedecordle Classic 🧩 #1759 🥳 score:49 ⏱️ 0:02:35.689983
- 🔗 squareword.org 🧩 #1772 🥳 8 ⏱️ 0:02:45.994820
- 🔗 cemantix.certitudes.org 🧩 #1742 🥳 215 ⏱️ 0:01:15.669157
- 🔗 cemantle.certitudes.org 🧩 #1709 🥳 180 ⏱️ 0:00:40.262777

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






# [spaceword.org](spaceword.org) 🧩 2026-12-07 🏁 score 2168 ranked 45.1% 121/268 ⏱️ 0:08:16.718163

📜 4 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 121/268

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ J I G _ _ _ _   
      _ _ _ _ _ U _ _ _ _   
      _ _ _ _ D I B _ _ _   
      _ _ _ X E D _ _ _ _   
      _ _ _ _ F E _ _ _ _   
      _ _ _ _ I _ _ _ _ _   
      _ _ _ T E A K _ _ _   
      _ _ _ O S S A _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #919 🟪 rarity:0.42 ⏱️ 0:02:47.311718

📜 2 sessions
🌌 🌌 🌌
🦄 🌌 🌌
🌌 🌌 🌌
Rarity: 0.42 🟪



# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #766 🥳 40 ⏱️ 0:00:46.210683

🤔 40 attempts
📜 1 sessions

    @        [     0] &-teken  
    @+199623 [199623] lijk     q0  ? ␅
    @+199623 [199623] lijk     q1  ? after
    @+199623 [199623] lijk     q2  ? ␅
    @+199623 [199623] lijk     q3  ? after
    @+199623 [199623] lijk     q4  ? ␅
    @+199623 [199623] lijk     q5  ? after
    @+199623 [199623] lijk     q6  ? ␅
    @+199623 [199623] lijk     q7  ? after
    @+224500 [224500] moord    q12 ? ␅
    @+224500 [224500] moord    q13 ? after
    @+227460 [227460] myosotis q20 ? ␅
    @+227460 [227460] myosotis q21 ? after
    @+227577 [227577] na       q22 ? ␅
    @+227577 [227577] na       q23 ? after
    @+227661 [227661] naakt    q30 ? ␅
    @+227661 [227661] naakt    q31 ? after
    @+227661 [227661] naakt    q32 ? ␅
    @+227661 [227661] naakt    q33 ? after
    @+227661 [227661] naakt    q34 ? ␅
    @+227661 [227661] naakt    q35 ? after
    @+227703 [227703] naaktst  q36 ? ␅
    @+227703 [227703] naaktst  q37 ? after
    @+227711 [227711] naald    q38 ? ␅
    @+227711 [227711] naald    q39 ? it
    @+227711 [227711] naald    done. it
    @+227752 [227752] naam     q28 ? ␅
    @+227752 [227752] naam     q29 ? before
    @+228017 [228017] nacht    q26 ? ␅
    @+228017 [228017] nacht    q27 ? before
    @+228997 [228997] nar      q25 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1233 🥳 30 ⏱️ 0:00:32.331833

🤔 30 attempts
📜 1 sessions

    @        [     0] aa        
    @+98136  [ 98136] mac       q0  ? ␅
    @+98136  [ 98136] mac       q1  ? after
    @+98136  [ 98136] mac       q2  ? ␅
    @+98136  [ 98136] mac       q3  ? after
    @+98136  [ 98136] mac       q4  ? ␅
    @+98136  [ 98136] mac       q5  ? after
    @+98136  [ 98136] mac       q6  ? ␅
    @+98136  [ 98136] mac       q7  ? after
    @+122711 [122711] parol     q10 ? ␅
    @+122711 [122711] parol     q11 ? after
    @+125765 [125765] petrol    q16 ? ␅
    @+125765 [125765] petrol    q17 ? after
    @+127048 [127048] pi        q18 ? ␅
    @+127048 [127048] pi        q19 ? after
    @+127098 [127098] pic       q24 ? ␅
    @+127098 [127098] pic       q25 ? after
    @+127136 [127136] pick      q28 ? ␅
    @+127136 [127136] pick      q29 ? it
    @+127136 [127136] pick      done. it
    @+127290 [127290] picturize q26 ? ␅
    @+127290 [127290] picturize q27 ? before
    @+127480 [127480] pike      q22 ? ␅
    @+127480 [127480] pike      q23 ? before
    @+127926 [127926] pipe      q20 ? ␅
    @+127926 [127926] pipe      q21 ? before
    @+128829 [128829] play      q14 ? ␅
    @+128829 [128829] play      q15 ? before
    @+134989 [134989] prop      q12 ? ␅
    @+134989 [134989] prop      q13 ? before
    @+147296 [147296] rho       q9  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1659 🥳 6 ⏱️ 0:01:37.892460

📜 1 sessions
💰 score: 88

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:PENNE n n n n n remain:4618
    ⬜⬜⬜⬜⬜ tried:SHUSH n n n n n remain:1287
    ⬜⬜⬜⬜⬜ tried:MORRO n n n n n remain:312
    ⬜⬜⬜⬜⬜ tried:KIBBI n n n n n remain:75
    🟨⬜⬜⬜⬜ tried:ADDAX m n n n n remain:23
    ⬜🟩⬜⬜🟩 tried:JAGGY n Y n n Y remain:11

    Undos used: 3

      11 words remaining
    x 8 unused letters
    = 88 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1802 😦 15 ⏱️ 0:02:19.424127

📜 2 sessions
💰 score: 5160

    3/6
    EARNS 🟨🟩⬜🟨⬜
    VANED ⬜🟩🟩🟨⬜
    CANOE 🟩🟩🟩🟩🟩
    2/6
    CANOE ⬜🟨⬜⬜🟩
    STAKE 🟩🟩🟩🟩🟩
    3/6
    STAKE 🟨⬜🟨⬜🟨
    NARES ⬜🟨⬜🟨🟨
    ESSAY 🟩🟩🟩🟩🟩
    5/6
    ESSAY 🟨⬜⬜⬜⬜
    BORED ⬜⬜⬜🟨🟨
    GUIDE ⬜⬜🟩🟨🟩
    DWINE 🟩⬜🟩⬜🟩
    DEICE 🟩🟩🟩🟩🟩
    Final 2/2
    ????? ⬜🟩🟨⬜🟨
    ????? ⬜🟩⬜🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1779 🥳 score:20 ⏱️ 0:01:19.378194

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. CRUST attempts:3 score:3
2. VERGE attempts:6 score:6
3. MUCKY attempts:4 score:4
4. PUFFY attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1779 🥳 score:60 ⏱️ 0:02:35.708696

📜 1 sessions

Octordle Classic

1. RAISE attempts:3 score:3
2. GIDDY attempts:6 score:6
3. HONEY attempts:8 score:8
4. WAFER attempts:13 score:13
5. HARRY attempts:9 score:9
6. TRADE attempts:7 score:7
7. UDDER attempts:10 score:10
8. CLAIM attempts:4 score:4

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1759 🥳 score:49 ⏱️ 0:02:35.689983

📜 1 sessions

Sedecordle Classic sedecordle.com

1. TRUNK attempts:19 score:1
2. WORRY attempts:14 score:9
3. KINKY attempts:18 score:1
4. RISER attempts:4 score:8
5. SLEPT attempts:15 score:1
6. BATHE attempts:8 score:5
7. APPLE attempts:11 score:1
8. BLITZ attempts:13 score:1
9. NAIVE attempts:5 score:0
10. ASIDE attempts:2 score:5
11. CREPE attempts:10 score:1
12. ALLOT attempts:16 score:0
13. TOTAL attempts:9 score:0
14. FORTY attempts:12 score:9
15. THRUM attempts:7 score:0
16. BINGO attempts:17 score:7

# [squareword.org](squareword.org) 🧩 #1772 🥳 8 ⏱️ 0:02:45.994820

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟨
    🟩 🟨 🟨 🟨 🟩
    🟨 🟩 🟨 🟩 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    P S A L M
    A E R I E
    U P S E T
    S I E G E
    E A S E D

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1742 🥳 215 ⏱️ 0:01:15.669157

🤔 216 attempts
📜 1 sessions
🫧 6 chat sessions
⁉️ 25 chat prompts
🤖 25 glm-5.3-flash:cloud replies
😱   1 🔥   1 🥵   7 😎  46 🥶 115 🧊  45

      $1 #216 enregistrement    100.00°C 🥳 1000‰ ~171 used:0 [170]  source:glm
      $2 #183 enregistrer        60.68°C 😱  999‰   ~1 used:5 [0]    source:glm
      $3 #188 fichier            43.94°C 🔥  991‰   ~2 used:0 [1]    source:glm
      $4 #164 saisie             37.39°C 🥵  966‰   ~8 used:6 [7]    source:glm
      $5 #185 document           36.95°C 🥵  965‰   ~3 used:0 [2]    source:glm
      $6 #151 paramètre          34.69°C 🥵  941‰   ~7 used:5 [6]    source:glm
      $7 #184 archiver           34.47°C 🥵  940‰   ~4 used:0 [3]    source:glm
      $8 #137 utilisateur        34.07°C 🥵  935‰   ~6 used:4 [5]    source:glm
      $9 #202 formulaire         32.09°C 🥵  904‰   ~5 used:0 [4]    source:glm
     $10 #112 logiciel           32.04°C 🥵  903‰   ~9 used:6 [8]    source:glm
     $11 #117 application        30.86°C 😎  874‰  ~53 used:3 [52]   source:glm
     $12 #150 notification       30.72°C 😎  871‰  ~10 used:0 [9]    source:glm
     $57 #171 calcul             20.61°C 🥶        ~61 used:0 [60]   source:glm
    $172 #131 plate              -0.05°C 🧊       ~172 used:0 [171]  source:glm

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1709 🥳 180 ⏱️ 0:00:40.262777

🤔 181 attempts
📜 1 sessions
🫧 5 chat sessions
⁉️ 20 chat prompts
🤖 20 glm-5.3-flash:cloud replies
😱   1 🔥   3 🥵   6 😎   8 🥶 154 🧊   8

      $1 #181 expenditure    100.00°C 🥳 1000‰ ~173 used:0  [172]  source:glm
      $2 #175 spending        66.10°C 😱  999‰   ~1 used:2  [0]    source:glm
      $3 #161 budget          53.16°C 🔥  996‰   ~4 used:3  [3]    source:glm
      $4 #166 allocation      49.60°C 🔥  993‰   ~2 used:0  [1]    source:glm
      $5 #178 costs           47.79°C 🔥  992‰   ~3 used:0  [2]    source:glm
      $6 #177 consumption     46.61°C 🥵  989‰   ~5 used:0  [4]    source:glm
      $7 #165 subsidy         41.59°C 🥵  981‰   ~6 used:0  [5]    source:glm
      $8 #179 disbursement    40.07°C 🥵  976‰   ~7 used:0  [6]    source:glm
      $9 #172 fiscal          36.25°C 🥵  949‰   ~8 used:0  [7]    source:glm
     $10 #167 finances        35.42°C 🥵  943‰   ~9 used:0  [8]    source:glm
     $11 #173 funds           32.24°C 🥵  908‰  ~10 used:0  [9]    source:glm
     $12 #162 money           28.18°C 😎  799‰  ~11 used:0  [10]   source:glm
     $20 #157 threshold       21.00°C 🥶        ~28 used:0  [27]   source:glm
    $174  #71 globe           -0.19°C 🧊       ~174 used:0  [173]  source:glm
