# 2026-12-29

- 🔗 spaceword.org 🧩 2026-12-28 🏁 score 2173 ranked 6.9% 19/274 ⏱️ 1:45:54.897596
- 🔗 wordgrid 🧩 #941 🟪 rarity:0.3 ⏱️ 0:04:48.499761
- 🔗 alfagok.diginaut.net 🧩 #787 🥳 48 ⏱️ 0:00:57.550773
- 🔗 alphaguess.com 🧩 #1254 🥳 24 ⏱️ 0:00:27.223852
- 🔗 dontwordle.com 🧩 #1680 🥳 6 ⏱️ 0:01:41.550005
- 🔗 dictionary.com hurdle 🧩 #1823 🥳 16 ⏱️ 0:02:37.233593
- 🔗 Quordle Classic 🧩 #1800 🥳 score:23 ⏱️ 0:01:35.280954
- 🔗 Octordle Classic 🧩 #1800 🥳 score:53 ⏱️ 0:02:17.879617
- 🔗 Sedecordle Classic 🧩 #1780 🥳 score:48 ⏱️ 0:03:48.424369
- 🔗 squareword.org 🧩 #1793 🥳 7 ⏱️ 0:02:03.230906
- 🔗 cemantle.certitudes.org 🧩 #1730 🥳 254 ⏱️ 0:33:10.510963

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












# [spaceword.org](spaceword.org) 🧩 2026-12-28 🏁 score 2173 ranked 6.9% 19/274 ⏱️ 1:45:54.897596

📜 3 sessions
- tiles: 21/21
- score: 2173 bonus: +73
- rank: 19/274

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ J A B _ _ _   
      _ _ _ _ O I _ _ _ _   
      _ _ _ _ _ D O _ _ _   
      _ _ _ _ R E X _ _ _   
      _ _ _ _ O _ Y _ _ _   
      _ _ _ _ Q _ G _ _ _   
      _ _ _ _ U _ E _ _ _   
      _ _ _ _ E O N _ _ _   
      _ _ _ _ T _ S _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-12-28 🤔 rarity:nan ⏱️ 0:04:29.306026

📜 1 sessions
🌌 🌌 🌌
🌌 🦄 🌌
🌌 🌌 🦄

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #941 🟪 rarity:0.3 ⏱️ 0:04:48.499761

📜 3 sessions
🌌 🌌 🌌
🌌 🦄 🌌
🌌 🌌 🦄
Rarity: 0.3 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #787 🥳 48 ⏱️ 0:00:57.550773

🤔 48 attempts
📜 1 sessions

    @        [     0] &-teken                
    @+199620 [199620] lijk                   q0  ? ␅
    @+199620 [199620] lijk                   q1  ? after
    @+199620 [199620] lijk                   q2  ? ␅
    @+199620 [199620] lijk                   q3  ? after
    @+199620 [199620] lijk                   q4  ? ␅
    @+199620 [199620] lijk                   q5  ? after
    @+299493 [299493] schroot                q6  ? ␅
    @+299493 [299493] schroot                q7  ? after
    @+324075 [324075] sub                    q10 ? ␅
    @+324075 [324075] sub                    q11 ? after
    @+330258 [330258] televisie              q14 ? ␅
    @+330258 [330258] televisie              q15 ? after
    @+330945 [330945] tennist                q20 ? ␅
    @+330945 [330945] tennist                q21 ? after
    @+330991 [330991] tent                   q26 ? ␅
    @+330991 [330991] tent                   q27 ? after
    @+331035 [331035] tentoon                q28 ? ␅
    @+331035 [331035] tentoon                q29 ? after
    @+331052 [331052] tentoonstelling        q30 ? ␅
    @+331052 [331052] tentoonstelling        q31 ? after
    @+331072 [331072] tentoonstellingsruimte q32 ? ␅
    @+331072 [331072] tentoonstellingsruimte q33 ? after
    @+331086 [331086] tenue                  q34 ? ␅
    @+331086 [331086] tenue                  q35 ? after
    @+331092 [331092] tenuitvoerleggingen    q36 ? ␅
    @+331092 [331092] tenuitvoerleggingen    q37 ? after
    @+331094 [331094] tenzij                 q46 ? ␅
    @+331094 [331094] tenzij                 q47 ? it
    @+331094 [331094] tenzij                 done. it
    @+331095 [331095] tepel                  q45 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1254 🥳 24 ⏱️ 0:00:27.223852

🤔 24 attempts
📜 1 sessions

    @        [     0] aa       
    @+1      [     1] aah      
    @+2      [     2] aahed    
    @+3      [     3] aahing   
    @+98135  [ 98135] mac      q0  ? ␅
    @+98135  [ 98135] mac      q1  ? after
    @+98135  [ 98135] mac      q2  ? ␅
    @+98135  [ 98135] mac      q3  ? after
    @+147295 [147295] rho      q4  ? ␅
    @+147295 [147295] rho      q5  ? after
    @+153433 [153433] seas     q10 ? ␅
    @+153433 [153433] seas     q11 ? after
    @+156502 [156502] shiver   q12 ? ␅
    @+156502 [156502] shiver   q13 ? after
    @+157258 [157258] sib      q16 ? ␅
    @+157258 [157258] sib      q17 ? after
    @+157577 [157577] sign     q18 ? ␅
    @+157577 [157577] sign     q19 ? after
    @+157687 [157687] silent   q22 ? ␅
    @+157687 [157687] silent   q23 ? it
    @+157687 [157687] silent   done. it
    @+157805 [157805] siluroid q20 ? ␅
    @+157805 [157805] siluroid q21 ? before
    @+158033 [158033] single   q14 ? ␅
    @+158033 [158033] single   q15 ? before
    @+159576 [159576] slug     q8  ? ␅
    @+159576 [159576] slug     q9  ? before
    @+171893 [171893] tag      q6  ? ␅
    @+171893 [171893] tag      q7  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1680 🥳 6 ⏱️ 0:01:41.550005

