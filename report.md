# 2026-12-03

- 🔗 spaceword.org 🧩 2026-12-02 🏁 score 2172 ranked 22.4% 66/294 ⏱️ 0:11:45.517465
- 🔗 wordgrid 🧩 #915 🟪 rarity:0.27 ⏱️ 0:04:02.159076
- 🔗 alfagok.diginaut.net 🧩 #761 🥳 44 ⏱️ 0:01:31.711815
- 🔗 alphaguess.com 🧩 #1228 🥳 30 ⏱️ 0:00:33.327695
- 🔗 dictionary.com hurdle 🧩 #1797 🥳 17 ⏱️ 0:03:10.953676
- 🔗 dontwordle.com 🧩 #1654 🤷 6 ⏱️ 0:02:20.181215
- 🔗 Quordle Classic 🧩 #1774 🥳 score:19 ⏱️ 0:01:56.161619
- 🔗 Octordle Classic 🧩 #1774 🥳 score:53 ⏱️ 0:02:21.439854
- 🔗 Sedecordle Classic 🧩 #1754 🥳 score:38 ⏱️ 0:03:26.466992
- 🔗 squareword.org 🧩 #1767 🥳 7 ⏱️ 0:02:17.924702
- 🔗 cemantle.certitudes.org 🧩 #1704 🥳 67 ⏱️ 0:02:21.964492
- 🔗 cemantix.certitudes.org 🧩 #1737 🥳 268 ⏱️ 0:33:40.214001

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




# [spaceword.org](spaceword.org) 🧩 2026-12-02 🏁 score 2172 ranked 22.4% 66/294 ⏱️ 0:11:45.517465

📜 3 sessions
- tiles: 21/21
- score: 2172 bonus: +72
- rank: 66/294

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ Z I T _ _ _ _   
      _ _ _ E _ O M _ _ _   
      _ _ _ K O R E _ _ _   
      _ _ _ _ F U N _ _ _   
      _ _ _ _ _ L I _ _ _   
      _ _ _ P A A N _ _ _   
      _ _ _ _ _ E X _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-12-02 🤔 rarity:nan ⏱️ 0:03:46.483687

📜 1 sessions
🌌 🦄 🌌
🌌 🌌 🌌
🌌 🦄 🌌

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #915 🟪 rarity:0.27 ⏱️ 0:04:02.159076

📜 3 sessions
🌌 🦄 🌌
🌌 🌌 🌌
🌌 🦄 🌌
Rarity: 0.27 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #761 🥳 44 ⏱️ 0:01:31.711815

🤔 44 attempts
📜 1 sessions

    @        [     0] &-teken  
    @+199623 [199623] lijk     q0  ? ␅
    @+199623 [199623] lijk     q1  ? after
    @+199623 [199623] lijk     q2  ? ␅
    @+199623 [199623] lijk     q3  ? after
    @+199623 [199623] lijk     q4  ? ␅
    @+199623 [199623] lijk     q5  ? after
    @+211540 [211540] mdlxx    q14 ? ␅
    @+211540 [211540] mdlxx    q15 ? .
    @+211655 [211655] meconium q22 ? ␅
    @+211655 [211655] meconium q23 ? after
    @+213846 [213846] mei      q26 ? ␅
    @+213846 [213846] mei      q27 ? after
    @+214662 [214662] men      q28 ? ␅
    @+214662 [214662] men      q29 ? after
    @+214678 [214678] mende    q36 ? ␅
    @+214678 [214678] mende    q37 ? after
    @+214692 [214692] meneer   q40 ? ␅
    @+214692 [214692] meneer   q41 ? after
    @+214698 [214698] menen    q42 ? ␅
    @+214698 [214698] menen    q43 ? it
    @+214698 [214698] menen    done. it
    @+214706 [214706] meng     q34 ? ␅
    @+214706 [214706] meng     q35 ? before
    @+214881 [214881] mens     q32 ? ␅
    @+214881 [214881] mens     q33 ? before
    @+215447 [215447] merk     q30 ? ␅
    @+215447 [215447] merk     q31 ? before
    @+216540 [216540] mi       q24 ? ␅
    @+216540 [216540] mi       q25 ? before
    @+223481 [223481] molen    q11 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1228 🥳 30 ⏱️ 0:00:33.327695

