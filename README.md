# P0 — Organizador Inteligente de Anotações de Estudos

Projeto individual do **TrendsIA — Formação em Engenharia de Agentes de IA**, da Softex Campinas.

**Autor no GitHub:** [@FabianoLira97](https://github.com/FabianoLira97)  
**Status:** planejamento funcional — aplicação ainda não implementada.

## Problema e público-alvo

Estudantes de cursos e formações fazem anotações informais que misturam explicações, tarefas pendentes e sugestões. A identificação das ações a realizar pode exigir releitura e interpretação do texto.

**Problema em uma frase:** Um estudante que faz anotações durante cursos precisa transformar o texto informal em tarefas identificadas e sugestões separadas, porque ações e possibilidades ficam misturadas às informações das aulas.

A necessidade é uma **hipótese de uso plausível**, ainda não validada com usuários. O projeto investigará sua utilidade com exemplos e testes.

## Objetivo

Criar uma aplicação Python de terminal que receba anotações textuais, consulte **um único LLM por sua interface programática** e apresente duas seções distintas:

1. **Tarefas identificadas:** ações explicitamente solicitadas ou pendências claras.
2. **Sugestões / possíveis atividades:** ideias incertas ou opcionais, sem tratá-las como compromissos.

Informações e comentários sem ações não deverão virar tarefas. Prazos deverão ser preservados como aparecem no texto, sem inventar datas.

## Por que utilizar um LLM?

Anotações podem expressar pendências de modo direto ("preciso revisar") ou indireto ("o exercício ficou pendente"). Um LLM pode interpretar o contexto de frases variadas; regras fixas baseadas apenas em palavras-chave podem perder essas nuances. O uso do modelo precisa ser validado, pois ele também pode classificar incorretamente ou inventar ações.

## Requisitos funcionais propostos

| Código | Requisito | Comportamento esperado |
| --- | --- | --- |
| RF01 | Entrada textual | Receber anotações pelo terminal. |
| RF02 | Identificação de tarefas | Extrair tarefas explícitas e pendências claras. |
| RF03 | Separação de sugestões | Listar possibilidades e ideias opcionais em seção diferente. |
| RF04 | Exclusão de comentários | Não transformar explicações da aula em tarefas. |
| RF05 | Preservação de prazos | Manter referências como "antes da próxima aula", sem inventar datas. |
| RF06 | Fidelidade ao texto | Não adicionar tarefas, prioridades ou prazos sem suporte na entrada. |
| RF07 | Ausência de itens | Informar quando não houver tarefas ou sugestões identificadas. |
| RF08 | Saída no terminal | Apresentar resultado legível nas seções previstas. |

Estas são **decisões do projeto**, não requisitos adicionais atribuídos ao Moodle.

## Exemplo ilustrativo

**Entrada:**

> Hoje aprendemos que a inteligência artificial pode automatizar tarefas repetitivas e auxiliar na análise de dados.  
> Lembrar de revisar o material sobre engenharia de prompts antes da próxima aula.  
> O professor comentou que nem todas as respostas geradas pela IA são confiáveis, por isso é importante verificar as informações.  
> Criar um pequeno projeto utilizando uma ferramenta de IA e apresentar os resultados na próxima semana.  
> Talvez seja interessante pesquisar outras ferramentas que possam complementar o projeto.

**Saída esperada, definida por análise manual (não é resposta real de LLM):**

**Tarefas identificadas**
- Revisar o material sobre engenharia de prompts. Prazo: antes da próxima aula.
- Criar um pequeno projeto utilizando uma ferramenta de IA e apresentar os resultados. Prazo: próxima semana.

**Sugestões / possíveis atividades**
- Pesquisar outras ferramentas que possam complementar o projeto.

As frases informativas não são apresentadas como tarefas.

## Escopo e limitações

- Python, execução local, terminal, texto e um único LLM.
- Sem interface web, banco de dados, RAG, agentes autônomos ou implantação em nuvem.
- O serviço/modelo e os parâmetros de API ainda serão escolhidos e documentados.
- Respostas de LLM podem apresentar omissões, classificações incorretas e informações inventadas; esses riscos serão investigados nos testes.

## Tecnologias previstas

- Python 3.13.14 (ambiente de desenvolvimento inicial no Windows).
- Git, GitHub e VS Code.
- `venv` para isolamento das dependências.
- Biblioteca e provedor de LLM: **a definir**.

## Instalação, configuração, execução e testes

**Ainda não disponíveis:** a aplicação não foi implementada. Esta seção será preenchida com comandos verificados à medida que os níveis Básico, Intermediário e Avançado forem concluídos. Não existem resultados de execução a relatar nesta fase.

## Evolução planejada

- **Básico:** entrada textual, solicitação real ao LLM, saída útil e dependências declaradas. Tag futura: `p0-basico`.
- **Intermediário:** separação de responsabilidades, validação, tratamento de erros e documentação de acesso. Tag futura: `p0-intermediario`.
- **Avançado:** configuração ajustável, logs seguros, testes sem LLM real e verificação em ambiente limpo. Tag futura: `p0-avancado`.

## Evidências e vídeo

As decisões, o plano de testes e os resultados serão registrados em [RELATORIO_EXECUCAO.md](RELATORIO_EXECUCAO.md). O link do vídeo de demonstração (máximo de 5 minutos) será incluído após sua produção.
