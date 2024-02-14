# Sumario

- [Importar Pacote](../Importar-Pacote)

- Funções
  - [trait.use()](../trait.use())
  - [trait.instanceOf()](../trait.instanceOf())

- Modificadores de Acesso
  - [Privado](../Modificadores-de-Acesso-Privado)

- [Problema de Detecção de Tipagem](../Problema-de-Detecção-de-Tipagem)

# Introdução

`Lara-Trais` é uma pacote **NPM** para usar o conceito de trait no **JS/TS**, baseado🍁 em [PHP Traits](https://www.php.net/manual/pt_BR/language.oop5.traits.php), no pacote tem muita mais funcionalidades que isso você pode imaginar 🔥🔥🔥🔥.

## Resumo Rápido

**Traits** nada mas é quando temos uma class base e queremos injetar as funcionalidade de outra class nela.

``` php
trait ActionsTrait {
   public function showName($name)
   {
      return "Hello $name";
   }
}

class Base {
   use ActionsTrait;
}
```

Nesse Exemplo a class `Base` esta fazendo uso os métodos de `ActionsTraits`, bem simples né?, agora vemos ver como seria com a biblioteca `lara-traits`.

``` typescript
class ActionsTrait {
   showName(name: string) {
      return `Hello ${name}`;
   }
}

class Base {
   constructor() {
      trait.use(this, [ActionsTrait]);
   }
}
```

Agora o que foi feito em **PHP** foi feito em **Typescript**.

## Conclusão

Nesse pacote além de pode herdar de método também é possível herdar de propriedade entre outras funcionalidades que esta documentada.  