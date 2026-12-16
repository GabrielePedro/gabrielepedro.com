# Componentes

## 1. Arquitetura de componentes

O site utiliza templates HTML compartilhados para manter consistência entre as páginas e evitar a manutenção de cópias independentes de um mesmo componente.

Os templates ficam no diretório `components/`. O script `scripts/build-components.js` lê esses arquivos, processa os marcadores presentes nas páginas e substitui os trechos correspondentes pelo HTML expandido.

O processo é estático: os componentes são incorporados ao HTML durante o build, sem depender de carregamento assíncrono no navegador. Isso permite que o site funcione em diferentes ambientes, incluindo GitHub Pages, sem precisar de um servidor para montar os componentes em tempo de execução.

**Regra principal:** editar sempre o template original em `components/`, nunca a cópia expandida dentro das páginas HTML.

## 2. Inventário de componentes

| Componente | Template | Responsabilidade |
|---|---|---|
| Menu | `components/header.html` | Identidade, disponibilidade, navegação entre cases e seletor de idioma. |
| Botão | `components/contact-button.html` | Link reutilizável com texto e ícone de navegação. |
| Card de projeto | `components/case-card.html` | Apresentação de projetos na página inicial. |
| Outros projetos | `components/related-cases.html` | Estrutura da seção de projetos relacionados nas páginas de case. |
| Card de projeto relacionado | `components/related-case-card.html` | Apresentação individual de cada projeto relacionado. |
| Footer | `components/footer.html` | Chamada para contato, links e copyright. |
| Visualizador de imagens | `components/image-viewer.html` | Ampliação de imagens dos cases em um modal. |
| Cursor e movimento | `components/motion.html` | Estrutura do cursor personalizado e inicialização das animações. |

### 2.1 Menu — `header.html`

O menu é compartilhado entre as páginas e reúne três áreas:

- **Identidade:** logotipo e indicador de disponibilidade profissional.
- **Navegação:** links para os cases Mercado Pago, B3 e Atlas.
- **Idioma:** seletor entre português, inglês e espanhol.

O template utiliza HTML semântico, com `<header>`, `<nav>` e `<details>` para o seletor de idioma. O elemento `<details>` permite abrir e fechar as opções sem depender de JavaScript.

O script `scripts/header-nav.js` adiciona comportamentos complementares:
- Indicador animado que acompanha o item em hover ou foco.
- Retorno do indicador à página ativa.
- Fechamento do seletor de idioma ao clicar fora dele.
- Fechamento com a tecla Escape.

O JavaScript aprimora a interação, mas não é responsável por construir o menu.

**Responsividade:**
- Desktop: marca, navegação e idioma organizados na mesma estrutura.
- Até 1200px: navegação e seletor passam a ocupar uma segunda linha.
- Até 700px: marca centralizada, seletor compacto no canto superior e navegação abaixo.

### 2.2 Botão — `contact-button.html`

O botão é um componente reutilizável para links de contato e chamadas para ação.

Sua estrutura possui:
- Um elemento `<a>` como único elemento interativo.
- Um texto configurável.
- Um ícone SVG decorativo, com `aria-hidden="true"`.

Os dados são definidos no marcador do componente:

`href`: destino do link.

`label`: texto apresentado.

`external`: indica se o link deve abrir em nova aba.

Quando `external` é verdadeiro, o build adiciona `target="_blank"` e `rel="noopener noreferrer"`.

O comportamento visual é controlado pelo CSS:
- Fundo azul revelado por uma animação vertical no hover.
- Texto e ícone mudam de cor durante a interação.
- O mesmo estado visual é aplicado ao foco, por meio de `:focus-within`.
- A largura é controlada pelo elemento pai.
- A animação não altera a geometria do componente.

Em telas menores, grupos de botões passam a ser organizados verticalmente.

A implementação respeita `prefers-reduced-motion`, removendo a transição quando o usuário prefere movimento reduzido.

