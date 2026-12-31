# 2027-01-01

- 🔗 spaceword.org 🧩 2026-12-31 🏁 score 2172 ranked 23.2% 60/259 ⏱️ 0:56:47.319291
- 🔗 wordgrid 🧩 #944 🟪 rarity:0.23 ⏱️ 0:03:20.663561
- 🔗 alfagok.diginaut.net 🧩 #790 🥳 34 ⏱️ 0:00:50.591746
- 🔗 alphaguess.com 🧩 #1257 🥳 36 ⏱️ 0:00:56.159934
- 🔗 dontwordle.com 🧩 #1683 🥳 6 ⏱️ 0:02:00.563019
- 🔗 dictionary.com hurdle 🧩 #1826 🥳 17 ⏱️ 0:02:56.802346
- 🔗 Quordle Classic 🧩 #1803 🥳 score:24 ⏱️ 0:02:37.524776
- 🔗 Octordle Classic 🧩 #1803 🥳 score:57 ⏱️ 0:02:35.231478
- 🔗 Sedecordle Classic 🧩 #1783 🥳 score:44 ⏱️ 0:02:40.662648
- 🔗 squareword.org 🧩 #1796 🥳 8 ⏱️ 0:02:21.910415
- 🔗 cemantle.certitudes.org 🧩 #1733 🥳 70 ⏱️ 0:00:35.647333
- 🔗 cemantix.certitudes.org 🧩 #1766 🥳 71 ⏱️ 0:00:32.063318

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












# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 2026-12-28 🤔 rarity:nan ⏱️ 0:04:29.306026

📜 1 sessions
🌌 🌌 🌌
🌌 🦄 🌌
🌌 🌌 🦄




# [spaceword.org](spaceword.org) 🧩 2026-12-31 🏁 score 2172 ranked 23.2% 60/259 ⏱️ 0:56:47.319291

📜 4 sessions
- tiles: 21/21
- score: 2172 bonus: +72
- rank: 60/259

      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ J _ _ K R A I _   
      _ _ E _ F _ A G _ _   
      _ _ E Q U A T E _ _   
      _ _ R I D G E D _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   
      _ _ _ _ _ _ _ _ _ _   

# [wordgrid](https://wordgrid.clevergoat.com/) 🧩 #944 🟪 rarity:0.23 ⏱️ 0:03:20.663561

📜 2 sessions
🌌 🦄 🌌
🌌 🌌 🦄
🌌 🦄 🦄
Rarity: 0.23 🟪


# [alfagok.diginaut.net](alfagok.diginaut.net) 🧩 #790 🥳 34 ⏱️ 0:00:50.591746

🤔 34 attempts
📜 1 sessions

    @        [     0] &-teken 
    @+99671  [ 99671] ex      q4  ? ␅
    @+99671  [ 99671] ex      q5  ? after
    @+149357 [149357] huis    q6  ? ␅
    @+149357 [149357] huis    q7  ? after
    @+174457 [174457] kind    q8  ? ␅
    @+174457 [174457] kind    q9  ? after
    @+180649 [180649] koel    q12 ? ␅
    @+180649 [180649] koel    q13 ? after
    @+183779 [183779] kor     q14 ? ␅
    @+183779 [183779] kor     q15 ? after
    @+184448 [184448] kosten  q18 ? ␅
    @+184448 [184448] kosten  q19 ? after
    @+184671 [184671] koster  q22 ? ␅
    @+184671 [184671] koster  q23 ? after
    @+184779 [184779] kot     q24 ? ␅
    @+184779 [184779] kot     q25 ? after
    @+184827 [184827] kotter  q26 ? ␅
    @+184827 [184827] kotter  q27 ? after
    @+184843 [184843] kou     q30 ? ␅
    @+184843 [184843] kou     q31 ? after
    @+184846 [184846] koud    q32 ? ␅
    @+184846 [184846] koud    q33 ? it
    @+184846 [184846] koud    done. it
    @+184857 [184857] koude   q28 ? ␅
    @+184857 [184857] koude   q29 ? before
    @+184900 [184900] kouds   q20 ? ␅
    @+184900 [184900] kouds   q21 ? before
    @+185357 [185357] kracht  q16 ? ␅
    @+185357 [185357] kracht  q17 ? before
    @+187037 [187037] kronen  q11 ? before

# [alphaguess.com](alphaguess.com) 🧩 #1257 🥳 36 ⏱️ 0:00:56.159934

