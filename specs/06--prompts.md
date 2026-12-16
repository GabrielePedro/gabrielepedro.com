# Prompts e desenvolvimento orientado por especificações

## 1. Prompt inicial

O primeiro prompt estabelece o contexto do projeto e orienta o modelo a interpretar as especificações antes de começar a implementar.

```text
Leia os arquivos da pasta specs/.

Resuma os requisitos e critérios de aceite.
Liste ambiguidades, dependências e possíveis conflitos.
Proponha um plano de execução seguindo a ordem
definida no tasks.md.

Não implemente nada ainda.
Não crie funcionalidades fora da especificação.
Não tome decisões sobre requisitos ambíguos
sem sinalizar o problema.
```

**Objetivo:** garantir que o modelo compreenda o escopo e identifique pontos que precisam de esclarecimento antes de modificar o código.

## 2. Prompt por tarefa

Depois da análise inicial, o trabalho pode ser dividido em tarefas menores e executáveis.

```text
Implemente somente a task Txx do tasks.md.

Respeite os requisitos e critérios de aceite
definidos na especificação.

Faça as mudanças mínimas necessárias.
Não altere funcionalidades fora do escopo da tarefa.
Não introduza dependências ou componentes
que não estejam previstos.

Ao finalizar:
- Liste os arquivos modificados.
- Explique o que foi implementado.
- Informe como verificar o resultado.
- Sinalize qualquer requisito que não tenha
  sido possível atender.
```

**Objetivo:** limitar o escopo de cada execução e facilitar a revisão das mudanças realizadas.

## 3. Critérios de acompanhamento e validação

A implementação assistida por IA exige revisão contínua. Uma resposta aparentemente correta não garante que o código esteja integrado à arquitetura existente ou que o comportamento esperado tenha sido preservado.

Por isso, a verificação deve considerar:

- **Aderência à especificação:** a implementação atende ao que foi solicitado?
- **Escopo:** houve alterações fora da tarefa?
- **Consistência:** os padrões existentes de componentes, estilos e estrutura foram preservados?
- **Integração:** a mudança funciona nas páginas e idiomas afetados?
- **Qualidade:** existem erros de build, regressões ou problemas de responsividade?
- **Rastreabilidade:** é possível identificar quais arquivos foram modificados e por quê?

A validação final permanece sob responsabilidade de quem conduz o projeto. A IA pode apoiar a implementação e a identificação de problemas, mas não substitui as decisões de design nem a avaliação da qualidade da experiência.

## 4. Limites desta documentação

Os exemplos apresentados são modelos de referência, não transcrições dos prompts originais.

Não foram recuperados:
- Os textos exatos das instruções enviadas ao Copilot ou ao Codex.
- A sequência completa de prompts por tarefa.
- O conteúdo original dos arquivos de especificação e planejamento mencionados nos exemplos.
- Um histórico que permita associar cada prompt a uma alteração específica no repositório.

Portanto, não se deve utilizar esta documentação como evidência de que os prompts foram executados literalmente dessa maneira.

O que ela registra é a lógica metodológica: especificar antes de implementar, delimitar o escopo, executar em etapas e validar as entregas.