**Regra de implementação:** não adicionar botões ou elementos clicáveis aninhados dentro do link. O próprio `<a>` é a superfície interativa do componente.

### 2.3 Card de projeto — `case-card.html`

O card é utilizado na apresentação dos projetos da página inicial.

O conteúdo é configurado por dados no marcador `component:case`:

| Propriedade | Função |
|---|---|
| `title` | Título do projeto. |
| `lead` | Texto de apresentação. |
| `image` | Caminho da imagem. |
| `alt` | Texto alternativo da imagem. |
| `variant` | Variante visual do banner. |
| `reverse` | Inverte a ordem visual entre conteúdo e imagem. |
| `pill` | Etiqueta opcional do projeto. |
| `action` | Configuração da chamada para ação. |

O build utiliza esses dados para preencher o template e gerar o HTML de cada card.

As variantes visuais aceitas pelo script seguem o padrão `hero-variant-a`, `hero-variant-b` ou `hero-variant-c`. Valores fora desse padrão interrompem o build.

A propriedade `reverse` adiciona uma classe modificadora à estrutura do card. A propriedade `pill` permite omitir a etiqueta quando não existe valor configurado.

O texto de `lead` é tratado como HTML autorado, enquanto os demais valores são escapados pelo script antes de serem inseridos no template.

A imagem possui dimensões declaradas e carregamento lazy (`loading="lazy"`).

### 2.4 Projetos relacionados

A seção de projetos relacionados é composta por dois templates:

- `related-cases.html`: estrutura geral da seção.
- `related-case-card.html`: estrutura individual de cada card.

Os dados complementares ficam em `components/related-case-summaries.json`.

O build utiliza os cards da página inicial como fonte para identificar os projetos, suas imagens, títulos, etiquetas e destinos. Os textos de introdução e destaques métricos são recuperados do arquivo de resumos.

A ordem dos projetos é definida no script:

1. Mercado Pago
2. B3
3. Atlas
4. Yampi

O projeto correspondente à página atual é removido da lista, evitando que o usuário veja o próprio case entre os projetos relacionados.

Cada card apresenta:
- Imagem.
- Etiqueta.
- Título.
- Resumo do projeto.
- Destaque métrico.
- Chamada para acessar o projeto.

A seção utiliza rolagem horizontal com `scroll-snap`, permitindo navegar pelos cards sem depender de JavaScript.

O script `scripts/related-cases.js` complementa essa experiência com:
- Controles de navegação anterior e próximo.
- Atualização do estado dos controles conforme a posição da rolagem.
- Navegação por teclado com as setas esquerda e direita.
- Atualização do layout com `ResizeObserver` e eventos de redimensionamento.

Os controles só são exibidos quando existe conteúdo além da área visível.

### 2.5 Footer — `footer.html`

O footer é compartilhado entre as páginas e concentra a chamada para contato e os principais canais de comunicação.

Sua estrutura inclui:
- Mensagem de encerramento.
- Links para WhatsApp e LinkedIn.
- Link de e-mail.
- Aviso de copyright.

Os links utilizam o componente de botão compartilhado, mantendo o mesmo padrão visual e de interação.

O layout utiliza duas colunas em telas maiores e passa para uma única coluna em larguras de até 1000px.

A animação das palavras de destaque é implementada em CSS e respeita a preferência por movimento reduzido.

### 2.6 Visualizador de imagens — `image-viewer.html`

O visualizador é utilizado nas páginas de case para permitir a ampliação de imagens sem sair da página.

A estrutura utiliza o elemento nativo `<dialog>`, com:
- Imagem ampliada.
- Legenda baseada no texto alternativo da imagem original.
- Controle para fechar.
- Controle para ampliar e ajustar novamente à tela.

O comportamento é implementado em `scripts/case-gallery.js`.

Ao clicar em uma imagem elegível, o script:
1. Identifica o link e a imagem original.
2. Armazena a posição de rolagem e o elemento que iniciou a interação.
3. Abre o diálogo com a imagem e a legenda correspondentes.
4. Bloqueia a rolagem do documento enquanto o visualizador está aberto.

