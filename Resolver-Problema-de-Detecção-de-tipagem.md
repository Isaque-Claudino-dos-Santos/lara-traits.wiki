Quando você estiver utilizando Typescript provavelmente repetindo os exemplos a cima, o compilador vai lançar um erro informando que certa propriedade ou método herdado não existe,
para solucionar este probloca pode ser utilizado da segunte forma.

```typescript
import trait from 'lara-traits'

class Vector2 {
  public x: number = 0
  public y: number = 0
}

class Transform {
    move(x: number,y: number): void { ... }
}

interface Rect extends Vector2, Transform {}
class Rect {
  public width: number = 0
  public height: number = 0

  constructor() {
    trait.use(this, [Vector2, Transform])
    this.move(10,30)
  }
}
```

No exemplo a cima o compilador do Typescript não lançara um erro, isso porque logo a cima da class `Rect` foi criada uma interface com o mesmo nome da class que estende as classes que serve com trait para `Rect`.

> Essa foi a solução que encontrei para o compilador do Typescript não lançar um erro, essa forma não foi como eu queria, mas no typescript não encontrei uma solução que injetasse os tipos por dentro de uma função passados no segundo parametro de `use`.