# Complete Flowchart: The Detective Game

## Main Game Flow

```mermaid
flowchart TD
    Start([START GAME]) --> Init[Initialize Variables<br/>player_energy = 10<br/>case_solved = false<br/>current_location = office]
    Init --> ShowIntro[show_intro<br/>Display Story & Instructions]
    ShowIntro --> GameLoop{Game Loop<br/>player_energy > 0<br/>AND<br/>!case_solved?}

    GameLoop -->|Yes| ShowLoc[show_location<br/>Display Current Location]
    ShowLoc --> ShowEnergy[Display Energy Level]
    ShowEnergy --> GetInput[Get Player Input<br/>move/search/talk/accuse]
    GetInput --> HandleInput[handle_input<br/>Process Command]

    HandleInput --> CheckCmd{What Command?}

    CheckCmd -->|move| HandleMove[handle_move]
    CheckCmd -->|search| HandleSearch[handle_search]
    CheckCmd -->|talk| HandleTalk[handle_talk]
    CheckCmd -->|accuse| HandleAccuse[handle_accuse]
    CheckCmd -->|invalid| InvalidMsg[Display Invalid Command Message]

    HandleMove --> GameLoop
    HandleSearch --> GameLoop
    HandleTalk --> GameLoop
    InvalidMsg --> GameLoop
    HandleAccuse --> GameLoop

    GameLoop -->|No| CheckWin{case_solved?}
    CheckWin -->|Yes| WinMsg[Display: Case Solved!<br/>Well done, detective!]
    CheckWin -->|No| LoseMsg[Display: Energy depleted<br/>or case lost.<br/>GAME OVER]

    WinMsg --> End([END GAME])
    LoseMsg --> End
```

## handle_move() Flow

```mermaid
flowchart TD
    MoveStart([handle_move]) --> DecEnergy1[player_energy--]
    DecEnergy1 --> CheckLoc{current_location?}

    CheckLoc -->|office| AskHall1[Ask: Go to hall?]
    AskHall1 --> GetChoice1[Get User Input]
    GetChoice1 --> IsHall1{Input == hall?}
    IsHall1 -->|Yes| SetHall1[current_location = hall]
    IsHall1 -->|No| CantGo1[Display: You can't go there]

    CheckLoc -->|hall| AskMulti[Ask: Go to office,<br/>kitchen, or living room?]
    AskMulti --> GetChoice2[Get User Input]
    GetChoice2 --> WhichRoom{Which Room?}
    WhichRoom -->|office| SetOffice[current_location = office]
    WhichRoom -->|kitchen| SetKitchen[current_location = kitchen]
    WhichRoom -->|living room| SetLiving[current_location = living room]
    WhichRoom -->|other| CantGo2[Display: You can't go there]

    CheckLoc -->|kitchen OR<br/>living room| AskHall2[Ask: Go to hall?]
    AskHall2 --> GetChoice3[Get User Input]
    GetChoice3 --> IsHall2{Input == hall?}
    IsHall2 -->|Yes| SetHall2[current_location = hall]
    IsHall2 -->|No| CantGo3[Display: You can't go there]

    SetHall1 --> MoveEnd([Return])
    CantGo1 --> MoveEnd
    SetOffice --> MoveEnd
    SetKitchen --> MoveEnd
    SetLiving --> MoveEnd
    CantGo2 --> MoveEnd
    SetHall2 --> MoveEnd
    CantGo3 --> MoveEnd
```

## handle_search() Flow

