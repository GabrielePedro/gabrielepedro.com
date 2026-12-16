# Requirements 

## 1. Objetivo do produto

Construir um portfólio profissional de Product Design no domínio próprio `gabrielepedro.com`, utilizando uma arquitetura estática, sem frameworks de desenvolvimento front-end ou plataformas de publicação que gerem o código do site.

O projeto deveria permitir apresentar trabalhos de forma organizada, manter conteúdo em três idiomas e oferecer uma experiência consistente em diferentes dispositivos, com autonomia sobre código, estrutura, publicação e evolução.

**Diretriz técnica:** HTML, CSS e JavaScript nativos, geração estática de componentes e páginas, domínio próprio e publicação via GitHub Pages.

## 2. Requisitos funcionais

### RF01 — Estrutura de páginas

O site deve conter:
- Uma página inicial (Home).
- Quatro páginas de case: Mercado Pago, B3, Atlas e Yampi.

### RF02 — Internacionalização

O português brasileiro é a fonte principal do conteúdo.

As versões em inglês americano (`en-US`) e espanhol latino-americano (`es-419`) devem ser geradas automaticamente a partir das páginas em português e publicadas nos diretórios `/en/` e `/es/`, respectivamente.

As traduções devem ser mantidas em arquivos próprios:
- `locales/en-US.json`
- `locales/es-419.json`

### RF03 — Seletor de idioma

Todas as páginas devem disponibilizar um seletor de idioma.

Ao selecionar outro idioma, o usuário deve acessar a página equivalente na língua escolhida, preservando a rota sempre que houver uma versão correspondente.

A navegação deve funcionar sem JavaScript, utilizando links HTML nativos.

### RF04 — Navegação principal

O site deve possuir um menu compartilhado e fixo visualmente durante a navegação, com:
- Identidade visual e logo.
- Links para os cases definidos no menu.
- Indicador de disponibilidade.
- Seletor de idioma.

A logo deve retornar à Home no idioma atualmente selecionado.

O menu não deve incluir um link explícito para a Home nem um link para o case Yampi.

### RF05 — Cards de projetos

Os cards devem permitir:
- Diferentes variantes de composição de imagem.
- Inversão da posição entre imagem e conteúdo.
- Título, descrição e tag opcional.
- Botão de ação com destino configurável.

Em dispositivos móveis, o conteúdo textual deve aparecer antes da imagem, inclusive nos cards invertidos.

### RF06 — Outros projetos

Cada página de case deve apresentar uma seção de projetos relacionados antes do footer.

A seção deve:
- Exibir os outros três projetos.
- Omitir o projeto correspondente à página atual.
- Manter uma ordem definida para os projetos.
- Utilizar informações resumidas próprias, sem alterar as descrições completas dos cases.

### RF07 — Visualizador de imagens

As imagens editoriais das páginas de case devem poder ser ampliadas em um visualizador modal.

O visualizador deve:
- Permitir zoom.
- Fechar por botão, tecla `Esc` ou clique fora da imagem.
- Restaurar o foco e a posição de rolagem após o fechamento.
- Preservar um link direto para o arquivo de imagem como alternativa quando JavaScript estiver indisponível.

### RF08 — Movimento e cursor

O site deve oferecer animações acionadas durante a rolagem da página e cursor personalizado em dispositivos desktop compatíveis.

Os efeitos devem complementar a experiência, sem comprometer a navegação ou a leitura do conteúdo.

### RF09 — Cases alternativos V2

Devem existir versões alternativas dos quatro cases, organizadas no diretório `/v2/`.

Essas páginas devem:
- Ser acessíveis por link direto.
- Ficar fora do menu e dos carrosséis das páginas principais.
- Não aparecer no sitemap público.
- Utilizar `noindex,nofollow`.
- Preservar a navegação interna e o seletor de idioma entre as versões alternativas.

A V2 deve permitir experimentar novas estruturas de conteúdo sem substituir automaticamente os cases públicos.

## 3. Requisitos não funcionais

### RNF01 — Progressive enhancement

O conteúdo, a navegação e os links essenciais devem funcionar sem JavaScript.

O JavaScript deve atuar como melhoria progressiva da experiência, não como dependência para renderizar ou acessar o conteúdo principal.

### RNF02 — Responsividade

O site não deve apresentar rolagem horizontal indevida nas larguras de referência:

