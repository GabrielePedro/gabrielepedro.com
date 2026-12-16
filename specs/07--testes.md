# Testes e critérios de qualidade

A estratégia de testes combina verificações automatizadas, integração contínua e inspeção manual. O objetivo é reduzir regressões na geração das páginas, preservar os contratos dos componentes compartilhados e verificar aspectos da experiência que não podem ser avaliados apenas pela estrutura do HTML.

## 1. Testes automatizados

Os testes são executados pelo comando `npm test`, configurado no `package.json` para utilizar o test runner nativo do Node.js (`node --test`). O principal arquivo de testes é `tests/components.test.js`.

A suíte verifica os seguintes contratos:

### Consistência da geração

- **Build repetível:** executa dois builds consecutivos e compara o HTML gerado. O resultado deve permanecer idêntico.
- **Header e footer:** cada uma das cinco páginas principais deve conter exatamente um header e um footer.
- **Footer compartilhado:** o HTML do footer deve ser idêntico entre as páginas, incluindo os links de contato.

### Navegação e internacionalização

- O menu deve apresentar Mercado Pago, B3 e Atlas, sem incluir Home ou Yampi.
- O seletor de idioma deve estar presente.
- O logo deve apontar para a página inicial.
- As versões em inglês e espanhol devem preservar as rotas, os metadados e os recursos correspondentes ao idioma.
- Os testes também verificam a presença de traduções, os atributos de idioma e os caminhos dos arquivos locais.

### Integridade dos componentes

- Nenhum marcador de componente deve permanecer sem ser processado.
- Nenhum atributo de estilo inline deve aparecer nas páginas verificadas.
- Cada página deve conter apenas uma instância do cursor customizado, uma referência ao script `site-motion.js` e uma referência ao arquivo `motion.css`.
- Os cards devem preservar os conteúdos definidos nos dados de origem.
- As imagens utilizadas pelos cards devem existir localmente e ter seus links e atributos de acessibilidade correspondentes.

Além desses contratos, a suíte verifica aspectos específicos dos cases, como conteúdo, resultados, imagens, galerias, visualizador de imagens, cards de projetos relacionados, páginas V2 e metadados de SEO.

## 2. Integração contínua — GitHub Actions

O projeto possui dois workflows com responsabilidades distintas.

### `check-inline-styles.yml`

Executado em eventos de push e pull request. O workflow:

1. Faz checkout do repositório e configura o Node.js 24.
2. Executa `git diff --check` para verificar problemas de formatação.
3. Gera as páginas a partir dos componentes compartilhados com `node scripts/build-components.js`.
4. Executa os testes automatizados com `node --test`.
5. Executa novamente `git diff --check`.
6. Garante a permissão de execução do verificador de estilos inline.
7. Executa `scripts/check-inline-styles.sh`, que procura atributos `style` nos arquivos HTML e falha quando encontra violações.

Esse fluxo ajuda a manter a consistência do código gerado e impede a introdução de estilos inline.

**Observação técnica:** o workflow executa `git diff --check`, mas não `git diff --exit-code`. Portanto, não é correto afirmar que a CI falha automaticamente sempre que o build altera arquivos HTML versionados. O primeiro comando verifica problemas de whitespace; não exige, por si só, que o resultado do build esteja sem diferenças em relação ao repositório.

### `deploy-to-pages.yml`

Executado em pushes para a branch `main`. Sua responsabilidade é preparar e publicar a versão estática do site:

1. Faz checkout do repositório.
2. Gera os componentes compartilhados.
3. Cria uma pasta `public` limpa.
4. Copia as páginas, versões localizadas, páginas V2, assets, estilos, componentes e scripts necessários.
5. Publica o conteúdo da pasta `public` na branch `gh-pages`, utilizando GitHub Pages.

Os dois workflows cumprem papéis diferentes: um verifica contratos e padrões de qualidade; o outro prepara e publica os arquivos do site.

## 3. Checklist de validação manual

Além dos testes automatizados, a validação manual considera as páginas e os comportamentos que precisam ser observados visualmente e durante a interação.

**Páginas a conferir:**
- Home
- Case Atlas
- Case B3
- Case Yampi
- Case Mercado Pago
- Seção de contato

**Larguras de viewport:**
- 375px — mobile
- 768px — tablet
- 1024px — desktop compacto
- 1440px — desktop amplo

**Critérios de inspeção:**

- Ausência de rolagem horizontal.
- Hierarquia visual, espaçamentos e alinhamentos consistentes.
- Navegação funcional e links direcionados corretamente.
- Estados de foco e hover.
- Comportamento do menu e do seletor de idioma.
- Revelação dos blocos durante a rolagem.
- Comportamento do cursor customizado em dispositivos compatíveis.
- Respeito à preferência de movimento reduzido (`prefers-reduced-motion`).
- Legibilidade e integridade do conteúdo em diferentes larguras.

A validação manual complementa a suíte automatizada: enquanto os testes verificam contratos objetivos do HTML e da geração, a inspeção permite avaliar a experiência visual e comportamental em diferentes contextos de uso.