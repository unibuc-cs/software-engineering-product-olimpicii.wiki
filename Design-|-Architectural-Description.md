# Math Runner - Design & Architecture
## Overview
Math Runner is a fast-paced runner game where the player controls a leader of soldiers, dynamically increasing their army by passing through mathematical operation gates. Inspired by Top War ads, the goal is to make strategic choices to maximize your army's size and survive until the end.

The game features:

* Real-time deci sion-making to choose the best mathematical gates.
* Dynamic enemy encounters, requiring both strategic planning and reflexes.
* Shooting mechanics that allow players to destroy obstacles.
* Procedural platform generation, ensuring varied gameplay.
## UML diagram
```mermaid
classDiagram
    class EnemyBehaviour {
        +static GameObject player
        +float enemySpeed
        +float pullStrength
        -Rigidbody rb
        +Start()
        +Update()
        +EnemyMovement()
        +PullToPlayer()
        +MoveForward()
        -OnCollisionEnter(Collision collision)
    }

    class EnemyController {
        +float pullStrength
        +GameObject enemyPrefab
        +GameObject player
        -List<GameObject> enemies
        +Update()
        +SpawnEnemies(int count)
        -PullEnemiesToPlayer()
    }

    class CheckpointGate {
        +GateOption gateOption1
        +GateOption gateOption2
        +TextMeshPro option1Text
        +TextMeshPro option2Text
        +Start()
        +ConfigureGate(OperationType option1Op, int option1Val, OperationType option2Op, int option2Val)
        -UpdateGateLabels()
        +ConfigureGateWithLogic(int difficultyLevel)
        -GenerateValue(OperationType operation, int baseValue)
        -GetOperationText(OperationType operation, int value)
        -GetRandomOperation()
        -AreChoicesBalanced(OperationType op1, int val1, OperationType op2, int val2)
    }

    class GateOption {
        +OperationType operation
        +int value
        -OnTriggerEnter(Collider other)
    }

    class ShootableGate {
        +int health
        +GameObject destructionEffect
        +TextMeshPro healthText
        +Start()
        -TakeDamage(int damage)
        -UpdateHealthText()
        -DestroyGate()
        -OnTriggerEnter(Collider other)
    }

    class BulletController {
        +float speed
        -Rigidbody rb
        +Start()
        +Update()
        -OnTriggerEnter(Collider other)
        -OnCollisionEnter(Collision other)
    }

    class PlayerBehaviour {
        -static PlayerController playerController
        +Start()
        -OnCollisionEnter(Collision collision)
    }

    class PlayerController {
        +GameManager gameManager
        +float pullStrength
        +int bigToSmallSoldierRatio
        +GameObject soldierPrefab
        +GameObject bigSoldierPrefab
        -Rigidbody rb
        -List<GameObject> soldiers
        -List<GameObject> bigSoldiers
        +float moveSpeed
        +float forwardSpeed
        +float laneWidth
        +float playerMoveSpeed
        -int frameCounter
        -float targetXPosition
        +Start()
        +ResetGame()
        -UpdateScoreTable()
        +Update()
        -ClampPlayerPosition()
        -makeBigSoldiers()
        +SplitBigEnemy()
        -MoveLeft()
        -MoveRight()
        +ModifySoldiers(OperationType operation, int value)
        -SpawnSoldiers(int count)
        -SpawnBigSoldiers(int count)
        -PullSoldiersCloser()
        +RemoveSoldiers(int count)
    }

    class SoldierShoot {
        +GameObject bullet
        +Transform soldier
        +float timeBetweenShots
        -float timeSinceLastShot
        +Update()
    }

    EnemyController --* EnemyBehaviour
    EnemyController --* EnemyBehaviour
    PlayerController --* PlayerBehaviour
    PlayerController --* SoldierShoot
    PlayerController --* GateOption
    PlayerController --* CheckpointGate
    CheckpointGate --* GateOption
    ShootableGate --* BulletController
    PlayerBehaviour --* BulletController


```

## Math Runner - System Context Diagram

