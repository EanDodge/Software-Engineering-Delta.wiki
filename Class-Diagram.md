#Class Diagram
```mermaid
classDiagram
    class Player {
        +x: int
        +y: int
        +speed: int
        +size: int
        +turningSpeed: double
        +angle: double
        +timer: int
        +currency: int
        +hit: bool
        +playerImage: image
        +runTestsPlayer() void
        -testConstructor() void
        -testMovePlayer() void
        -testCheckCollision() void
        -testCheckCollisionEnemies() void
        +Player(x: int, y: int) void
        +drawPlayer() void
        +movePlayer() void
        +checkCollision(gameObject) void
        +checkCollisionEnemies(enemies[]: Enemy) void
        +checkCollisionIsland(islands[]: GameObject) void
        +updateCoinCount() void
        +buyUpgrade(cost: int) bool
    }

    class GameObject {
        +x: int
        +y: int
        +size: int
        +collision : bool
        +GameObject(x: int, y: int) void
        +drawObject(image islandImage) void
    }

    class Enemy {
        +x: int
        +y: int
        +speed: int
        +size: int
        +collision: bool
        +health: int
        +currencyValue: int
        +drawEnemy() void
        +moveEnemy(Player player) void
        +checkCollisionProjectiles(Projectile projectiles []) void
    }

    class Projectile {
        +Projectile(x: int, y: int) Void
    }

    Player <-- GameObject : Player uses GameObject Class in checkCollision
    Player <-- Enemy : Player uses Enemy Objects in checkCollisionEnemies()
    Player --> Projectile : Projectile() uses Players x,y, and angle
