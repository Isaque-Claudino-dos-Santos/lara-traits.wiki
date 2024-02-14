Caso queira definir uma propriedade ou método como `private`, basta usar o prefixo _underscore(\_)_, isso faz com que o propriedade ou método não seja mesclado no uso do método `use()`.

```typescript
  import trait from 'lara-traits'

  class Events  {
    _events: EventType[] = ['click', 'over', 'outover']

    constructor() {
      this._bootEvents()
    }

    _bootEvents() {}

    onClick() { ... }
    onUpdate() { ... }
    onRender() { ... }
  }

  class Player {
    constructor() {
      trait.use(this, [Events])
    }
  }
```

No exemplo a cima a class `Player` está mesclando de `Events`, nessa class temos `_events` e `_bootEvents()`, que é usado internamente na class `Events` definido essa propriedade e método como inutilizavel em `Player` ou dentro de `onClick()`, `onUpdate()` e `onRender()` ou até outros métodos publicos.

> **Métodos Privado** -> pode conter métodos e propriedades publico e privado.

> **Métodos Publico** -> pode conter apenata métodos e propriedade publico.

> **Propriedades** -> pode ter _swap_ entre valor privado e publico
