# 2026-12-14

- 🔗 spaceword.org 🧩 2026-12-13 🏁 score 2168 ranked 45.2% 119/263 ⏱️ 0:54:29.568421
- 🔗 wordgrid 🧩 #925 🟪 rarity:0.32 ⏱️ 0:02:06.353588
- 🔗 alfagok.diginaut.net 🧩 #772 🥳 36 ⏱️ 0:00:37.083457
- 🔗 alphaguess.com 🧩 #1239 🥳 40 ⏱️ 0:00:43.199223
- 🔗 dontwordle.com 🧩 #1665 🥳 6 ⏱️ 0:01:28.965000
- 🔗 dictionary.com hurdle 🧩 #1808 🥳 16 ⏱️ 0:03:15.130841
- 🔗 Quordle Classic 🧩 #1785 🥳 score:25 ⏱️ 0:01:38.774895
- 🔗 Octordle Classic 🧩 #1785 🥳 score:65 ⏱️ 0:01:37.759156
- 🔗 Sedecordle Classic 🧩 #1765 🥳 score:39 ⏱️ 0:02:29.017238
- 🔗 squareword.org 🧩 #1778 🥳 7 ⏱️ 0:01:50.578997
- 🔗 cemantix.certitudes.org 🧩 #1748 🥳 294 ⏱️ 0:07:04.827693
- 🔗 cemantle.certitudes.org 🧩 #1715 🥳 257 ⏱️ 0:06:16.814380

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












# [spaceword.org](spaceword.org) 🧩 2026-12-13 🏁 score 2168 ranked 45.2% 119/263 ⏱️ 0:54:29.568421

📜 4 sessions
- tiles: 21/21
- score: 2168 bonus: +68
- rank: 119/263

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ I _ _ _ T _ _   
      _ W _ L O G J A M _   
      _ I _ E _ O _ G I _   
      _ S E X U A L _ D _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #925 🟪 rarity:0.32 ⏱️ 0:02:06.353588

📜 2 sessions
🌌 🌌 🌌
🌌 🌌 🦄
🌌 🌌 🌌
Rarity: 0.32 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #772 🥳 36 ⏱️ 0:00:37.083457

🤔 36 attempts
📜 1 sessions

    @        [     0] &-teken    
    @+199621 [199621] lijk       q0  ? ␅
    @+199621 [199621] lijk       q1  ? after
    @+199621 [199621] lijk       q2  ? ␅
    @+199621 [199621] lijk       q3  ? after
    @+199621 [199621] lijk       q4  ? ␅
    @+199621 [199621] lijk       q5  ? after
    @+299496 [299496] schroot    q6  ? ␅
    @+299496 [299496] schroot    q7  ? after
    @+349275 [349275] vakantie   q8  ? ␅
    @+349275 [349275] vakantie   q9  ? after
    @+374009 [374009] vrij       q10 ? ␅
    @+374009 [374009] vrij       q11 ? after
    @+375452 [375452] vuur       q18 ? ␅
    @+375452 [375452] vuur       q19 ? after
    @+375846 [375846] waak       q22 ? ␅
    @+375846 [375846] waak       q23 ? after
    @+376043 [376043] waardering q24 ? ␅
    @+376043 [376043] waardering q25 ? after
    @+376143 [376143] waardin    q26 ? ␅
    @+376143 [376143] waardin    q27 ? after
    @+376196 [376196] waarlijk   q28 ? ␅
    @+376196 [376196] waarlijk   q29 ? after
    @+376218 [376218] waarna     q30 ? ␅
    @+376218 [376218] waarna     q31 ? after
    @+376224 [376224] waarneem   q32 ? ␅
    @+376224 [376224] waarneem   q33 ? after
    @+376235 [376235] waarnemen  q34 ? ␅
    @+376235 [376235] waarnemen  q35 ? it
    @+376235 [376235] waarnemen  done. it
    @+376248 [376248] waarneming q21 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1239 🥳 40 ⏱️ 0:00:43.199223