```mermaid
graph LR
  linkStyle default fill:#000000

  u["<div style='font-weight: bold; font-size: 18px; color: white'>User</div><div style='font-size: 14px; color: white'>[Person]</div>"]
  style u fill:#9b191f,stroke:#7b1b1e,color:#ffffff,shape:person

  ss["<div style='font-weight: bold; font-size: 18px; color: white'>Math Runner</div><div style='font-size: 14px; color: white'>[Software System]</div>"]
  style ss fill:#ba1e25,stroke:#7b1b1e,color:#ffffff

  u -->|<div style='color: #FFD700; font-weight: bold;'>Uses</div>| ss
```
##Container Diagram
```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Unity Game System - Containers"]
    style diagram fill:#000000,stroke:#000000

    1["<div style='font-weight: bold'>Player</div><div style='font-size: 70%; margin-top: 0px'>[Person]</div><div style='font-size: 80%; margin-top:10px'>A person who plays the game</div>"]
    style 1 fill:#6a2406,stroke:#401404,color:#ffffff

    subgraph 2 ["Unity Game System"]
      style 2 fill:#000000,stroke:#6a2406,color:#6a2406

      3("<div style='font-weight: bold'>Native Application</div><div style='font-size: 70%; margin-top: 0px'>[Container: Unity]</div><div style='font-size: 80%; margin-top:10px'>Allows the player to run the<br />game on their system</div>")
      style 3 fill:#6a2406,stroke:#401404,color:#ffffff
      4("<div style='font-weight: bold'>Game Application Elements</div><div style='font-size: 70%; margin-top: 0px'>[Container: Unity MonoBehaviour]</div><div style='font-size: 80%; margin-top:10px'>Handles game functionality<br />such as player movement,<br />enemies, gates, and scoring</div>")
      style 4 fill:#6a2406,stroke:#401404,color:#ffffff
      5("<div style='font-weight: bold'>Local Storage</div><div style='font-size: 70%; margin-top: 0px'>[Container: JSON Encrypted File]</div><div style='font-size: 80%; margin-top:10px'>Stores player data such as<br />position, health, score, and<br />game state</div>")
      style 5 fill:#6a2406,stroke:#401404,color:#ffffff
    end

    1-. "<div>Plays the game</div><div style='font-size: 70%'></div>" .->3
    3-. "<div>Sends input from the player<br />to</div><div style='font-size: 70%'></div>" .->4
    4-. "<div>Saves to and loads from</div><div style='font-size: 70%'></div>" .->5
  end
```
##Component diagram
```mermaid
graph TB
    subgraph Native_Application [Math Runner]
        direction TB
        player["Player<br>[Actor: Human]<br>Controls the character and interacts with the environment"]
        style Native_Application fill:#000000,stroke:#6a2406
        style player fill:#6a2406,stroke:#401404,color:#ffffff
    end

    subgraph Game_Components [Game Components]
        direction TB
        player_controller["Player Controller<br>[Component: Unity/C#]<br>Manages player movement, transformations, and interactions"]
        enemy_controller["Enemy Controller<br>[Component: Unity/C#]<br>Spawns and controls enemy behavior"]
        checkpoint_gate["Checkpoint Gate<br>[Component: Unity/C#]<br>Handles player choices and game progress"]
        shootable_gate["Shootable Gate<br>[Component: Unity/C#]<br>Gates that can be destroyed by bullets"]
        platform_manager["Platform Manager<br>[Component: Unity/C#]<br>Dynamically generates platforms and manages gates"]
        game_manager["Game Manager<br>[Component: Unity/C#]<br>Handles game state, pausing, and restarting"]
        score_manager["Score Manager<br>[Component: Unity/C#]<br>Manages and updates player scores"]
        bullet_movement["Bullet Movement<br>[Component: Unity/C#]<br>Controls bullet physics and interactions"]
        soldier_shoot["Soldier Shoot<br>[Component: Unity/C#]<br>Handles shooting mechanics for soldier units"]
        operation_type["Operation Type<br>[Component: Unity/C#]<br>Defines mathematical operations for gates"]

        style Game_Components fill:#000000,stroke:#6a2406
        style player_controller fill:#6a2406,stroke:#401404,color:#ffffff
        style enemy_controller fill:#6a2406,stroke:#401404,color:#ffffff
        style checkpoint_gate fill:#6a2406,stroke:#401404,color:#ffffff
        style shootable_gate fill:#6a2406,stroke:#401404,color:#ffffff
        style platform_manager fill:#6a2406,stroke:#401404,color:#ffffff
        style game_manager fill:#6a2406,stroke:#401404,color:#ffffff
        style score_manager fill:#6a2406,stroke:#401404,color:#ffffff
        style bullet_movement fill:#6a2406,stroke:#401404,color:#ffffff
        style soldier_shoot fill:#6a2406,stroke:#401404,color:#ffffff
        style operation_type fill:#6a2406,stroke:#401404,color:#ffffff
    end

    local_storage["Local Storage<br>[Container: JSON encrypted file]<br>Saves player progress and game data"]
    style local_storage fill:#6a2406,stroke:#401404,color:#ffffff

    %% Relationships
    player --> player_controller
    player_controller --> checkpoint_gate
    player_controller --> enemy_controller
    player_controller --> shootable_gate
    player_controller --> score_manager
    player_controller --> game_manager
    player_controller --> bullet_movement
    player_controller --> soldier_shoot
    platform_manager --> checkpoint_gate
    platform_manager --> shootable_gate
    platform_manager --> enemy_controller
    game_manager --> score_manager
    score_manager --> local_storage
    operation_type --> checkpoint_gate

```
##Overview diagram
![](https://github.com/unibuc-cs/software-engineering-product-olimpicii/blob/main/Images/diagrama%201.png)

