# Estrutura do projeto

## 1. Visão geral

O projeto utiliza uma arquitetura estática baseada em HTML, CSS e JavaScript, com geração automatizada de componentes e páginas traduzidas.

A organização separa:
- Páginas-fonte e conteúdo.
- Templates e dados compartilhados.
- Estilos globais e específicos.
- Scripts de geração e interações no navegador.
- Traduções.
- Testes automatizados.
- Assets visuais.
- Configurações de integração contínua e deploy.

Essa separação permite manter consistência entre páginas, reduzir duplicação e automatizar tarefas recorrentes sem depender de um framework de aplicação ou de um servidor de renderização.

## 2. Organização de diretórios

```text
/
├── index.html
├── case-*.html
├── en/
├── es/
├── v2/
│
├── components/
│   ├── templates HTML
│   ├── dados dos componentes
│   └── v2/
│
├── styles/
│   ├── _tokens.css
│   ├── spacing.css
│   ├── layout.css
│   ├── home-layout.css
│   ├── case-layout.css
│   ├── motion.css
│   ├── style.css
│   └── components/
│
├── scripts/
│   ├── build-components.js
│   ├── build-locales.js
│   ├── build-search-metadata.js
│   ├── build-image-sitemap.js
│   ├── build-v2.js
│   └── scripts auxiliares
│
├── locales/
│   ├── en-US.json
│   └── es-419.json
│
├── tests/
│   └── components.test.js
│
├── assets/
│   ├── icons/
│   └── images/
│
├── tokens.json
├── DESIGN-SYSTEM.md
├── package.json
├── package-lock.json
├── server.js
├── CNAME
├── robots.txt
├── sitemap.xml
│
└── .github/
    └── workflows/
        ├── deploy-to-pages.yml
        ├── check-inline-styles.yml
        └── check-inline-styles-debug.yml
```

## 3. Páginas e internacionalização

### Páginas-fonte

Os arquivos HTML da raiz são a fonte principal do conteúdo em português:

- `index.html`: página inicial.
- `case-atlas.html`: case Atlas.
- `case-b3.html`: case B3.
- `case-mercadopago.html`: case Mercado Pago.
- `case-yampi.html`: case Yampi.

Esses arquivos concentram a estrutura e o conteúdo original utilizado pelos processos de geração.

### Páginas traduzidas

Os diretórios `en/` e `es/` armazenam as versões geradas em inglês e espanhol.

O processo utiliza:
- `locales/en-US.json`: dicionário de inglês americano.
- `locales/es-419.json`: dicionário de espanhol latino-americano.
- `scripts/build-locales.js`: responsável pela geração das páginas traduzidas.

As páginas traduzidas são arquivos HTML estáticos. Não existe tradução dinâmica em tempo de execução.

O processo também ajusta atributos de idioma, caminhos relativos, links entre páginas e metadados de SEO, incluindo canonical e hreflang.

### Versões V2

O diretório `v2/` contém versões alternativas dos cases, utilizadas para desenvolver e comparar estruturas e conteúdos revisados sem substituir imediatamente as páginas públicas.

As páginas V2 são geradas por `scripts/build-v2.js`, utilizando templates e conteúdos armazenados em `components/v2/`.

Elas recebem a diretiva `noindex,nofollow`, evitando sua indexação nos mecanismos de busca.

A estrutura permite manter versões alternativas sem alterar diretamente a experiência pública principal.

## 4. Sistema de estilos

A pasta `styles/` concentra os estilos globais, tokens, regras de layout e estilos específicos dos componentes.

### Arquivo de entrada: `styles/style.css`

É o ponto de entrada dos estilos compartilhados.

Ele importa:
1. `_tokens.css`
2. `spacing.css`
3. Estilos de componentes compartilhados.
4. `layout.css`

Também define regras globais, como box sizing, tipografia base, imagens, foco visível e estrutura do banner.

As páginas carregam os estilos específicos de sua composição depois dessa base compartilhada.

### Arquivos estruturais

| Arquivo | Responsabilidade |
|---|---|
| `_tokens.css` | Variáveis globais de design, cores, tipografia, medidas e breakpoints. |
| `spacing.css` | Escalas e tokens semânticos de espaçamento. |
| `layout.css` | Estruturas e containers compartilhados. |
| `home-layout.css` | Layout específico da página inicial. |
| `case-layout.css` | Estrutura e organização das páginas de case. |
| `motion.css` | Regras visuais de animação e movimento. |
| `style.css` | Entrada e composição dos estilos compartilhados. |

### Estilos por componente

A pasta `styles/components/` reúne os estilos isolados por componente ou contexto de interface.

Exemplos:
- `header.css`
- `footer.css`
- `contact-button.css`
- `case.css`
- `work.css`
- `related-cases.css`
- `image-viewer.css`