| Dispositivo de referência | Largura |
| --- | ---: |
| Mobile | 375px |
| Tablet | 768px |
| Desktop compacto | 1024px |
| Desktop amplo | 1440px |

### RNF03 — Movimento reduzido

O site deve respeitar a preferência `prefers-reduced-motion`.

Quando essa preferência estiver ativa:
- O conteúdo deve permanecer visível.
- As animações decorativas devem ser reduzidas ou desativadas.
- O cursor personalizado deve ser desativado.

### RNF04 — Animações sem alteração de layout

As animações devem priorizar `transform`, `opacity` e propriedades de cor.

Não devem animar propriedades estruturais como `height`, `width`, `margin`, `padding`, `gap` ou `display`, evitando alterações de layout durante a interação.

### RNF05 — Ausência de estilos inline

Os estilos devem ser centralizados nos arquivos CSS do projeto.

A implementação deve evitar atributos `style` diretamente nos elementos HTML.

### RNF06 — SEO internacional

As páginas públicas devem possuir metadados adequados ao idioma, incluindo:
- Canonical.
- Hreflang.
- Open Graph.
- Twitter Cards.
- Dados estruturados Schema.org.
- Sitemap com imagens.
- Um único H1 por página.

As versões alternativas V2 devem permanecer fora da indexação pública.

### RNF07 — Integridade das traduções

Nenhum texto ou atributo de acessibilidade deve ser publicado sem tradução correspondente nos idiomas suportados.

O processo de geração deve identificar traduções ausentes e interromper o build quando encontrar conteúdo não traduzido.

## 4. Critérios de aceite

### CA01 — Build repetível

Executar o processo de build duas vezes, sem alterações nas fontes, deve produzir o mesmo HTML.

### CA02 — Componentes compartilhados

Todas as páginas devem apresentar:
- Um único header.
- Um único footer.
- A mesma implementação do footer, gerada a partir de um template compartilhado.

### CA03 — Conteúdo do menu

O menu deve listar Mercado Pago, B3 e Atlas.

Não deve apresentar links explícitos para Home ou Yampi.

### CA04 — Movimento sem duplicação

Cada página deve receber uma única instância do cursor personalizado e uma única inclusão dos recursos compartilhados de movimento, evitando duplicações de scripts e estruturas.

### CA05 — Validação de traduções

O build deve falhar quando faltar tradução de qualquer texto ou atributo de acessibilidade identificado pelo processo de internacionalização.

### CA06 — Validação automatizada na CI

A integração contínua deve rejeitar:
- HTML gerado desatualizado em relação às fontes.
- Estilos inline.
- Violações identificadas pelos testes automatizados do projeto.

## 5. Organização técnica relacionada aos requisitos

A implementação dos requisitos deve respeitar a separação entre fontes, templates, dados, estilos e arquivos gerados.

| Responsabilidade | Localização |
| --- | --- |
| Páginas-fonte em português | `index.html` e `case-*.html` |
| Componentes compartilhados | `components/` |
| Tokens e estilos globais | `styles/` |
| Estilos específicos | `styles/components/` |
| Dicionários de tradução | `locales/` |
| Geração de componentes | `scripts/build-components.js` |
| Geração de idiomas | `scripts/build-locales.js` |
| Geração das páginas V2 | `scripts/build-v2.js` |
| Metadados de SEO | `scripts/build-search-metadata.js` |
| Sitemap de imagens | `scripts/build-image-sitemap.js` |
| Testes automatizados | `tests/` |
| Integração contínua | `.github/workflows/` |
| Publicação | `.github/workflows/deploy-to-pages.yml` |

A geração estática deve manter as páginas utilizáveis sem depender de carregamento assíncrono de componentes no navegador.

## 6. Estratégia de validação

A validação deve combinar testes automatizados e inspeção manual.

**Automatizada:**
- Repetibilidade do build.
- Consistência dos componentes compartilhados.
- Integridade das traduções.
- Estrutura das páginas e metadados.
- Ausência de estilos inline.
- Integridade dos links e imagens.
- Separação entre páginas públicas e versões V2.

**Manual:**
- Navegação entre páginas e idiomas.
- Comportamento do menu.
- Responsividade nas larguras de referência.
- Ausência de rolagem horizontal.
- Acessibilidade por teclado.
- Funcionamento do visualizador de imagens.
- Comportamento das animações e do cursor.
- Experiência com movimento reduzido.
- Leitura e hierarquia visual em diferentes dispositivos.