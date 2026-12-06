# 2026-12-07

- 🔗 spaceword.org 🧩 2026-12-06 🏁 score 2170 ranked 31.7% 80/252 ⏱️ 3:24:56.894831
- 🔗 wordgrid 🧩 #918 🟪 rarity:0.13 ⏱️ 0:04:45.004771
- 🔗 alfagok.diginaut.net 🧩 #765 🥳 38 ⏱️ 0:00:40.380415
- 🔗 alphaguess.com 🧩 #1232 🥳 26 ⏱️ 0:00:32.513747
- 🔗 dontwordle.com 🧩 #1658 🥳 6 ⏱️ 0:01:38.795373
- 🔗 dictionary.com hurdle 🧩 #1801 🥳 15 ⏱️ 0:07:18.822580
- 🔗 Quordle Classic 🧩 #1778 🥳 score:19 ⏱️ 0:30:08.450989
- 🔗 Octordle Classic 🧩 #1778 😦 score:71 ⏱️ 0:06:19.696348
- 🔗 Sedecordle Classic 🧩 #1758 🥳 score:46 ⏱️ 0:04:15.967804
- 🔗 squareword.org 🧩 #1771 🥳 7 ⏱️ 0:01:54.163366
- 🔗 cemantle.certitudes.org 🧩 #1708 🥳 59 ⏱️ 0:00:19.791782
- 🔗 cemantix.certitudes.org 🧩 #1741 🥳 65 ⏱️ 0:00:23.311341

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





# [spaceword.org](spaceword.org) 🧩 2026-12-06 🏁 score 2170 ranked 31.7% 80/252 ⏱️ 3:24:56.894831

📜 5 sessions
- tiles: 21/21
- score: 2170 bonus: +70
- rank: 80/252

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ Y _ S E Q U O I A   
      J E T E _ _ _ _ _ I   
      _ R A C K I N G _ L   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #918 🟪 rarity:0.13 ⏱️ 0:04:45.004771

📜 2 sessions
🦄 🌌 🌌
🦄 🌌 🦄
🌌 🦄 🦄
Rarity: 0.13 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #765 🥳 38 ⏱️ 0:00:40.380415

🤔 38 attempts
📜 1 sessions

    @        [     0] &-teken       
    @+199623 [199623] lijk          q0  ? ␅
    @+199623 [199623] lijk          q1  ? after
    @+199623 [199623] lijk          q2  ? ␅
    @+199623 [199623] lijk          q3  ? after
    @+199623 [199623] lijk          q4  ? ␅
    @+199623 [199623] lijk          q5  ? after
    @+199623 [199623] lijk          q6  ? ␅
    @+199623 [199623] lijk          q7  ? after
    @+199623 [199623] lijk          q8  ? ␅
    @+199623 [199623] lijk          q9  ? after
    @+299499 [299499] schroot       q10 ? ␅
    @+299499 [299499] schroot       q11 ? after
    @+349278 [349278] vakantie      q12 ? ␅
    @+349278 [349278] vakantie      q13 ? after
    @+374012 [374012] vrij          q14 ? ␅
    @+374012 [374012] vrij          q15 ? after
    @+380222 [380222] weer          q18 ? ␅
    @+380222 [380222] weer          q19 ? after
    @+383184 [383184] werk          q20 ? ␅
    @+383184 [383184] werk          q21 ? after
    @+384020 [384020] werkweigeraar q24 ? ␅
    @+384020 [384020] werkweigeraar q25 ? after
    @+384071 [384071] werp          q30 ? ␅
    @+384071 [384071] werp          q31 ? after
    @+384078 [384078] werpen        q36 ? ␅
    @+384078 [384078] werpen        q37 ? it
    @+384078 [384078] werpen        done. it
    @+384086 [384086] werpheuvel    q34 ? ␅
    @+384086 [384086] werpheuvel    q35 ? before
    @+384101 [384101] werpnetten    q33 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1232 🥳 26 ⏱️ 0:00:32.513747