🤔 40 attempts
📜 1 sessions

    @        [     0] aa           
    @+98136  [ 98136] mac          q0  ? ␅
    @+98136  [ 98136] mac          q1  ? after
    @+98136  [ 98136] mac          q2  ? ␅
    @+98136  [ 98136] mac          q3  ? after
    @+98136  [ 98136] mac          q4  ? ␅
    @+98136  [ 98136] mac          q5  ? after
    @+147296 [147296] rho          q6  ? ␅
    @+147296 [147296] rho          q7  ? after
    @+159578 [159578] slug         q10 ? ␅
    @+159578 [159578] slug         q11 ? after
    @+165737 [165737] stipe        q12 ? ␅
    @+165737 [165737] stipe        q13 ? after
    @+166087 [166087] stop         q20 ? ␅
    @+166087 [166087] stop         q21 ? after
    @+166285 [166285] straight     q22 ? ␅
    @+166285 [166285] straight     q23 ? after
    @+166383 [166383] strap        q24 ? ␅
    @+166383 [166383] strap        q25 ? after
    @+166407 [166407] strata       q28 ? ␅
    @+166407 [166407] strata       q29 ? after
    @+166416 [166416] strategise   q30 ? ␅
    @+166416 [166416] strategise   q31 ? after
    @+166422 [166422] strategize   q32 ? ␅
    @+166422 [166422] strategize   q33 ? after
    @+166425 [166425] strategizing q36 ? ␅
    @+166425 [166425] strategizing q37 ? after
    @+166426 [166426] strategy     q38 ? ␅
    @+166426 [166426] strategy     q39 ? it
    @+166426 [166426] strategy     done. it
    @+166427 [166427] strath       q35 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1665 🥳 6 ⏱️ 0:01:28.965000

📜 1 sessions
💰 score: 16

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:MAGMA n n n n n remain:5731
    ⬜⬜⬜⬜⬜ tried:HOLLO n n n n n remain:2183
    ⬜⬜⬜⬜⬜ tried:JIFFS n n n n n remain:418
    ⬜🟨⬜⬜⬜ tried:BUBBY n m n n n remain:61
    🟨⬜🟨⬜⬜ tried:UNCUT m n m n n remain:5
    🟩🟩🟩⬜⬜ tried:CRUCK Y Y Y n n remain:2

    Undos used: 4

      2 words remaining
    x 8 unused letters
    = 16 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1808 🥳 16 ⏱️ 0:03:15.130841

📜 1 sessions
💰 score: 10000

    4/6
    SANER ⬜🟨⬜🟨⬜
    DELTA 🟨🟨🟨⬜🟨
    BLADE ⬜🟩🟩🟩🟩
    GLADE 🟩🟩🟩🟩🟩
    2/6
    GLADE ⬜🟩⬜⬜🟩
    SLOPE 🟩🟩🟩🟩🟩
    5/6
    SLOPE 🟩⬜⬜⬜🟩
    STARE 🟩🟩🟩⬜🟩
    DANGS ⬜🟨⬜⬜🟨
    KARTS ⬜🟨⬜🟨🟨
    STAVE 🟩🟩🟩🟩🟩
    3/6
    STAVE 🟩⬜⬜⬜🟨
    SIXER 🟩⬜⬜🟩🟩
    SOBER 🟩🟩🟩🟩🟩
    Final 2/2
    VAULT 🟩🟨⬜🟨🟨
    VITAL 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1785 🥳 score:25 ⏱️ 0:01:38.774895

📜 2 sessions

Quordle Classic m-w.com/games/quordle/

1. PIVOT attempts:5 score:5
2. PASTY attempts:4 score:4
3. WITTY attempts:9 score:9
4. SCOFF attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1785 🥳 score:65 ⏱️ 0:01:37.759156

📜 1 sessions

Octordle Classic

1. CREME attempts:6 score:6
2. PRIZE attempts:11 score:12
3. BRIDE attempts:9 score:10
4. BONEY attempts:7 score:8
5. GROVE attempts:10 score:11
6. BATHE attempts:8 score:9
7. AVERT attempts:4 score:4
8. MUSTY attempts:5 score:5

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1765 🥳 score:39 ⏱️ 0:02:29.017238

📜 1 sessions

Sedecordle Classic sedecordle.com

1. KNOCK attempts:18 score:1
2. CABAL attempts:4 score:8
3. PSALM attempts:10 score:1
4. STRAP attempts:8 score:0
5. ZESTY attempts:15 score:1
6. PLEAT attempts:5 score:5
7. AGREE attempts:12 score:1
8. THICK attempts:9 score:2
9. SKULK attempts:7 score:0
10. BRIBE attempts:16 score:7
11. GREED attempts:13 score:1
12. BOARD attempts:14 score:3
13. PENAL attempts:6 score:0
14. GONAD attempts:11 score:6
15. SINEW attempts:3 score:0
16. SPICE attempts:17 score:3

