# Style Guide

## 1. Cores

As cores são centralizadas em `tokens.json` e disponibilizadas como variáveis CSS em `styles/_tokens.css`.

A estrutura utiliza três grupos: cores globais do sistema, cores da marca e paletas específicas dos projetos apresentados no portfólio.

### 1.1. Cores globais

| Token | Valor | Aplicação |
|---|---|---|
| `system-text-black` | `#2f3640` | Textos principais e elementos escuros |
| `system-background-medium` | `#ecf0f7` | Fundos de seções e navegação |
| `system-background-pure` | `#ffffff` | Fundo principal e superfícies claras |
| `brand-blue` | `#1e70e5` | Ações, links, estados ativos e destaques |
| `brand-orange` | `#fd990d` | Cor de marca disponível para composições |
| `system-componentes-blue` | `#b4ccef` | Bordas, divisores e elementos secundários |
| `system-componentes-gray` | `#d1d8e1` | Estados de hover e elementos de interface |

### 1.2. Paletas específicas dos cases

Cada projeto possui uma identidade cromática própria, preservada para evitar conflitos entre a identidade visual do portfólio e a identidade dos produtos apresentados.

**Yampi**

| Token | Valor |
|---|---|
| `yampi-purple-dark` | `#522fad` |
| `yampi-purple-pure` | `#6e46d8` |
| `yampi-purple-high` | `#7748f1` |
| `yampi-purple-light` | `#ddd0ff` |
| `yampi-pink-pure` | `#fc50af` |

**Atlas**

| Token | Valor |
|---|---|
| `atlas-purple-pure` | `#7a2bde` |
| `atlas-purple-light` | `#eee1ff` |
| `atlas-coral-pure` | `#e25352` |

**Mercado Pago**

| Token | Valor |
|---|---|
| `mercado-pago-yellow-pure` | `#ffe700` |
| `mercado-pago-blue-light` | `#50b4e9` |
| `mercado-pago-blue-dark` | `#28316b` |

As paletas específicas devem permanecer isoladas dos tokens globais. Alterações nas cores de um case não devem modificar a identidade visual dos demais projetos.

### 1.3. Regras de utilização

- Utilizar variáveis CSS em vez de repetir valores hexadecimais nos componentes.
- Priorizar tokens globais para elementos compartilhados entre páginas.
- Utilizar tokens específicos quando o componente pertencer à identidade visual de um case.
- Não criar novas cores sem verificar primeiro se existe um token equivalente.
- Preservar contraste e legibilidade entre texto, fundo e elementos interativos.
- Manter os estados de interação consistentes com as cores de sistema.

---

## 2. Tipografia

O sistema utiliza duas famílias tipográficas, com responsabilidades distintas.

| Aplicação | Família | Fallback |
|---|---|---|
| Títulos e headings | Krona One | Arial, sans-serif |
| Textos e interface | Red Hat Display | system-ui e fallbacks nativos |

### 2.1. Hierarquia tipográfica

**Krona One**
- Utilizada em títulos principais, headings e chamadas de destaque.
- Aplicada aos elementos `h1`, `h2` e `h3`.
- Também utilizada em títulos editoriais do banner e do footer.

**Red Hat Display**
- Utilizada em parágrafos, descrições, navegação, botões, metadados e demais elementos de interface.
- Pesos disponíveis na importação global: 400 e 700.
- Componentes podem utilizar pesos intermediários ou semibold quando suportados pela fonte importada.

### 2.2. Tokens tipográficos

| Token | Valor |
|---|---|
| `--case-title-size` | 40px |
| `--case-lead-size` | 20px |
| `--case-pill-size` | 16px |
| `--pill-font-size` | 16px |
| `--pill-font-size-mobile` | 14px |
| `--pill-font-weight` | 700 |
| `--pill-line-height` | 1.2 |
| `--pill-letter-spacing` | 0.16px |

### 2.3. Regras de aplicação

- Títulos devem utilizar Krona One e textos corridos devem utilizar Red Hat Display.
- A hierarquia deve ser mantida entre as páginas, evitando diferenças tipográficas sem justificativa visual.
- Títulos devem permitir quebra de linha quando necessário, sem causar overflow horizontal.
- Tamanhos responsivos devem ser definidos com media queries ou `clamp()`, conforme o componente.
- Não utilizar alturas fixas para acomodar textos de comprimentos diferentes.
- Preservar a legibilidade dos textos em diferentes idiomas, considerando que traduções podem ocupar mais espaço.