```mermaid
flowchart TD
    SearchStart([handle_search]) --> DecEnergy2[player_energy--]
    DecEnergy2 --> CheckSearchLoc{current_location?}

    CheckSearchLoc -->|office| SearchOffice[Search Office]
    SearchOffice --> FoundLetter{found_torn_letter?}
    FoundLetter -->|No| FindLetter[Display: Found Torn Letter<br/>Set found_torn_letter = true]
    FoundLetter -->|Yes| CheckSafe{found_empty_safe?}
    CheckSafe -->|No| FindSafe[Display: Safe is empty<br/>Set found_empty_safe = true]
    CheckSafe -->|Yes| NoClues1[Display: No new clues]

    CheckSearchLoc -->|kitchen| SearchKitchen[Search Kitchen]
    SearchKitchen --> HasCash{found_cash_bag?}
    HasCash -->|Yes| AlreadyFound[Display: Already found cash]
    HasCash -->|No| RandomCheck{Random 50/50<br/>rand % 2 == 1?}
    RandomCheck -->|Yes| FindCash[Display: Found Bag of Cash!<br/>KEY CLUE!<br/>Set found_cash_bag = true]
    RandomCheck -->|No| FindNothing[Display: Found nothing]

    CheckSearchLoc -->|other| NoClues2[Display: Nothing interesting]

    FindLetter --> SearchEnd([Return])
    FindSafe --> SearchEnd
    NoClues1 --> SearchEnd
    AlreadyFound --> SearchEnd
    FindCash --> SearchEnd
    FindNothing --> SearchEnd
    NoClues2 --> SearchEnd
```

## handle_talk() Flow

```mermaid
flowchart TD
    TalkStart([handle_talk]) --> DecEnergy3[player_energy--]
    DecEnergy3 --> CheckTalkLoc{current_location?}

    CheckTalkLoc -->|kitchen| TalkCook[Talk to Cook]
    TalkCook --> HasLetter{found_torn_letter?}
    HasLetter -->|Yes| ShowLetter[Show Torn Letter<br/>Cook yells:<br/>I don't know that!<br/>Get out!]
    HasLetter -->|No| CookLies[Cook: I was cooking<br/>all day! I saw nothing!]

    CheckTalkLoc -->|living room| TalkWife[Talk to Wife]
    TalkWife --> WifeInfo[Wife: I heard husband<br/>arguing with Cook<br/>about money!]

    CheckTalkLoc -->|other| NoOne[Display: No one<br/>here to talk to]

    ShowLetter --> TalkEnd([Return])
    CookLies --> TalkEnd
    WifeInfo --> TalkEnd
    NoOne --> TalkEnd
```

## handle_accuse() Flow

```mermaid
flowchart TD
    AccuseStart([handle_accuse]) --> DecEnergy4[player_energy--]
    DecEnergy4 --> DisplayAccuse[Display: FINAL ACCUSATION]
    DisplayAccuse --> AskWho[Ask: Who is the killer?<br/>cook or wife?]
    AskWho --> GetSuspect[Get User Input]
    GetSuspect --> CheckSuspect{Input == CULPRIT<br/>cook?}

    CheckSuspect -->|Yes| RightPerson[Accused: COOK<br/>CORRECT!]
    RightPerson --> HasProof{found_cash_bag?}
    HasProof -->|Yes| SolvedCase[Display: You have PROOF!<br/>Case Solved!<br/>Set case_solved = true]
    HasProof -->|No| NoProof[Display: No PROOF!<br/>You lose!<br/>Set player_energy = 0]

    CheckSuspect -->|No| WrongPerson[Accused: WRONG Person]
    WrongPerson --> Innocent[Display: They are innocent!<br/>Killer got away!<br/>Set player_energy = 0]

    SolvedCase --> AccuseEnd([Return])
    NoProof --> AccuseEnd
    Innocent --> AccuseEnd
```

## Location Map

```mermaid
flowchart LR
    Office[OFFICE<br/>📋 Torn Letter<br/>💰 Empty Safe<br/>Start Location]
    Hall[HALL<br/>Central Hub]
    Kitchen[KITCHEN<br/>👨‍🍳 Cook<br/>💵 Bag of Cash<br/>50% random]
    Living[LIVING ROOM<br/>👩 Wife<br/>Provides Info]

    Office <-->|move| Hall
    Hall <-->|move| Kitchen
    Hall <-->|move| Living

    style Office fill:#ffcccc
    style Kitchen fill:#ffffcc
    style Living fill:#ccffcc
    style Hall fill:#ccccff
```

## Game State Variables

```mermaid
flowchart TD
    Variables[GAME VARIABLES]

    Variables --> Energy[player_energy = 10<br/>Decreases with each action]
    Variables --> Solved[case_solved = false<br/>Set to true when won]
    Variables --> Location[current_location = office<br/>Changes with move]

    Variables --> Clues[CLUES BOOLEAN FLAGS]
    Clues --> Letter[found_torn_letter = false<br/>Found in office]
    Clues --> Safe[found_empty_safe = false<br/>Found in office]
    Clues --> Cash[found_cash_bag = false<br/>Found in kitchen 50%<br/>REQUIRED TO WIN!]

    Variables --> Truth[GAME TRUTH]
    Truth --> Culprit[CULPRIT = cook]
    Truth --> KeyClue[KEY_CLUE = Bag of Cash]

    style Cash fill:#ff6666
    style Culprit fill:#ff6666
```

