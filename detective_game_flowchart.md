# Detective Game - Complete Flowchart

## Main Game Flow

```mermaid
flowchart TD
    Start([START GAME]) --> Init[Initialize Variables<br/>player_energy = 10<br/>case_solved = false<br/>current_location = office]
    Init --> ShowIntro[Show Introduction Story]
    ShowIntro --> GameLoop{Game Loop<br/>player_energy > 0<br/>AND<br/>!case_solved?}
    
    GameLoop -->|Yes| ShowLoc[Show Current Location]
    ShowLoc --> ShowEnergy[Display Energy Level]
    ShowEnergy --> GetInput[Get Player Input:<br/>move/search/talk/accuse]
    GetInput --> HandleInput{Handle Input}
    
    HandleInput -->|move| HandleMove[Handle Move Function]
    HandleInput -->|search| HandleSearch[Handle Search Function]
    HandleInput -->|talk| HandleTalk[Handle Talk Function]
    HandleInput -->|accuse| HandleAccuse[Handle Accuse Function]
    HandleInput -->|invalid| InvalidCmd[Display Invalid Command]
    
    HandleMove --> Separator1[Print Separator Line]
    HandleSearch --> Separator1
    HandleTalk --> Separator1
    HandleAccuse --> Separator1
    InvalidCmd --> Separator1
    
    Separator1 --> GameLoop
    
    GameLoop -->|No| CheckWin{case_solved<br/>== true?}
    CheckWin -->|Yes| WinMsg[Display: Case Solved!<br/>Well done, detective!]
    CheckWin -->|No| LoseMsg[Display: Energy depleted<br/>or case lost.<br/>GAME OVER]
    
    WinMsg --> End([END GAME])
    LoseMsg --> End
```

## Handle Move Function Flow

```mermaid
flowchart TD
    MoveStart([Handle Move]) --> DecEnergy1[player_energy--]
    DecEnergy1 --> CheckLoc{current_location?}
    
    CheckLoc -->|office| AskHall[Ask: Go to 'hall'?]
    AskHall --> GetChoice1[Get User Input]
    GetChoice1 --> IsHall{input == 'hall'?}
    IsHall -->|Yes| SetHall[current_location = hall]
    IsHall -->|No| CantGo1[Display: You can't go there]
    
    CheckLoc -->|hall| AskMulti[Ask: Go to 'office',<br/>'kitchen', or 'living room'?]
    AskMulti --> GetChoice2[Get User Input]
    GetChoice2 --> WhichRoom{Which room?}
    WhichRoom -->|office| SetOffice[current_location = office]
    WhichRoom -->|kitchen| SetKitchen[current_location = kitchen]
    WhichRoom -->|living room| SetLiving[current_location = living room]
    WhichRoom -->|invalid| CantGo2[Display: You can't go there]
    
    CheckLoc -->|kitchen OR<br/>living room| AskHall2[Ask: Go to 'hall'?]
    AskHall2 --> GetChoice3[Get User Input]
    GetChoice3 --> IsHall2{input == 'hall'?}
    IsHall2 -->|Yes| SetHall2[current_location = hall]
    IsHall2 -->|No| CantGo3[Display: You can't go there]
    
    SetHall --> MoveEnd([Return])
    CantGo1 --> MoveEnd
    SetOffice --> MoveEnd
    SetKitchen --> MoveEnd
    SetLiving --> MoveEnd
    CantGo2 --> MoveEnd
    SetHall2 --> MoveEnd
    CantGo3 --> MoveEnd
```

## Handle Search Function Flow

```mermaid
flowchart TD
    SearchStart([Handle Search]) --> DecEnergy2[player_energy--]
    DecEnergy2 --> CheckLoc2{current_location?}
    
    CheckLoc2 -->|office| SearchOffice[Search the Office]
    SearchOffice --> FoundLetter{found_torn_letter?}
    FoundLetter -->|No| FindLetter[Display: Found 'Torn Letter'<br/>Message: '...you owe me my money...']
    FindLetter --> SetLetter[found_torn_letter = true]
    
    FoundLetter -->|Yes| FoundSafe{found_empty_safe?}
    FoundSafe -->|No| FindSafe[Display: Safe is empty!]
    FindSafe --> SetSafe[found_empty_safe = true]
    
    FoundSafe -->|Yes| NoClues1[Display: No new clues]
    
    CheckLoc2 -->|kitchen| SearchKitchen[Search the Kitchen]
    SearchKitchen --> AlreadyFound{found_cash_bag?}
    AlreadyFound -->|Yes| AlreadyMsg[Display: Already found cash]
    
    AlreadyFound -->|No| Random{Random 50/50<br/>rand % 2 == 0?}
    Random -->|Yes| FindCash[Display: Found 'Bag of Cash'<br/>hidden under floor!<br/>This is the main clue!]
    FindCash --> SetCash[found_cash_bag = true]
    Random -->|No| NothingFound[Display: Found nothing...]
    
    CheckLoc2 -->|other| NoClues2[Display: Nothing interesting<br/>in this room]
    
    SetLetter --> SearchEnd([Return])
    SetSafe --> SearchEnd
    NoClues1 --> SearchEnd
    AlreadyMsg --> SearchEnd
    SetCash --> SearchEnd
    NothingFound --> SearchEnd
    NoClues2 --> SearchEnd
```