---

## 3. Espaçamento

O sistema utiliza uma escala primitiva constante, definida em `tokens.json` e convertida em variáveis CSS no arquivo `styles/_tokens.css`.

### 3.1. Escala primitiva

| Token | Valor |
|---|---|
| `--space-0` | 0px |
| `--space-4` | 4px |
| `--space-8` | 8px |
| `--space-16` | 16px |
| `--space-24` | 24px |
| `--space-32` | 32px |
| `--space-40` | 40px |
| `--space-48` | 48px |
| `--space-50` | 50px |
| `--space-75` | 75px |
| `--space-80` | 80px |
| `--space-100` | 100px |
| `--space-150` | 150px |
| `--space-200` | 200px |

A escala primitiva não deve ser modificada para acomodar necessidades específicas de uma resolução. A adaptação responsiva deve acontecer exclusivamente nos tokens semânticos.

### 3.2. Tokens semânticos

Os tokens semânticos representam a intenção do espaçamento e são definidos em `styles/spacing.css`.

| Token | Desktop | Tablet (até 1000px) | Celular (até 700px) |
|---|---:|---:|---:|
| `--spacing-inline` | 24px | 24px | 20px |
| `--spacing-text` | 40px | 40px | 40px |
| `--spacing-elements` | 24px | 24px | 24px |
| `--spacing-section` | 150px | 96px | 64px |
| `--spacing-case` | 100px | 64px | 48px |
| `--spacing-grid` | 48px | 32px | 24px |
| `--spacing-menu-banner` | 75px | 75px | 48px |
| `--spacing-footer` | 48px | 48px | 32px |

Outros tokens de compatibilidade:

- `--spacing-banner-cases`
- `--spacing-between-cases`
- `--spacing-between-projects`
- `--spacing-projects-header`
- `--spacing-section-desktop`
- `--spacing-section-mobile`

Esses aliases preservam compatibilidade com estilos existentes e não devem ser utilizados como substitutos dos tokens semânticos principais em novos componentes.

### 3.3. Responsabilidade do espaçamento

A definição de espaçamento segue uma divisão clara:

- **Seções:** controlam o padding vertical e a distância entre grandes blocos de conteúdo.
- **Containers:** controlam a largura máxima e o padding horizontal.
- **Componentes:** controlam exclusivamente seus espaços internos.
- **Grids e layouts:** utilizam `gap` para organizar a distância entre elementos.

Não duplicar espaçamentos em diferentes níveis da hierarquia.

Evitar:
- Alturas fixas para conteúdo textual.
- Margens negativas para corrigir espaçamentos.
- Uso de `100vw` para escapar de containers.
- Aplicação simultânea de padding no container e na seção sem necessidade.

---

## 4. Layout e containers

As regras de layout são centralizadas em `styles/layout.css`, `styles/home-layout.css` e `styles/case-layout.css`.

### 4.1. Containers globais

O container compartilhado utiliza:

- Largura: 100%.
- Largura máxima: 1200px (`--layout-max-width`).
- Margens horizontais automáticas.
- Padding lateral controlado por `--spacing-inline`.

### 4.2. Frames da Home

As principais seções da Home utilizam frames de até 1440px, definidos em `home-layout.css`.

As áreas contempladas incluem:
- Banner.
- Cases.
- Como trabalho.
- Projetos.

Os containers devem permanecer centralizados e respeitar o padding horizontal definido para cada breakpoint.

### 4.3. Layout dos cases

As páginas de case utilizam um contrato compartilhado:

- `.case-page`: estrutura principal da página.
- `.case-section`: bloco de conteúdo.
- `.case-section__content`: container interno da seção.

O conteúdo deve respeitar a largura e o espaçamento definidos pelo layout compartilhado.

Seções com fundo colorido devem ocupar toda a largura necessária, enquanto o container interno controla a largura e o alinhamento do conteúdo.

Exceções específicas de cada case devem ser implementadas por classes próprias, sem alterar o comportamento global dos demais projetos.

---

## 5. Responsividade

A implementação utiliza breakpoints definidos em `styles/_tokens.css`:

