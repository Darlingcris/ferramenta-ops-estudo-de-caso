# Ferramenta OPS — estudo de caso

🇧🇷 **Português** · 🇬🇧 [English](README.en.md)

![Ferramenta OPS — sistema de operações construído com IA](docs/capa/capa.png)

Sistema interno de operações para uma agência de design e desenvolvimento: reúne equipe, contratos, horas e agenda dos projetos em um só lugar, lendo os dados do ClickUp, do Slack e do Google Drive e devolvendo alertas automáticos para a equipe.

> **Sobre este repositório:** o sistema é propriedade da empresa e roda em produção num repositório privado. Aqui está o **estudo de caso** — o problema, a solução, as decisões e o meu papel — sem código, dados de clientes ou de pessoas. As telas mostradas usam dados fictícios.

---

## O problema

A operação dos projetos dependia de planilhas e de conferências manuais no ClickUp:

- **Horas:** conferir se cada pessoa apontou as horas esperadas no período era feito à mão, pessoa por pessoa.
- **Contratos:** horas vendidas, planejadas e executadas ficavam em lugares diferentes; um projeto estourado só aparecia no fechamento.
- **Horas de gestão:** repassar as horas de gestão aos projetos de contrato aberto exigia cálculo em planilha e lançamento manual de clocks no ClickUp.
- **Processo:** cobrar as etapas de cada projeto (briefing, imersão, versionamento, encerramento) dependia de alguém lembrar.
- **Apontamento:** cada pessoa precisava entrar no ClickUp, achar a task e lançar clock por clock.

## A solução

Uma aplicação web com login por e-mail corporativo, **19 telas em 7 grupos** e acesso controlado por departamento.

| Área | O que resolve |
| --- | --- |
| **Meus clocks** | Cada pessoa monta a lista de clocks do dia e envia tudo ao ClickUp num clique, com nota. A nota pode vir pronta dos comentários que a própria pessoa escreveu na task naquele dia. |
| **Painel RH** | Cadastro da equipe sincronizado com ClickUp e Slack; controle de horas esperadas x apontadas, descontando feriados, folgas e recessos; cobrança no Slack. |
| **Projetos** | Cadastro de contratos (fonte de todas as telas); Horas Vendidas x Executadas com alerta por área; acompanhamento de caps mensais; Alocação Semanal da equipe com ocupação por dia. |
| **Processos** | Etapas do processo de cada projeto lidas das pastas do Google Drive; cobranças automáticas; resumo semanal de cada projeto gerado a partir do canal do Slack. |
| **Gestão de Horas** | Assistente em 5 passos que calcula a redistribuição das horas de gestão por peso e lança no ClickUp, com histórico, aprovação e desfazer. |
| **Finalizados** | Histórico de todos os projetos entregues, com horas, vendido e margem. |
| **Configurações** | Integrações, sincronização com o ClickUp, matriz de acessos (Sem acesso / Ver / Editar por departamento, com exceções por pessoa) e backup. |

### Rotinas automáticas

| Rotina | Frequência |
| --- | --- |
| Estrutura do ClickUp e horas vendidas | A cada 6 horas |
| Apontamentos dos projetos | 1 vez por dia |
| Relatório PDF de Horas Vendidas x Executadas no Slack | Segunda, 9h30 |
| Cobrança semanal das etapas do processo | 10h do dia útil em que a última completa 7 dias |
| Resumo semanal dos projetos | Sexta, 17h |
| Backup do sistema | Todo dia |

## Arquitetura

```mermaid
flowchart LR
    U[Equipe no navegador] --> F[Frontend<br/>React 19 + TypeScript]
    F --> A[API<br/>Java 17 + Spring Boot]
    A --> DB[(PostgreSQL<br/>cópia local do ClickUp)]
    A <--> CU[ClickUp<br/>membros, tasks, horas, clocks]
    A --> SL[Slack<br/>avisos, cobranças, relatórios]
    A --> GM[Gmail<br/>e-mails de cobrança]
    A --> GD[Google Drive<br/>pastas dos projetos]
```

- **Cópia local do ClickUp:** todas as telas leem de uma cópia sincronizada no PostgreSQL, então o sistema continua funcionando mesmo com o ClickUp fora do ar, e as consultas ficam rápidas.
- **Escrita controlada:** o ClickUp só recebe clocks em dois fluxos (Meus clocks e Redistribuição), sempre com conferência antes de enviar.
- **Mensagens com revisão:** todo envio manual no Slack mostra a mensagem antes e só sai ao confirmar.

## Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS, TanStack, Zustand, Vite
- **Backend:** Java 17, Spring Boot, Maven
- **Banco:** PostgreSQL (migrations versionadas)
- **Integrações:** API do ClickUp, Slack (app próprio), Gmail, Google Drive
- **Testes:** JUnit no backend, Vitest no frontend
- **Infra:** Docker, servidor Linux, deploy automático a cada merge
- **Desenvolvimento:** Claude Code (vibe coding), Git e GitHub

## Como o projeto evoluiu

1. **Protótipo (set/2026):** comecei com um protótipo em React + Vite conectado ao ClickUp para resolver a redistribuição de horas de gestão, com uma trava que bloqueava qualquer escrita no ClickUp até a regra estar validada.
2. **Ferramenta local (set–out/2026):** o protótipo ganhou novas telas (controle de horas, contratos, resumo semanal) e passou a ser usado no dia a dia, ainda guardando dados no navegador.
3. **Migração para o sistema definitivo (out/2026):** junto com o desenvolvedor responsável pela base, migramos tela por tela para Java/Spring + PostgreSQL + React, uma branch e um pull request por funcionalidade. A virada aconteceu em 25/10/2026.
4. **Evolução contínua (out–nov/2026):** mais de 100 pull requests e mais de 220 decisões de produto registradas, cada uma com o motivo e a regra que ela muda.

## Construído com IA (vibe coding)

Eu construí este sistema com **vibe coding**, usando o **Claude Code** como par de programação. Eu conduzi o produto e a IA escreveu o código. Na prática:

- **Eu defino o quê e o porquê:** levanto a dor com a operação, escrevo a regra de negócio, decido o comportamento de cada tela e registro cada decisão de produto.
- **A IA implementa:** escreve o código do frontend e do backend, as migrations e os testes, e abre um pull request por funcionalidade.
- **Eu valido antes de ir para produção:** testo cada entrega no sistema, comparo com o que a operação precisa e só então aprovo o merge.
- **Segurança desde o início:** tokens fora do repositório, escrita no ClickUp travada até a regra estar validada e nenhuma mensagem enviada sem revisão.

O resultado foi sair de um protótipo para um sistema em produção, usado pela equipe toda, em cerca de dois meses.

## Meu papel

- Levantar o problema com a operação e transformar cada dor em regra de negócio clara.
- Desenhar e construir as funcionalidades, do protótipo à migração para o sistema definitivo.
- Escrever as especificações e registrar as decisões de produto.
- Integrar ClickUp, Slack, Gmail e Google Drive.
- Validar cada entrega com quem usa e acompanhar o sistema em produção.

## Decisões que valem destacar

- **Uma fonte de verdade:** o cadastro de contratos manda em todas as telas; mudar o status ou o tipo de contrato lá muda o que aparece no resto.
- **Proteger o dado real:** clocks que receberam horas da redistribuição não podem ser editados; o sistema guarda a duração original para que os relatórios contem só as horas reais.
- **Automatizar sem surpresa:** rotinas que enviam mensagens rodam uma vez por dia, mostram o que vão mandar e têm sempre um botão para rodar na hora.
- **Acesso mínimo:** cada página tem nível por departamento; o menu só mostra o que o perfil pode ver.

## Telas

Capturas do sistema em produção. Nomes de pessoas, clientes e projetos foram trocados por nomes fictícios ou borrados.

### Meus clocks
Cada pessoa monta os clocks do dia e envia tudo ao ClickUp num clique; o calendário mostra as horas de cada dia, feriados e folgas.

![Meus clocks](docs/imagens/meus-clocks.jpg)

### Horas Vendidas x Executadas
Compara vendido, planejado e executado de cada projeto, com alerta por área quando estoura.

![Horas Vendidas x Executadas](docs/imagens/horas-vendidas.jpg)

### Alocação Semanal
A agenda oficial da equipe, com a ocupação de cada dia (sub-alocado, cheio, sobrecarregado).

![Alocação Semanal](docs/imagens/alocacao-semanal.jpg)

### Redistribuir Clocks
Assistente em 5 passos que calcula o peso médio de cada lista e lança a redistribuição no ClickUp.

![Redistribuir Clocks](docs/imagens/redistribuir-clocks.jpg)

---

**Darling Cristiane** · [GitHub](https://github.com/Darlingcris)
