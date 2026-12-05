# Elemental Brawler: class diagram

```mermaid
classDiagram
  direction TB
  class GameManager {
    -vector~shared_ptr~FighterBall~~ fighters
    -vector~Projectile~ projectiles
    -vector~Projectile~ pendingProjectiles
    -GameState state
    -string resultText
    -int nextFighterId
    -spawnFighters()
    -addFighter(fighter)
    -updateWeapons(deltaTime)
    -updateProjectiles(deltaTime)
    -resolveFighterCollisions()
    -resolveProjectileHits()
    -removeDeadEntities()
    -checkGameOver()
    -drawGameOver()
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
    +Color color
    +update(deltaTime)*
    +draw()*
    +isAlive() bool
  }
  class FighterBall {
    +float health
    +float baseSpeed
    +Element currentElement
    +int id
    +unique_ptr~Weapon~ weapon
    +StatusEffects effects
    +float burnDamagePerSecond$
    +float chillSlowFactor$
    +update(deltaTime)
    +draw()
    +isAlive() bool
    +updateWeapon(deltaTime, ctx)
    +applyDamage(amount)
    +applyHit(Hit)
    +isBurning() bool
    +isChilled() bool
    +slowFactor() float
    -tickEffects(deltaTime)
  }
  class Projectile {
    -Hit hit
    -int ownerId
    -float lifetime
    -bool alive
    +update(deltaTime)
    +draw()
    +isAlive() bool
    +kill()
    +getHit() Hit
    +getOwnerId() int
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
    -float cooldown$
    -float projectileSpeed$
    -float projectileRadius$
    -float damage$
    -float burnSeconds$
    -float lifetime$
    -float timer
    -Vector2 aimDir
    +update(owner, deltaTime, ctx)
    +draw(owner)
  }
  class IceAxe {
    -float spinSpeed$
    -float handleLength$
    -float headRadius$
    -float damage$
    -float chillSeconds$
    -float hitCooldown$
    -float angle
    -float cooldownTimer
    -headPosition(owner) Vector2
    +update(owner, deltaTime, ctx)
    +draw(owner)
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

## How to read it

- `+` public, `-` private. Underlined (`$`) = static constexpr constant. `*` = pure virtual.

- Solid line, hollow triangle: inheritance (FighterBall and Projectile are Entities).
- Dashed line, hollow triangle: implements an interface (FireStaff and IceAxe implement Weapon, Strategy pattern).
- Filled diamond: composition, the owner owns the part (unique_ptr weapon, projectiles stored by value).
- Hollow diamond: shared ownership (fighters held by shared_ptr).
- Dashed arrow: uses or creates.