| Token | Valor |
|---|---:|
| `--bp-wide` | 1200px |
| `--bp-desktop` | 1000px |
| `--bp-tablet` | 700px |
| `--bp-mobile` | 420px |

As principais adaptações globais acontecem em:

- Até 1000px: reorganização dos layouts, redução de espaçamentos e adaptação de grids.
- Até 700px: redução das margens laterais, espaçamentos entre seções e reorganização de componentes.
- Até 420px: breakpoint adicional disponível para ajustes específicos.

Existem também regras locais de 1200px, 1400px e outros limites em componentes específicos. Portanto, os breakpoints globais não devem ser tratados como uma restrição que impede exceções justificadas.

### 5.1. Regras gerais

- Evitar rolagem horizontal.
- Preservar hierarquia visual e ordem de leitura.
- Adaptar grids e colunas para uma única coluna quando necessário.
- Permitir que textos e componentes cresçam naturalmente.
- Garantir que imagens respeitem a proporção e a largura disponível.
- Não reduzir elementos de forma desproporcional para acomodar conteúdo.
- Preservar a usabilidade em dispositivos com interação por toque.

---

## 6. Animações e movimento

As regras de animação devem permanecer separadas das regras de layout.

Arquivos de referência:
- `styles/motion.css`
- `scripts/site-motion.js`
- `components/motion.html`

### 6.1. Princípios

- Priorizar animações de `transform`, `opacity` e cores.
- Evitar animar propriedades estruturais como `height`, `width`, `margin`, `padding`, `gap` e `display`.
- Não permitir que animações alterem as dimensões ou provoquem deslocamentos inesperados no layout.
- Utilizar elementos internos distintos quando duas animações precisarem controlar `transform`.
- Reservar dimensões para elementos decorativos posicionados de forma absoluta.

### 6.2. Estados e interações

- Hover e foco devem preservar as dimensões originais dos componentes.
- Animações de entrada devem complementar a hierarquia de conteúdo, sem impedir sua leitura.
- Elementos interativos devem manter feedback visual consistente.
- Efeitos decorativos não devem comprometer navegação ou acessibilidade.

### 6.3. Acessibilidade e movimento reduzido

O sistema deve respeitar `prefers-reduced-motion: reduce`.

Quando movimento reduzido estiver habilitado:

- Desativar ou simplificar animações não essenciais.
- Manter o conteúdo visível, independentemente da execução de JavaScript.
- Desativar o cursor decorativo.
- Remover transições que não sejam necessárias para compreensão ou interação.

Em dispositivos com interação por toque, o cursor personalizado deve permanecer oculto.

A experiência principal deve continuar funcional sem JavaScript. Scripts devem atuar como melhoria progressiva, e não como dependência para acessar o conteúdo.

---

## 7. Regras globais de consistência e qualidade

1. Utilizar tokens centralizados para cores, tipografia e espaçamento.
2. Evitar valores visuais duplicados quando já existe um token correspondente.
3. Manter as responsabilidades de layout, componentes e movimento separadas.
4. Preservar a identidade visual de cada case sem interferir nos componentes compartilhados.
5. Priorizar layouts fluidos e conteúdo com altura natural.
6. Garantir consistência visual entre idiomas e resoluções.
7. Evitar correções locais que comprometam a reutilização dos componentes.
8. Garantir acessibilidade de navegação por teclado, estados de foco e movimento reduzido.
9. Manter o conteúdo e a navegação funcionais mesmo quando JavaScript estiver desativado.

## 8. Arquivos de referência

| Arquivo | Responsabilidade |
|---|---|
| `tokens.json` | Fonte dos tokens primitivos |
| `styles/_tokens.css` | Variáveis CSS globais |
| `styles/spacing.css` | Tokens semânticos e adaptações responsivas |
| `styles/style.css` | Entrada dos estilos compartilhados |
| `styles/layout.css` | Containers e organização global |
| `styles/home-layout.css` | Frames e layout da Home |
| `styles/case-layout.css` | Estrutura compartilhada dos cases |
| `styles/motion.css` | Regras de animação |
| `scripts/site-motion.js` | Comportamentos de movimento e cursor |

**Princípio central:** o Style Guide deve garantir consistência sem limitar a flexibilidade necessária para representar diferentes conteúdos, projetos e contextos de navegação.