O usuário pode alternar entre visualização ajustada à tela e zoom. Ao fechar, o script restaura a rolagem e devolve o foco ao elemento que iniciou a interação.

O comportamento respeita interações convencionais do navegador: cliques com modificadores, como Ctrl ou Command, não são interceptados.

As imagens também possuem um fallback funcional: sem JavaScript, os links continuam apontando para os arquivos originais.

O componente é incluído pelo build nas páginas de case, não na página inicial.

### 2.7 Cursor e movimento — `motion.html`

O template reúne a estrutura do cursor personalizado e a inicialização do script `scripts/site-motion.js`.

A lógica de movimento é compartilhada, evitando implementações independentes em cada página.

O cursor é uma camada visual complementar, não um elemento de navegação ou conteúdo.

O comportamento de animações e movimento deve respeitar as regras gerais do Design System, especialmente a preferência por movimento reduzido e a preservação do conteúdo quando o JavaScript não está disponível.

## 3. Processo de build

O script `scripts/build-components.js` é responsável por expandir os componentes compartilhados nas páginas HTML.

O fluxo principal é:

1. Ler a lista de páginas configuradas no script.
2. Ler os templates disponíveis em `components/`.
3. Localizar os marcadores de componentes no HTML.
4. Interpretar os dados definidos nos marcadores.
5. Gerar o HTML correspondente.
6. Substituir o conteúdo entre os marcadores, preservando os delimitadores.
7. Salvar as páginas atualizadas.
8. Executar os processos complementares de internacionalização, geração das páginas V2, sitemap de imagens e metadados de busca.

O processo também atualiza a versão do CSS do menu com base em um hash do arquivo, ajudando a evitar que navegadores utilizem uma versão desatualizada do estilo.

### Marcadores

Os componentes são identificados por marcadores HTML.

Exemplo conceitual:

`<!-- component:header -->`

`<!-- /component:header -->`

O conteúdo entre os marcadores é substituído pelo template correspondente durante o build.

Para componentes com dados, o marcador também carrega uma configuração em JSON, como ocorre com os botões e cards.

**Importante:** não editar manualmente o conteúdo expandido entre os marcadores. A fonte de verdade é o template e os dados utilizados pelo script.

## 4. Inclusão de novas páginas

A lista de páginas processadas pelo build é definida no array `pages`, dentro de `scripts/build-components.js`.

Atualmente, ela contém cinco páginas principais:

- `index.html`
- `case-atlas.html`
- `case-b3.html`
- `case-yampi.html`
- `case-mercadopago.html`

Ao criar uma nova página, é necessário avaliar sua inclusão nessa lista para que ela receba os componentes e os processos compartilhados.

Para páginas de case, o build também verifica e adiciona os elementos necessários para:
- Seção de projetos relacionados.
- Visualizador de imagens.
- Estilos correspondentes.
- Estrutura de movimento compartilhada.

O menu e o footer são inseridos no HTML durante a geração, sem carregamento assíncrono.

As versões em inglês e espanhol são geradas posteriormente pelo processo de internacionalização (`build-locales.js`), a partir das páginas principais em português.

**Regra:** uma página nova precisa ser integrada ao fluxo de build, e não apenas criada como um arquivo HTML isolado.

## 5. Princípios de manutenção

- Manter uma única fonte de verdade para cada componente.
- Não editar manualmente cópias expandidas nas páginas.
- Centralizar estilos compartilhados nos arquivos CSS de componentes.
- Manter conteúdo e dados separados da estrutura sempre que a implementação permitir.
- Preservar HTML semântico e atributos de acessibilidade.
- Evitar elementos interativos aninhados.
- Garantir que links e conteúdos essenciais continuem funcionais sem JavaScript.
- Respeitar a preferência por movimento reduzido.
- Validar o build depois de alterar templates, dados ou a lista de páginas.
- Verificar as versões em português, inglês e espanhol após mudanças que afetem conteúdo compartilhado.