📜 2 sessions
💰 score: 6

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:EFFED n n n n n remain:5680
    ⬜⬜⬜⬜⬜ tried:MAMBA n n n n n remain:1945
    ⬜⬜⬜⬜⬜ tried:ORZOS n n n n n remain:253
    ⬜⬜⬜⬜⬜ tried:PLUNK n n n n n remain:26
    🟨⬜🟨⬜⬜ tried:TWIXT m n m n n remain:4
    🟩🟨🟨⬜⬜ tried:ICTIC Y m m n n remain:1

    Undos used: 4

      1 words remaining
    x 6 unused letters
    = 6 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1823 🥳 16 ⏱️ 0:02:37.233593

📜 1 sessions
💰 score: 10000

    5/6
    AISLE ⬜⬜🟨🟨⬜
    LOTUS 🟨⬜⬜🟨🟨
    FLUSH ⬜🟩🟩🟩🟩
    BLIPS ⬜🟩⬜🟨🟨
    PLUSH 🟩🟩🟩🟩🟩
    3/6
    PLUSH ⬜🟩🟩⬜⬜
    FLUKE 🟩🟩🟩⬜⬜
    FLUID 🟩🟩🟩🟩🟩
    4/6
    FLUID ⬜⬜⬜⬜⬜
    ONSET ⬜⬜⬜🟩🟨
    WATER ⬜⬜🟨🟩⬜
    TEPEE 🟩🟩🟩🟩🟩
    3/6
    TEPEE ⬜⬜🟨⬜🟩
    PARSE 🟩⬜⬜🟩🟩
    PULSE 🟩🟩🟩🟩🟩
    Final 1/2
    TROPE 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1800 🥳 score:23 ⏱️ 0:01:35.280954

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. RARER attempts:8 score:8
2. CHORE attempts:5 score:5
3. PLAID attempts:3 score:3
4. FLUSH attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1800 🥳 score:53 ⏱️ 0:02:17.879617

📜 1 sessions

Octordle Classic

1. MUSIC attempts:5 score:5
2. CLUNG attempts:7 score:7
3. PIQUE attempts:9 score:9
4. GROUP attempts:6 score:6
5. BILGE attempts:3 score:3
6. PLUCK attempts:8 score:8
7. FURRY attempts:11 score:11
8. BLEND attempts:4 score:4

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1780 🥳 score:48 ⏱️ 0:03:48.424369

📜 1 sessions

Sedecordle Classic sedecordle.com

1. PICKY attempts:6 score:0
2. SAUCY attempts:12 score:6
3. SLINK attempts:9 score:0
4. SAVOR attempts:17 score:9
5. LEGAL attempts:4 score:0
6. THING attempts:10 score:4
7. LEAVE attempts:18 score:1
8. SULLY attempts:11 score:8
9. JOINT attempts:8 score:0
10. LATTE attempts:19 score:8
11. FORCE attempts:13 score:1
12. FELON attempts:15 score:3
13. SPIRE attempts:14 score:1
14. CANON attempts:16 score:4
15. BONGO attempts:21 score:2
16. DECAY attempts:7 score:1

# [squareword.org](squareword.org) 🧩 #1793 🥳 7 ⏱️ 0:02:03.230906

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟨 🟩 🟨 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S T R I P
    A R E N A
    M I T T S
    B A R E S
    A D O R E

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1730 🥳 254 ⏱️ 0:33:10.510963

🤔 255 attempts
📜 1 sessions
🫧 12 chat sessions
⁉️ 64 chat prompts
🤖 64 gemma4:12b replies
🥵   4 😎  17 🥶 230 🧊   3

      $1 #255 tube            100.00°C 🥳 1000‰ ~252 used:0  [251]  source:gemma4
      $2 #253 pipe             49.82°C 🥵  989‰   ~1 used:0  [0]    source:gemma4
      $3 #231 valve            46.45°C 🥵  973‰   ~4 used:11 [3]    source:gemma4
      $4  #75 capillary        43.16°C 🥵  935‰  ~18 used:52 [17]   source:gemma4
      $5  #80 membrane         42.77°C 🥵  924‰  ~12 used:43 [11]   source:gemma4
      $6 #195 laminar          41.52°C 😎  898‰  ~19 used:9  [18]   source:gemma4
      $7 #180 hydrostatic      38.94°C 😎  790‰  ~13 used:5  [12]   source:gemma4
      $8 #252 faucet           37.80°C 😎  729‰   ~2 used:0  [1]    source:gemma4
      $9  #72 fluid            37.36°C 😎  697‰  ~21 used:12 [20]   source:gemma4
     $10  #98 semipermeable    37.32°C 😎  696‰  ~14 used:5  [13]   source:gemma4
     $11 #179 hydraulic        36.96°C 😎  670‰  ~15 used:5  [14]   source:gemma4
     $12  #19 oxygen           35.75°C 😎  563‰  ~20 used:9  [19]   source:gemma4
     $23 #183 reticulum        31.34°C 🥶        ~26 used:0  [25]   source:gemma4
    $253  #77 exchange         -0.89°C 🧊       ~253 used:0  [252]  source:gemma4