🤔 26 attempts
📜 1 sessions

    @       [    0] aa         
    @+1     [    1] aah        
    @+2     [    2] aahed      
    @+3     [    3] aahing     
    @+6114  [ 6114] anis       q10 ? ␅
    @+6114  [ 6114] anis       q11 ? after
    @+7645  [ 7645] apiculus   q14 ? ␅
    @+7645  [ 7645] apiculus   q15 ? after
    @+8014  [ 8014] apple      q18 ? ␅
    @+8014  [ 8014] apple      q19 ? after
    @+8108  [ 8108] appreciate q22 ? ␅
    @+8108  [ 8108] appreciate q23 ? after
    @+8153  [ 8153] approach   q24 ? ␅
    @+8153  [ 8153] approach   q25 ? it
    @+8153  [ 8153] approach   done. it
    @+8205  [ 8205] apraxia    q20 ? ␅
    @+8205  [ 8205] apraxia    q21 ? before
    @+8395  [ 8395] arb        q16 ? ␅
    @+8395  [ 8395] arb        q17 ? before
    @+9175  [ 9175] art        q12 ? ␅
    @+9175  [ 9175] art        q13 ? before
    @+12254 [12254] bail       q8  ? ␅
    @+12254 [12254] bail       q9  ? before
    @+24522 [24522] carabin    q6  ? ␅
    @+24522 [24522] carabin    q7  ? before
    @+49063 [49063] disturb    q4  ? ␅
    @+49063 [49063] disturb    q5  ? before
    @+98136 [98136] mac        q0  ? ␅
    @+98136 [98136] mac        q1  ? after
    @+98136 [98136] mac        q2  ? ␅
    @+98136 [98136] mac        q3  ? before

# [dontwordle.com](dontwordle.com) 🧩 #1658 🥳 6 ⏱️ 0:01:38.795373

📜 1 sessions
💰 score: 5

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:PIPIT n n n n n remain:6049
    ⬜⬜⬜⬜⬜ tried:SONNY n n n n n remain:1049
    ⬜⬜⬜⬜⬜ tried:JUGUM n n n n n remain:473
    🟨⬜⬜⬜⬜ tried:ALACK m n n n n remain:65
    ⬜🟩⬜⬜🟨 tried:HEVEA n Y n n m remain:6
    🟨🟩⬜🟩⬜ tried:REWAX m Y n Y n remain:1

    Undos used: 4

      1 words remaining
    x 5 unused letters
    = 5 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1801 🥳 15 ⏱️ 0:07:18.822580

📜 1 sessions
💰 score: 10100

    4/6
    RHEAS ⬜⬜🟨⬜⬜
    OLDEN ⬜⬜🟨🟨⬜
    DEITY 🟨🟨🟩🟨⬜
    EDICT 🟩🟩🟩🟩🟩
    3/6
    EDICT ⬜⬜⬜⬜⬜
    OPALS ⬜🟨🟩⬜🟨
    GRASP 🟩🟩🟩🟩🟩
    4/6
    GRASP 🟨⬜⬜🟨⬜
    USING 🟨🟨⬜⬜🟨
    THUGS ⬜⬜🟨🟨🟩
    BOGUS 🟩🟩🟩🟩🟩
    3/6
    BOGUS 🟩🟩⬜⬜🟨
    BOAST 🟩🟩⬜🟨⬜
    BOSOM 🟩🟩🟩🟩🟩
    Final 1/2
    FLANK 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1778 🥳 score:19 ⏱️ 0:30:08.450989

📜 1 sessions

Quordle Classic m-w.com/games/quordle/

1. PATCH attempts:4 score:4
2. HEAVE attempts:5 score:5
3. EARLY attempts:3 score:3
4. BOWEL attempts:7 score:7

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1778 😦 score:71 ⏱️ 0:06:19.696348

📜 1 sessions

Octordle Classic

1. PAYER attempts:5 score:5
2. SPASM attempts:8 score:8
3. INBOX attempts:12 score:12
4. SHAWL attempts:9 score:9
5. SERUM attempts:6 score:6
6. HUMPH attempts:10 score:10
7. FI__Y -ABCDEGHJLMNOPRSTUWX attempts:13 score:-1
8. AUGUR attempts:7 score:7

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1758 🥳 score:46 ⏱️ 0:04:15.967804

📜 2 sessions

Sedecordle Classic sedecordle.com