🤔 30 attempts
📜 1 sessions

    @        [     0] aa      
    @+98136  [ 98136] mac     q0  ? ␅
    @+98136  [ 98136] mac     q1  ? after
    @+98136  [ 98136] mac     q2  ? ␅
    @+98136  [ 98136] mac     q3  ? after
    @+98136  [ 98136] mac     q4  ? ␅
    @+98136  [ 98136] mac     q5  ? after
    @+98136  [ 98136] mac     q6  ? ␅
    @+98136  [ 98136] mac     q7  ? after
    @+147297 [147297] rho     q8  ? ␅
    @+147297 [147297] rho     q9  ? after
    @+159579 [159579] slug    q12 ? ␅
    @+159579 [159579] slug    q13 ? after
    @+165738 [165738] stipe   q14 ? ␅
    @+165738 [165738] stipe   q15 ? after
    @+166491 [166491] streak  q20 ? ␅
    @+166491 [166491] streak  q21 ? after
    @+166575 [166575] strep   q26 ? ␅
    @+166575 [166575] strep   q27 ? after
    @+166609 [166609] stretch q28 ? ␅
    @+166609 [166609] stretch q29 ? it
    @+166609 [166609] stretch done. it
    @+166671 [166671] stride  q24 ? ␅
    @+166671 [166671] stride  q25 ? before
    @+166858 [166858] strop   q22 ? ␅
    @+166858 [166858] strop   q23 ? before
    @+167257 [167257] suba    q18 ? ␅
    @+167257 [167257] suba    q19 ? before
    @+168782 [168782] sulfur  q16 ? ␅
    @+168782 [168782] sulfur  q17 ? before
    @+171896 [171896] tag     q11 ? before

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1797 🥳 17 ⏱️ 0:03:10.953676

📜 1 sessions
💰 score: 9900

    4/6
    LEANS 🟨⬜⬜⬜🟨
    SLOTH 🟩🟨⬜🟨⬜
    SPLIT 🟩⬜🟨🟨🟩
    STILT 🟩🟩🟩🟩🟩
    5/6
    STILT ⬜⬜⬜⬜⬜
    CAPER ⬜🟩⬜⬜⬜
    MANGO 🟩🟩🟩🟩⬜
    MANGY 🟩🟩🟩🟩⬜
    MANGA 🟩🟩🟩🟩🟩
    3/6
    MANGA ⬜⬜⬜⬜⬜
    CRIES ⬜🟨🟨⬜🟨
    VISOR 🟩🟩🟩🟩🟩
    4/6
    VISOR ⬜⬜⬜⬜⬜
    PLANE ⬜⬜⬜🟨🟩
    NUDGE 🟨⬜⬜⬜🟩
    FENCE 🟩🟩🟩🟩🟩
    Final 1/2
    ARGUE 🟩🟩🟩🟩🟩

# [dontwordle.com](dontwordle.com) 🧩 #1654 🤷 6 ⏱️ 0:02:20.181215

📜 1 sessions
💰 score: 0

ELIMINATED
> Well technically I didn't Wordle!

    ⬜⬜⬜⬜⬜ tried:FUGGY n n n n n remain:7181
    ⬜⬜⬜⬜⬜ tried:TESTS n n n n n remain:1065
    ⬜⬜⬜⬜⬜ tried:WANNA n n n n n remain:205
    🟩⬜⬜⬜⬜ tried:COOCH Y n n n n remain:5
    🟩🟨⬜⬜⬜ tried:CIRRI n m n n n remain:1
    ⬛⬛⬛⬛⬛ tried:????? remain:0

    Undos used: 5

      0 words remaining
    x 0 unused letters
    = 0 total score

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1774 🥳 score:19 ⏱️ 0:01:56.161619

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. EATEN attempts:5 score:5
2. YIELD attempts:7 score:7
3. THRUM attempts:4 score:4
4. SMELT attempts:3 score:3

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1774 🥳 score:53 ⏱️ 0:02:21.439854

📜 1 sessions

Octordle Classic

1. LIMIT attempts:4 score:4
2. ACRID attempts:7 score:7
3. PECAN attempts:6 score:6
4. STEAM attempts:5 score:5
5. ENTRY attempts:3 score:3
6. BLOND attempts:8 score:8
7. WEAVE attempts:11 score:11
8. BRUTE attempts:9 score:9

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1754 🥳 score:38 ⏱️ 0:03:26.466992

📜 1 sessions

Sedecordle Classic sedecordle.com