# [squareword.org](squareword.org) 🧩 #1778 🥳 7 ⏱️ 0:01:50.578997

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S P A S M
    C I R C A
    R E G A L
    A T O L L
    M A N E S

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1748 🥳 294 ⏱️ 0:07:04.827693

🤔 295 attempts
📜 2 sessions
🫧 11 chat sessions
⁉️ 56 chat prompts
🤖 56 huihui_ai/Qwen4-abliterated:latest replies
🔥   6 🥵   9 😎  47 🥶 100 🧊 132

      $1 #295 suivi             100.00°C 🥳 1000‰ ~163 used:0  [162]  source:huihui_ai
      $2 #292 gestion            61.54°C 😱  999‰   ~1 used:0  [0]    source:huihui_ai
      $3 #294 pilotage           60.81°C 🔥  998‰   ~2 used:0  [1]    source:huihui_ai
      $4 #289 coordination       57.15°C 🔥  995‰   ~3 used:0  [2]    source:huihui_ai
      $5 #219 mise               56.86°C 🔥  994‰   ~9 used:19 [8]    source:huihui_ai
      $6 #277 accompagnement     55.42°C 🔥  993‰   ~4 used:4  [3]    source:huihui_ai
      $7 #208 opérationnel       53.62°C 🔥  991‰   ~8 used:14 [7]    source:huihui_ai
      $8 #222 réalisation        50.22°C 🥵  985‰  ~13 used:3  [12]   source:huihui_ai
      $9 #284 encadrement        47.55°C 🥵  975‰   ~5 used:1  [4]    source:huihui_ai
     $10 #244 finalisation       46.89°C 🥵  970‰  ~10 used:2  [9]    source:huihui_ai
     $11 #223 service            46.38°C 🥵  964‰  ~11 used:2  [10]   source:huihui_ai
     $17 #282 appui              40.62°C 😎  897‰  ~16 used:0  [15]   source:huihui_ai
     $64 #210 dynamique          23.23°C 🥶        ~72 used:0  [71]   source:huihui_ai
    $164 #131 onagre             -0.03°C 🧊       ~164 used:0  [163]  source:huihui_ai

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1715 🥳 257 ⏱️ 0:06:16.814380

🤔 258 attempts
📜 1 sessions
🫧 11 chat sessions
⁉️ 57 chat prompts
🤖 57 huihui_ai/Qwen4-abliterated:latest replies
🔥   2 🥵   8 😎  39 🥶 200 🧊   8

      $1 #258 sketch            100.00°C 🥳 1000‰ ~250 used:0  [249]  source:huihui_ai
      $2 #236 skit               46.34°C 🔥  995‰   ~2 used:5  [1]    source:huihui_ai
      $3 #239 caricature         43.71°C 🔥  992‰   ~1 used:0  [0]    source:huihui_ai
      $4 #240 comic              40.46°C 🥵  979‰   ~3 used:0  [2]    source:huihui_ai
      $5 #247 spoof              40.11°C 🥵  977‰   ~4 used:0  [3]    source:huihui_ai
      $6 #136 monologue          39.85°C 🥵  975‰  ~41 used:31 [40]   source:huihui_ai
      $7 #234 parody             39.80°C 🥵  974‰   ~7 used:4  [6]    source:huihui_ai
      $8 #111 script             37.76°C 🥵  966‰  ~39 used:25 [38]   source:huihui_ai
      $9 #231 satirical          36.55°C 🥵  951‰   ~5 used:2  [4]    source:huihui_ai
     $10 #181 document           35.03°C 🥵  933‰  ~29 used:12 [28]   source:huihui_ai
     $11 #220 comedy             34.47°C 🥵  928‰   ~6 used:3  [5]    source:huihui_ai
     $12 #132 character          31.81°C 😎  875‰  ~42 used:4  [41]   source:huihui_ai
     $51 #179 novel              22.89°C 🥶        ~54 used:0  [53]   source:huihui_ai
    $251 #218 volume             -0.21°C 🧊       ~251 used:0  [250]  source:huihui_ai
