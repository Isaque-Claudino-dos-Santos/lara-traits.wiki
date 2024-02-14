O método `instanceOf` verifica se o objeto alvo esta sendo implentado por alguma class usada como trait.

```typescript
import trait from 'lara-traits'

class Vector2 {
  public x: number = 0
  public y: number = 0
}

class Events {
  onCLick(): void { ... }
}

class Rect {
  public width: number = 0
  public height: number = 0

  constructor() {
    trait.use(this, [Vector2])
  }
}

const rect = new Rect()

console.log(trait.instanceOf(rect, Vector2))
console.log(trait.instanceOf(rect, Events))
```

CONSOLE.LOG OUTPUT

```typescript
TRUE
FALSE
```