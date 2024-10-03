# 📂 Nomenclatura de pastas e arquivos

Deve ser aplicado o padrão `kebab-case` para nomeação. Esse é o padrão recomendado devido às diferenças de interpretação e leitura em diferentes sistemas operacionais.

Exemplo:
```
└── app/
    ├── first-page/
    │   ├── example-file.tsx
    │   └── page.tsx
    └── second-page/
        ├── example-file.tsx
        └── page.tsx
```

# 🛠️ Componentes

## Estrutura básica

Deve-se seguir o _pattern_ **_Compound Components_**. Este padrão reduz significativamente as importações necessárias, bastando apenas importar o componente central, deixando os arquivos mais limpos.

Exemplo de criação e exportação:
```js
// card.tsx

function CardRoot(props) {
  return <article {...props} />
}

function CardTitle(props) {
  return <h3 {...props} />
}

function CardDescription(props) {
  return <p {...props} />
}

export const Card = {
  Root: CardRoot,
  Title: CardTitle,
  Description: CardDescription
}
```

Exemplo de implementação:
```js
import { Card } from '@/components/ui/card'

<Card.Root>
  <Card.Title>Title here</Card.Title>
  <Card.Description>Description here</Card.Title>
</Card.Root>
```

## Componentes de UI (modulares e granulares)

Componentes reutilizáveis em mais de uma tela e que não estão atrelados a responsabilidades ou funções específicas, como: `button`, `input`, `label`, `select`, `alert`, etc. Devem ser salvos na pasta `/src/components/ui`.

Exemplo:
```
└── src/
    └── components/
        └── ui/
            └── button.tsx
```

## Componentes funcionais

Componentes reutilizáveis que possuem comportamentos ou funções definidas, como: `theme-toogle`, `page-header`, `page-footer`, `search-form`, etc. Devem ser salvos na pasta `/src/components`. Se necessário, pode ser criada uma pasta.

_Uma boa prática é incluir instruções para implementar este componente._

Exemplo de estrutura:
```
└── src/
    └── components/
        ├── ui/
        ├── page-header/
        │   ├── index.tsx
        │   ├── page-header.tsx
        │   ├── page-title.tsx
        │   └── page-description.tsx
        └── search-form.tsx
```

Exemplo de exportação de componente com mais arquivos:
```js
// index.tsx

import { PageHeader } from './page-header'
import { PageTitle } from './page-title'
import { PageDescription } from './page-description'

export const PageHeader = {
  Wrapper: PageHeader
  Title: PageTitle
   Description: PageDescription
}

/* USAGE

  <PageHeader.Wrapper>
    <PageHeader.Title/>
    <PageHeader.Description/>
  </PageHeader.Wrapper>

*/
```