1. FANNY attempts:18 score:1
2. AFFIX attempts:15 score:8
3. MELON attempts:5 score:0
4. APPLY attempts:13 score:5
5. ORGAN attempts:3 score:0
6. TRYST attempts:12 score:3
7. RETRO attempts:6 score:0
8. CABIN attempts:9 score:6
9. ABYSS attempts:8 score:0
10. SPIEL attempts:14 score:8
11. GUSTO attempts:10 score:1
12. CAMEO attempts:4 score:0
13. SNIFF attempts:16 score:1
14. MOVER attempts:19 score:6
15. BARON attempts:7 score:0
16. MOGUL attempts:11 score:7

# [squareword.org](squareword.org) 🧩 #1771 🥳 7 ⏱️ 0:01:54.163366

📜 1 sessions

Guesses:

Score Heatmap:
    🟨 🟨 🟨 🟩 🟨
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟨 🟩 🟨
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S M A S H
    P I N T O
    E N N U I
    L O O N S
    T R Y S T

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1708 🥳 59 ⏱️ 0:00:19.791782

🤔 60 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 10 chat prompts
🤖 10 glm-5.3-flash:cloud replies
🔥  1 🥵  6 😎 16 🥶 30 🧊  6

     $1 #60 marine        100.00°C 🥳 1000‰ ~54 used:0 [53]  source:glm
     $2 #33 cetacean       50.24°C 🔥  993‰  ~1 used:5 [0]   source:glm
     $3 #42 oceanic        48.71°C 🥵  985‰  ~2 used:0 [1]   source:glm
     $4 #48 whale          47.04°C 🥵  982‰  ~3 used:0 [2]   source:glm
     $5 #45 sea            45.17°C 🥵  972‰  ~4 used:0 [3]   source:glm
     $6 #36 dolphin        42.98°C 🥵  959‰  ~5 used:0 [4]   source:glm
     $7 #53 plankton       41.57°C 🥵  935‰  ~6 used:0 [5]   source:glm
     $8 #59 mammal         40.65°C 🥵  921‰  ~7 used:0 [6]   source:glm
     $9 #47 sonar          37.95°C 😎  883‰  ~8 used:0 [7]   source:glm
    $10 #52 mollusk        37.38°C 😎  864‰  ~9 used:0 [8]   source:glm
    $11 #43 porpoise       36.65°C 😎  850‰ ~10 used:0 [9]   source:glm
    $12 #58 zooplankton    36.19°C 😎  837‰ ~11 used:0 [10]  source:glm
    $25  #2 glacier        20.59°C 🥶       ~24 used:1 [23]  source:glm
    $55 #28 sled           -0.66°C 🧊       ~55 used:0 [54]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1741 🥳 65 ⏱️ 0:00:23.311341

🤔 66 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 8 chat prompts
🤖 8 glm-5.3-flash:cloud replies
🔥  1 🥵  4 😎 15 🥶 39 🧊  6

     $1 #66 aliment         100.00°C 🥳 1000‰ ~60 used:0 [59]  source:glm
     $2 #52 nutriment        50.23°C 🔥  991‰  ~1 used:1 [0]   source:glm
     $3 #60 lactose          44.61°C 🥵  969‰  ~2 used:0 [1]   source:glm
     $4 #39 probiotique      43.80°C 🥵  963‰  ~4 used:2 [3]   source:glm
     $5 #13 lait             41.91°C 🥵  940‰  ~5 used:4 [4]   source:glm
     $6 #48 lactobacille     39.99°C 🥵  916‰  ~3 used:0 [2]   source:glm
     $7 #63 présure          34.37°C 😎  786‰  ~6 used:0 [5]   source:glm
     $8 #45 digestion        34.31°C 😎  784‰  ~7 used:0 [6]   source:glm
     $9 #28 bactérie         33.62°C 😎  755‰  ~8 used:1 [7]   source:glm
    $10 #55 régurgitation    33.35°C 😎  743‰  ~9 used:0 [8]   source:glm
    $11 #29 biberon          31.81°C 😎  669‰ ~10 used:1 [9]   source:glm
    $12 #51 nourrisson       31.58°C 😎  655‰ ~11 used:0 [10]  source:glm
    $22  #6 fromage          24.09°C 🥶       ~21 used:4 [20]  source:glm
    $61  #7 horloge          -0.94°C 🧊       ~61 used:0 [60]  source:glm
