# P0 — Relatório de Execução

**Projeto:** Organizador Inteligente de Anotações de Estudos  
**Status:** planejamento inicial — sem aplicação funcional ou testes executados.  
**Data deste registro:** 16/12/2026.

## 1. Evolução por nível

| Nível | Estado atual | Evidência |
| --- | --- | --- |
| Básico | Não iniciado | Problema e requisitos funcionais definidos. |
| Intermediário | Não iniciado | Critérios de erro planejados; implementação pendente. |
| Avançado | Não iniciado | Testes locais e ambiente limpo ainda não executados. |

As tags `p0-basico`, `p0-intermediario` e `p0-avancado` serão criadas somente quando cada nível estiver concluído.

## 2. Decisões principais

| Decisão | Alternativa considerada | Justificativa |
| --- | --- | --- |
| Organizar anotações de estudos | Resumir textos ou classificar mensagens | É uma tarefa textual pequena, com necessidade plausível e entradas fáceis de examinar manualmente. |
| Separar tarefas de sugestões | Ignorar sugestões ou misturar tudo em uma única lista | Preserva possíveis ideias sem apresentá-las como compromissos confirmados. |
| Usar interface de terminal | Criar interface gráfica ou web | É suficiente para o P0, mantém o escopo pequeno e concentra o aprendizado em Python e API. |

**Validação do problema:** hipótese ainda não testada com usuários. O exemplo de anotação foi fornecido na conversa de planejamento; sua origem como anotação real ou fictícia não foi verificada.

## 3. Casos de teste planejados

Os resultados abaixo são **expectativas**, não evidências de execução.

| ID | Entrada ou situação | Resultado esperado | Resultado obtido |
| --- | --- | --- | --- |
| T01 | "Preciso revisar Python." | Identificar a tarefa de revisar Python. | Não executado |
| T02 | "O exercício de Git ficou pendente." | Identificar a pendência de Git. | Não executado |
| T03 | "Estudamos APIs. Tenho que terminar o exercício." | Identificar só a tarefa, não a informação. | Não executado |
| T04 | "A aula de Python foi interessante." | Informar ausência de tarefas. | Não executado |
| T05 | "Entregar atividade até sexta-feira." | Preservar a referência a sexta-feira. | Não executado |
| T06 | Entrada vazia ou espaços em branco | Impedir chamada ao LLM e orientar o usuário. | Não executado |
| T07 | Anotação mista com cinco frases (exemplo do README) | Identificar duas tarefas, uma sugestão, e ignorar duas frases informativas; não inventar prazos. | Não executado |

**Cenários técnicos obrigatórios que serão acrescentados e registrados:** credencial ausente, credencial inválida (testes reais ou simulados conforme o serviço), falha de comunicação, timeout, resposta inesperada/vazia, teste de lógica sem chamada real ao LLM, proteção de segredos e execução em ambiente limpo. Cada teste efetivo será identificado como **real** ou **simulado**.

**Critério de análise dos resultados:** confrontar itens previstos e gerados, conferir se tarefas e sugestões foram separadas e se o modelo preservou informações sem invenção. Divergências e limitações serão registradas mesmo quando desfavoráveis.

## 4. Falhas e limitações

Nenhuma falha de execução foi observada ou testada ainda. Há riscos antecipados de classificação incorreta, omissão de tarefas e invenção de datas; serão investigados durante o desenvolvimento. Esta seção será atualizada com ocorrências e tratamentos reais.

## 5. Uso de IA no desenvolvimento

| Ferramenta | Tarefa delegada | Resultado aproveitado | Revisões/adaptações | Verificação |
| --- | --- | --- | --- | --- |
| ChatGPT | Apoiar a formulação do problema, o escopo, a distinção entre tarefas e sugestões e a preparação inicial da documentação. | Proposta de requisitos, critérios de teste e rascunho do README/relatório. | A opção de manter sugestões separadas foi escolhida pelo estudante; conteúdos deverão ser revisados antes de integrar o projeto. | Revisão humana do planejamento; código e testes ainda não foram executados. |

Este registro será atualizado quando novas interações de IA influenciarem significativamente decisões, código, testes ou documentação.

## 6. Reflexão final

**Pendente:** será preenchida ao término do projeto com principal aprendizado, competência mais desenvolvida e aspecto a aprimorar, com base na experiência real.