A regra de organização é manter estilos globais na camada compartilhada e estilos específicos próximos ao componente ou seção a que pertencem.

### Ordem de carregamento

A ordem de importação é importante para evitar conflitos de especificidade e sobrescritas inesperadas.

A estrutura geral é:

1. Estilos compartilhados por meio de `styles/style.css`.
2. Estilos específicos da página, como `home-layout.css` ou a arte particular de cada case.
3. `case-layout.css` nas páginas de case, para aplicar as regras estruturais comuns.

O CSS de cada página deve complementar a base compartilhada, não duplicar regras globais.

## 5. Design System e tokens

O projeto mantém duas representações dos tokens:

- `tokens.json`: estrutura em JSON, útil para integração e manutenção dos valores.
- `styles/_tokens.css`: variáveis CSS consumidas diretamente pelo site.

O arquivo `DESIGN-SYSTEM.md` funciona como documentação de referência, explicando onde editar cada parte do sistema, como manter padrões de espaçamento e como adicionar componentes e animações.

A documentação deve acompanhar a implementação para evitar divergências entre os valores definidos e os utilizados nas páginas.

## 6. Scripts e geração

A pasta `scripts/` concentra os processos automatizados e os comportamentos executados no navegador.

### Scripts de build

| Arquivo | Responsabilidade |
|---|---|
| `build-components.js` | Expande os templates compartilhados nas páginas. |
| `build-locales.js` | Gera as versões em inglês e espanhol. |
| `build-search-metadata.js` | Gera metadados de compartilhamento, SEO e dados estruturados. |
| `build-image-sitemap.js` | Gera o sitemap de páginas e imagens públicas. |
| `build-v2.js` | Gera as versões alternativas dos cases. |

O build principal coordena essas etapas, respeitando suas dependências.

### Scripts de interação

Além da geração, a pasta contém scripts executados no navegador, responsáveis por comportamentos como:
- Cursor personalizado.
- Animações e revelação de elementos.
- Navegação do menu.
- Visualização ampliada de imagens.
- Navegação horizontal de projetos relacionados.

A separação entre scripts de build e scripts de interação facilita identificar se uma alteração afeta a geração dos arquivos ou a experiência durante a navegação.

## 7. Testes e qualidade

O diretório `tests/` contém os testes automatizados do projeto.

O arquivo `components.test.js` verifica contratos de implementação e aspectos importantes da geração, incluindo:
- Integridade dos componentes compartilhados.
- Estrutura das páginas geradas.
- Funcionamento da internacionalização.
- Organização e conteúdo das versões V2.
- Integridade de caminhos e imagens.
- Metadados e requisitos de SEO.
- Regras de formatação e prevenção de estilos inline.

O projeto também possui um script de verificação de estilos inline, executado no fluxo de qualidade.

Essas verificações ajudam a identificar regressões antes da publicação.

## 8. Assets

A pasta `assets/` reúne os recursos visuais utilizados pelo site.

- `assets/icons/`: logotipos, ícones de interface e elementos gráficos.
- `assets/images/`: imagens de apresentação, ilustrações, fotografias e imagens dos cases.

A organização dos assets permite reutilização entre páginas e facilita a manutenção dos caminhos utilizados nos templates e arquivos HTML.

## 9. Integração contínua e publicação

A pasta `.github/workflows/` contém os fluxos automatizados do GitHub Actions.

### `check-inline-styles.yml`

Executa verificações de qualidade em pushes e pull requests.

O fluxo inclui:
- Checkout do repositório.
- Configuração do Node.js 24.
- Verificação de formatação com `git diff --check`.
- Geração das páginas e componentes.
- Execução dos testes automatizados.
- Verificação de estilos inline.

### `deploy-to-pages.yml`

Responsável pela publicação no GitHub Pages.

O fluxo:
1. Obtém o código do repositório.
2. Executa a geração dos componentes.
3. Prepara o diretório público.
4. Copia páginas, estilos, scripts, componentes e assets.
5. Publica o conteúdo gerado na branch `gh-pages`.

O arquivo `CNAME` configura o domínio personalizado utilizado pelo site.

`robots.txt` e `sitemap.xml` complementam a configuração de rastreamento e indexação.

## 10. Princípios de manutenção da arquitetura

- Manter os arquivos HTML da raiz como fonte principal do conteúdo público.
- Gerar traduções a partir das páginas-fonte, sem editar manualmente cópias geradas.
- Manter templates compartilhados em `components/`.
- Centralizar tokens e regras globais na camada de estilos compartilhados.
- Evitar duplicação de estilos entre páginas.
- Preservar a separação entre scripts de build e scripts executados no navegador.
- Manter versões alternativas isoladas em `v2/`.
- Executar os testes e verificações de qualidade antes de publicar.
- Atualizar `DESIGN-SYSTEM.md` quando mudanças estruturais alterarem as regras de manutenção.