## Winning Strategy Flow

```mermaid
flowchart TD
    Strategy([Winning Strategy]) --> Step1[1. START in Office]
    Step1 --> Step2[2. SEARCH Office<br/>Find Torn Letter]
    Step2 --> Step3[3. MOVE to Hall]
    Step3 --> Step4[4. MOVE to Living Room]
    Step4 --> Step5[5. TALK to Wife<br/>Learn about Cook argument]
    Step5 --> Step6[6. MOVE to Hall]
    Step6 --> Step7[7. MOVE to Kitchen]
    Step7 --> Step8[8. SEARCH Kitchen<br/>Keep trying until you find<br/>Bag of Cash 50% chance]
    Step8 --> Step9[9. ACCUSE Cook]
    Step9 --> Win[✓ WIN: Have proof<br/>case_solved = true]

    style Win fill:#66ff66
```

## Losing Conditions

```mermaid
flowchart TD
    Lose([Ways to Lose])

    Lose --> Condition1[Energy Depletes<br/>player_energy = 0<br/>Before solving case]
    Lose --> Condition2[Accuse Wrong Person<br/>Accuse wife instead of cook]
    Lose --> Condition3[No Proof<br/>Accuse cook but<br/>found_cash_bag = false]

    Condition1 --> GameOver[GAME OVER]
    Condition2 --> GameOver
    Condition3 --> GameOver

    style GameOver fill:#ff6666
```

## Energy Cost Breakdown

| Action | Energy Cost | Notes |
|--------|-------------|-------|
| **move** | -1 | Changes location |
| **search** | -1 | Finds clues |
| **talk** | -1 | Gets information |
| **accuse** | -1 | Final decision |
| **invalid command** | 0 | No energy cost |

**Starting Energy:** 10
**Minimum Moves to Win:** 7-8 actions (depending on luck finding cash)

## Complete Game Decision Tree

```mermaid
flowchart TD
    Start([START<br/>Energy: 10]) --> Office1[Office]

    Office1 --> O1{Action?}
    O1 -->|search| FindLetter[Find Letter<br/>Energy: 9]
    O1 -->|move hall| Hall1[Hall<br/>Energy: 9]

    FindLetter --> O2[Office]
    O2 -->|move hall| Hall2[Hall<br/>Energy: 8]

    Hall2 --> H1{Go Where?}
    H1 -->|living room| Living1[Living Room<br/>Energy: 7]
    H1 -->|kitchen| Kitchen1[Kitchen<br/>Energy: 7]

    Living1 -->|talk| WifeClue[Wife Info<br/>Energy: 6]
    WifeClue -->|move hall| Hall3[Hall<br/>Energy: 5]

    Hall3 -->|move kitchen| Kitchen2[Kitchen<br/>Energy: 4]
    Kitchen2 -->|search| CashCheck{Find Cash?}

    CashCheck -->|Yes 50%| FoundCash[Found Bag!<br/>Energy: 3]
    CashCheck -->|No 50%| NoLuck[Nothing<br/>Energy: 3]

    NoLuck -->|search again| CashCheck2{Find Cash?}
    CashCheck2 -->|Yes| FoundCash2[Found Bag!<br/>Energy: 2]
    CashCheck2 -->|No| KeepTrying[Energy: 2<br/>Keep Searching]

    FoundCash -->|accuse cook| Win1[WIN!<br/>Energy: 2]
    FoundCash2 -->|accuse cook| Win2[WIN!<br/>Energy: 1]

    Kitchen1 -->|search| DirectCash{Find Cash?}
    DirectCash -->|Yes| QuickWin[Found Bag!<br/>Energy: 6]
    QuickWin -->|accuse cook| FastWin[WIN!<br/>Energy: 5]

    style Win1 fill:#66ff66
    style Win2 fill:#66ff66
    style FastWin fill:#66ff66
```