🤔 36 attempts
📜 1 sessions

    @       [    0] aa        
    @+49063 [49063] disturb   q2  ? ␅
    @+49063 [49063] disturb   q3  ? after
    @+73593 [73593] guide     q4  ? ␅
    @+73593 [73593] guide     q5  ? after
    @+85486 [85486] ins       q6  ? ␅
    @+85486 [85486] ins       q7  ? after
    @+91799 [91799] knock     q8  ? ␅
    @+91799 [91799] knock     q9  ? after
    @+91858 [91858] know      q24 ? ␅
    @+91858 [91858] know      q25 ? after
    @+91862 [91862] knowing   q30 ? ␅
    @+91862 [91862] knowing   q31 ? after
    @+91870 [91870] knowledge q32 ? ␅
    @+91870 [91870] knowledge q33 ? after
    @+91874 [91874] known     q34 ? ␅
    @+91874 [91874] known     q35 ? it
    @+91874 [91874] known     done. it
    @+91878 [91878] knubbiest q28 ? ␅
    @+91878 [91878] knubbiest q29 ? before
    @+91898 [91898] knur      q26 ? ␅
    @+91898 [91898] knur      q27 ? before
    @+91951 [91951] kolbassi  q22 ? ␅
    @+91951 [91951] kolbassi  q23 ? before
    @+92102 [92102] kreplech  q18 ? ␅
    @+92102 [92102] kreplech  q19 ? before
    @+92405 [92405] lac       q14 ? ␅
    @+92405 [92405] lac       q15 ? before
    @+93248 [93248] lar       q12 ? ␅
    @+93248 [93248] lar       q13 ? before
    @+94960 [94960] liberal   q11 ? before

# [dontwordle.com](dontwordle.com) 🧩 #1683 🥳 6 ⏱️ 0:02:00.563019

📜 1 sessions
💰 score: 5

SURVIVED
> Hooray! I didn't Wordle today! I didn't even use a hint!

    ⬜⬜⬜⬜⬜ tried:PHPHT n n n n n remain:7300
    ⬜⬜⬜⬜⬜ tried:WALLA n n n n n remain:2735
    ⬜⬜⬜⬜⬜ tried:JOCKO n n n n n remain:1086
    ⬜⬜⬜⬜⬜ tried:FIZZY n n n n n remain:361
    🟨⬜⬜⬜⬜ tried:ENDED m n n n n remain:31
    ⬜🟨⬜⬜🟩 tried:BERMS n m n n Y remain:1

    Undos used: 3

      1 words remaining
    x 5 unused letters
    = 5 total score

# [dictionary.com hurdle](https://play.dictionary.com/games/todays-hurdle) 🧩 #1826 🥳 17 ⏱️ 0:02:56.802346

📜 1 sessions
💰 score: 9900

    3/6
    SNARE ⬜⬜⬜⬜🟩
    BOULE ⬜🟩🟩🟩🟩
    JOULE 🟩🟩🟩🟩🟩
    5/6
    JOULE ⬜🟨⬜⬜⬜
    BISON ⬜⬜🟨🟨⬜
    SHORT 🟩⬜🟩⬜⬜
    SMOCK 🟩⬜🟩🟨⬜
    SCOFF 🟩🟩🟩🟩🟩
    3/6
    SCOFF ⬜🟨⬜⬜⬜
    TRACE ⬜⬜🟨🟨🟩
    CABLE 🟩🟩🟩🟩🟩
    4/6
    CABLE ⬜🟨⬜⬜⬜
    ARSON 🟨⬜🟨⬜⬜
    WHATS ⬜🟨🟩🟨🟨
    STASH 🟩🟩🟩🟩🟩
    Final 2/2
    SHINY 🟩🟩🟩⬜⬜
    SHIRK 🟩🟩🟩🟩🟩

# [Quordle Classic](https://www.merriam-webster.com/games/quordle/#/) 🧩 #1803 🥳 score:24 ⏱️ 0:02:37.524776

📜 2 sessions

Quordle Classic m-w.com/games/quordle/

1. VIPER attempts:9 score:9
2. MATEY attempts:5 score:5
3. SUSHI attempts:7 score:7
4. ROTOR attempts:3 score:3

# [Octordle Classic](https://www.merriam-webster.com/games/octordle/daily) 🧩 #1803 🥳 score:57 ⏱️ 0:02:35.231478

📜 1 sessions

Octordle Classic

1. SHAKE attempts:8 score:8
2. SCOUR attempts:5 score:5
3. BRAVE attempts:10 score:10
4. BOOZY attempts:9 score:9
5. FLUFF attempts:12 score:12
6. FIEND attempts:4 score:4
7. SLING attempts:3 score:3
8. AGREE attempts:6 score:6

# [Sedecordle Classic](https://www.sedecordle.com/?mode=daily) 🧩 #1783 🥳 score:44 ⏱️ 0:02:40.662648

📜 1 sessions

Sedecordle Classic sedecordle.com