1. WAGER attempts:13 score:1
2. OVOID attempts:7 score:3
3. ROAST attempts:2 score:0
4. STORK attempts:9 score:2
5. WISER attempts:10 score:1
6. CLUED attempts:4 score:0
7. ASKEW attempts:12 score:1
8. EXULT attempts:5 score:2
9. ARROW attempts:11 score:1
10. DOPEY attempts:16 score:1
11. DIZZY attempts:17 score:1
12. VIDEO attempts:6 score:7
13. JOLLY attempts:19 score:1
14. SNORE attempts:15 score:9
15. TRACK attempts:8 score:0
16. SHRUG attempts:14 score:8

# [squareword.org](squareword.org) 🧩 #1767 🥳 7 ⏱️ 0:02:17.924702

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟨 🟨 🟨 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟨 🟨 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    T A P A S
    W R I S T
    I R A T E
    G O N E R
    S W O R N

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1704 🥳 67 ⏱️ 0:02:21.964492

🤔 68 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 14 chat prompts
🤖 14 gemma4:latest replies
🔥  2 🥵  7 😎 16 🥶 41 🧊  1

     $1 #68 wisdom          100.00°C 🥳 1000‰ ~67 used:0  [66]  source:gemma4
     $2 #23 aphorism         47.87°C 🔥  994‰  ~6 used:13 [5]   source:gemma4
     $3 #21 maxim            46.56°C 🔥  990‰  ~5 used:12 [4]   source:gemma4
     $4 #22 adage            42.58°C 🥵  969‰  ~9 used:6  [8]   source:gemma4
     $5 #52 dictum           41.67°C 🥵  957‰  ~7 used:2  [6]   source:gemma4
     $6 #24 axiom            41.58°C 🥵  956‰  ~8 used:2  [7]   source:gemma4
     $7 #53 truism           40.06°C 🥵  943‰  ~1 used:1  [0]   source:gemma4
     $8 #48 philosophy       39.24°C 🥵  934‰  ~2 used:1  [1]   source:gemma4
     $9 #40 platitude        38.96°C 🥵  926‰  ~3 used:1  [2]   source:gemma4
    $10 #29 proverb          38.80°C 🥵  923‰  ~4 used:0  [3]   source:gemma4
    $11 #36 dogma            37.27°C 😎  884‰ ~10 used:0  [9]   source:gemma4
    $12 #18 belief           36.77°C 😎  863‰ ~11 used:1  [10]  source:gemma4
    $27 #19 creed            28.08°C 🥶       ~26 used:0  [25]  source:gemma4
    $68  #6 leather          -0.42°C 🧊       ~68 used:0  [67]  source:gemma4

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1737 🥳 268 ⏱️ 0:33:40.214001

🤔 269 attempts
📜 1 sessions
🫧 15 chat sessions
⁉️ 64 chat prompts
🤖 4 glm-5.3-flash:cloud replies
🤖 60 FirstPrinciples/quark-q8:latest replies
🔥   5 🥵  16 😎  63 🥶 150 🧊  34

      $1 #269 apte             100.00°C 🥳 1000‰ ~235 used:0  [234]  source:glm            
      $2 #161 capacité          53.47°C 🔥  998‰  ~17 used:35 [16]   source:FirstPrinciples
      $3 #160 aptitude          50.73°C 🔥  996‰  ~16 used:23 [15]   source:FirstPrinciples
      $4 #243 adéquat           50.22°C 🔥  994‰   ~1 used:7  [0]    source:FirstPrinciples
      $5 #231 besoin            47.53°C 🔥  992‰   ~2 used:10 [1]    source:FirstPrinciples
      $6 #164 devoir            46.29°C 🔥  990‰  ~11 used:12 [10]   source:FirstPrinciples
      $7 #163 compétence        43.79°C 🥵  983‰  ~12 used:2  [11]   source:FirstPrinciples
      $8 #193 exigence          43.11°C 🥵  980‰  ~13 used:2  [12]   source:FirstPrinciples
      $9 #196 nécessité         41.52°C 🥵  972‰  ~14 used:2  [13]   source:FirstPrinciples
     $10 #253 nécessairement    41.20°C 🥵  971‰   ~3 used:0  [2]    source:FirstPrinciples
     $11 #187 pouvoir           41.07°C 🥵  970‰  ~15 used:2  [14]   source:FirstPrinciples
     $23 #168 qualité           34.44°C 😎  893‰  ~19 used:0  [18]   source:FirstPrinciples
     $86 #158 environnement     22.57°C 🥶        ~89 used:0  [88]   source:FirstPrinciples
    $236  #19 froid             -0.01°C 🧊       ~236 used:0  [235]  source:FirstPrinciples
