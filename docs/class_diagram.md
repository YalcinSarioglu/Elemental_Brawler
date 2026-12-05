# Elemental Brawler: class diagram

```mermaid
classDiagram
  direction TB
  class GameManager {
    -vector~shared_ptr~FighterBall~~ fighters
    -vector~Projectile~ projectiles
    -vector~Projectile~ pendingProjectiles
    -GameState state
    +init()
    +run()
    +update(deltaTime)
    +draw()
  }
  class GameState {
    <<enumeration>>
    Playing
    GameOver
  }
  class Entity {
    <<abstract>>
    +Vector2 position
    +Vector2 velocity
    +float radius
    +update(deltaTime)*
    +draw()*
    +isAlive() bool
  }
  class FighterBall {
    +float health
    +Element currentElement
    +int id
    +unique_ptr~Weapon~ weapon
    +StatusEffects effects
    +applyHit(Hit)
    +applyDamage(amount)
    +slowFactor() float
    -tickEffects(deltaTime)
  }
  class Projectile {
    -Hit hit
    -int ownerId
    -float lifetime
    -bool alive
    +kill()
  }
  class Element {
    <<enumeration>>
    FIRE
    ICE
    EARTH
    WIND
    NEUTRAL
  }
  class StatusEffects {
    <<struct>>
    +float burnTimer
    +float chillTimer
  }
  class Hit {
    <<struct>>
    +float damage
    +float burnSeconds
    +float chillSeconds
  }
  class Weapon {
    <<interface>>
    +update(owner, deltaTime, ctx)*
    +draw(owner)*
  }
  class WeaponContext {
    <<struct>>
    +fighters
    +spawnQueue
  }
  class FireStaff {
    -float timer
    -Vector2 aimDir
  }
  class IceAxe {
    -float angle
    -float cooldownTimer
  }
  Entity <|-- FighterBall
  Entity <|-- Projectile
  Weapon <|.. FireStaff
  Weapon <|.. IceAxe
  GameManager o-- "*" FighterBall : shared_ptr
  GameManager *-- "*" Projectile : by value
  GameManager --> GameState
  FighterBall *-- "0..1" Weapon : unique_ptr
  FighterBall *-- StatusEffects
  FighterBall --> Element
  Projectile *-- Hit
  Weapon ..> WeaponContext : uses
  WeaponContext --> FighterBall : sees
  FireStaff ..> Projectile : spawns
  IceAxe ..> Hit : creates
  FighterBall ..> Hit : applyHit
```