1. SPEND attempts:8 score:0
2. HOWDY attempts:18 score:8
3. APPLE attempts:9 score:0
4. GRAIN attempts:12 score:9
5. LANKY attempts:3 score:0
6. SIEVE attempts:17 score:3
7. ZONAL attempts:4 score:0
8. TEMPO attempts:13 score:4
9. BATHE attempts:6 score:0
10. SHINE attempts:7 score:6
11. DRAWN attempts:16 score:1
12. BEZEL attempts:5 score:6
13. GASSY attempts:15 score:1
14. CIDER attempts:11 score:5
15. CHAMP attempts:10 score:1
16. GAWKY attempts:14 score:0

# [squareword.org](squareword.org) 🧩 #1796 🥳 8 ⏱️ 0:02:21.910415

📜 1 sessions

Guesses:

Score Heatmap:
    🟩 🟨 🟨 🟨 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟨 🟨 🟩 🟩
    🟩 🟩 🟩 🟩 🟩
    🟨 🟩 🟩 🟩 🟩
    🟩:<6 🟨:<11 🟧:<16 🟥:16+

Solution:
    S P R A T
    C R E D O
    R O V E R
    I N E P T
    P E L T S

# [cemantle.certitudes.org](cemantle.certitudes.org) 🧩 #1733 🥳 70 ⏱️ 0:00:35.647333

🤔 71 attempts
📜 1 sessions
🫧 3 chat sessions
⁉️ 8 chat prompts
🤖 8 glm-5.3-flash:cloud replies
🔥  1 🥵  6 😎 28 🥶 32 🧊  3

     $1 #71 bass         100.00°C 🥳 1000‰ ~68 used:0 [67]  source:glm
     $2 #27 guitar        58.48°C 🔥  991‰  ~1 used:7 [0]   source:glm
     $3 #36 mandolin      55.86°C 🥵  986‰  ~6 used:2 [5]   source:glm
     $4 #64 saxophone     51.54°C 🥵  953‰  ~2 used:0 [1]   source:glm
     $5  #4 harmonica     49.68°C 🥵  938‰  ~7 used:8 [6]   source:glm
     $6 #58 tremolo       49.30°C 🥵  932‰  ~3 used:0 [2]   source:glm
     $7 #30 banjo         48.96°C 🥵  930‰  ~4 used:0 [3]   source:glm
     $8 #42 acoustic      46.77°C 🥵  908‰  ~5 used:0 [4]   source:glm
     $9 #60 vibrato       43.58°C 😎  859‰  ~8 used:0 [7]   source:glm
    $10 #11 blues         43.20°C 😎  850‰  ~9 used:1 [8]   source:glm
    $11 #50 jig           42.89°C 😎  847‰ ~10 used:0 [9]   source:glm
    $12 #12 melody        42.76°C 😎  846‰ ~11 used:0 [10]  source:glm
    $37 #21 instrument    26.51°C 🥶       ~36 used:0 [35]  source:glm
    $69 #34 country       -0.47°C 🧊       ~69 used:0 [68]  source:glm

# [cemantix.certitudes.org](cemantix.certitudes.org) 🧩 #1766 🥳 71 ⏱️ 0:00:32.063318

🤔 72 attempts
📜 2 sessions
🫧 3 chat sessions
⁉️ 10 chat prompts
🤖 10 glm-5.3-flash:cloud replies
😱  1 🥵  2 😎  5 🥶 39 🧊 24

     $1 #72 défaillance        100.00°C 🥳 1000‰ ~48 used:0 [47]  source:glm
     $2 #68 dysfonctionnement   60.97°C 😱  999‰  ~1 used:2 [0]   source:glm
     $3 #60 perturbation        41.27°C 🥵  975‰  ~3 used:4 [2]   source:glm
     $4 #69 anomalie            40.51°C 🥵  969‰  ~2 used:0 [1]   source:glm
     $5 #65 dérangement         24.06°C 😎  423‰  ~4 used:0 [3]   source:glm
     $6 #30 électrique          23.28°C 😎  328‰  ~5 used:1 [4]   source:glm
     $7 #19 foudroiement        22.97°C 😎  267‰  ~8 used:2 [7]   source:glm
     $8 #45 parafoudre          22.50°C 😎  203‰  ~6 used:0 [5]   source:glm
     $9 #47 tension             21.59°C 😎   40‰  ~7 used:0 [6]   source:glm
    $10 #37 conducteur          20.88°C 🥶       ~12 used:0 [11]  source:glm
    $11 #46 prévision           19.69°C 🥶       ~13 used:0 [12]  source:glm
    $12 #58 électricité         18.54°C 🥶       ~14 used:0 [13]  source:glm
    $13 #70 bug                 17.56°C 🥶       ~15 used:0 [14]  source:glm
    $49 #33 atmosphère          -0.59°C 🧊       ~49 used:0 [48]  source:glm