## Handle Talk Function Flow

```mermaid
flowchart TD
    TalkStart([Handle Talk]) --> DecEnergy3[player_energy--]
    DecEnergy3 --> CheckLoc3{current_location?}
    
    CheckLoc3 -->|kitchen| TalkCook[Talk to the Cook]
    TalkCook --> HasLetter{found_torn_letter?}
    HasLetter -->|Yes| ShowLetter[Show him the 'Torn Letter']
    ShowLetter --> CookYells[Cook yells:<br/>'I don't know what that is!<br/>Get out!']
    
    HasLetter -->|No| CookLies[Cook: 'I was cooking all day!<br/>I saw nothing!']
    
    CheckLoc3 -->|living room| TalkWife[Talk to the Wife]
    TalkWife --> WifeInfo1[Wife: 'I heard my husband<br/>arguing with the Cook today.']
    WifeInfo1 --> WifeInfo2[Wife: 'The Cook was very loud<br/>and angry about money!']
    
    CheckLoc3 -->|other| NoOne[Display: No one here to talk to]
    
    CookYells --> TalkEnd([Return])
    CookLies --> TalkEnd
    WifeInfo2 --> TalkEnd
    NoOne --> TalkEnd
```

## Handle Accuse Function Flow

```mermaid
flowchart TD
    AccuseStart([Handle Accuse]) --> DecEnergy4[player_energy--]
    DecEnergy4 --> ShowAccuse[Display: FINAL ACCUSATION]
    ShowAccuse --> AskWho[Ask: Who is the killer?<br/>'cook' or 'wife'?]
    AskWho --> GetWho[Get User Input]
    GetWho --> CheckCulprit{input == CULPRIT<br/>cook?}
    
    CheckCulprit -->|Yes| CorrectPerson[Display: You accused the cook.<br/>You are correct!]
    CorrectPerson --> HasProof{found_cash_bag<br/>== true?}
    
    HasProof -->|Yes| WinCase[Display: You found the<br/>stolen 'Bag of Cash' as proof!<br/>Congratulations!]
    WinCase --> SetSolved[case_solved = true]
    
    HasProof -->|No| NoProof[Display: You have NO PROOF.<br/>You needed to find<br/>the stolen cash first!<br/>GAME OVER]
    NoProof --> EndGame1[player_energy = 0]
    
    CheckCulprit -->|No| WrongPerson[Display: You accused {who}.<br/>They are innocent!<br/>The real killer got away.<br/>GAME OVER]
    WrongPerson --> EndGame2[player_energy = 0]
    
    SetSolved --> AccuseEnd([Return])
    EndGame1 --> AccuseEnd
    EndGame2 --> AccuseEnd
```

## Game State Variables

```mermaid
graph LR
    subgraph Global Variables
        A[player_energy = 10]
        B[case_solved = false]
        C[current_location = office]
        D[found_torn_letter = false]
        E[found_empty_safe = false]
        F[found_cash_bag = false]
    end
    
    subgraph Constants
        G[CULPRIT = cook]
        H[KEY_CLUE = Bag of Cash]
    end
```

## Location Map

```mermaid
graph TD
    Office[Office<br/>Start Location<br/>Clues: Torn Letter, Empty Safe]
    Hall[Hall<br/>Central Hub]
    Kitchen[Kitchen<br/>NPC: Cook<br/>Clue: Bag of Cash 50%]
    Living[Living Room<br/>NPC: Wife<br/>Info: Cook argument]
    
    Office <-->|move| Hall
    Hall <-->|move| Kitchen
    Hall <-->|move| Living
```

## Win Conditions

```mermaid
flowchart TD
    Win[WIN CONDITION] --> Cond1[Accuse the correct person: COOK]
    Cond1 --> Cond2[Have the proof: found_cash_bag = true]
    Cond2 --> Cond3[Set case_solved = true]
    
    Lose[LOSE CONDITIONS] --> L1[Accuse wrong person: WIFE]
    Lose --> L2[Accuse COOK without proof<br/>found_cash_bag = false]
    Lose --> L3[Run out of energy<br/>player_energy <= 0]
```

## Energy Cost Table

| Action | Energy Cost |
|--------|-------------|
| Move   | -1          |
| Search | -1          |
| Talk   | -1          |
| Accuse | -1          |
| Invalid Command | 0 |

## Optimal Solution Path

```mermaid
flowchart LR
    Start([Start in Office]) --> S1[Search Office<br/>Find Torn Letter<br/>Energy: 9]
    S1 --> M1[Move to Hall<br/>Energy: 8]
    M1 --> M2[Move to Living Room<br/>Energy: 7]
    M2 --> T1[Talk to Wife<br/>Learn about Cook<br/>Energy: 6]
    T1 --> M3[Move to Hall<br/>Energy: 5]
    M3 --> M4[Move to Kitchen<br/>Energy: 4]
    M4 --> S2[Search Kitchen<br/>Find Bag of Cash 50%<br/>Energy: 3]
    S2 --> Check{Found Cash?}
    Check -->|No| S3[Search Again<br/>Energy: 2]
    Check -->|Yes| A1[Accuse Cook<br/>Energy: 2]
    S3 --> A1
    A1 --> Win([WIN!])
```
