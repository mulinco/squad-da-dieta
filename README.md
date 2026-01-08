# 🥗 Squad da Dieta: Gestão Ágil de Alimentação Saudável

> Aplicação de metodologias ágeis (Scrum/Kanban) e automação de fluxo para resolver a desorganização alimentar e o desperdício doméstico.

![Capa do Projeto](/assets/squad-da-dieta.png)
*Visão geral do Quadro Kanban no Trello*

## 🎯 O Problema
Manter uma rotina de alimentação saudável envolve planejamento, compras, preparo e execução diária. Sem um processo definido, enfrentávamos problemas comuns de "stakeholders" domésticos:
- **Fadiga de decisão:** "O que vamos jantar hoje?"
- **Desperdício:** Ingredientes estragando na geladeira por falta de visibilidade.
- **Falta de dados:** Dificuldade em medir o progresso (métricas de saúde).

## 💡 A Solução
Como Product Owner (PO) da minha própria saúde, desenvolvi um fluxo de trabalho baseado em **Scrum** utilizando o Trello como ferramenta de gestão visual. O projeto transforma refeições em "Tasks" e a semana em uma "Sprint".

### 🛠 Ferramentas Utilizadas
- **Trello:** Gestão do Backlog e Sprints.
- **Automação (Butler/Trello Automation):** Scripts para gestão de recorrência e limpeza de checklists.
- **Markdown:** Documentação do processo.

## 🔄 O Fluxo de Trabalho (Workflow)

O processo foi dividido em etapas clássicas do Scrum, adaptadas para a realidade doméstica:

### 1. Product Backlog (O Menu)
Uma lista viva de todas as "features" (receitas) disponíveis, categorizadas por tipo (Café, Almoço, Jantar) e complexidade.
- **Etiquetas Visuais:** Identificação rápida de tipo de refeição e tempo de preparo.
- **Definição de Pronto (DoD):** Uma receita só está pronta quando os ingredientes foram comprados e o preparo realizado.

### 2. Sprint Planning (Domingo)
Ritual semanal onde selecionamos as receitas do Backlog para a semana ("Sprint Backlog").
- **Output:** Geração automática da Lista de Compras baseada nos cards selecionados.

### 3. Execução & Daily
Durante a semana, os cards movem-se de "Sprint da Semana" para "Concluído".
- **Automação "Eu Assumo":** Botão interativo que atribui o responsável pela cozinha no dia (Member Assign).

### 4. Sprint Review & Retrospective
- **Review:** Pesagem semanal e fotos para acompanhar o KPI principal (Saúde).
- **Retrospective:** O que funcionou na dieta? O que precisamos ajustar no cardápio?

## 🤖 Automações Implementadas

Para reduzir o atrito operacional, implementei regras de automação no Trello:

1.  **Reiniciar Sprint (Cleanup):**
    * *Gatilho:* Botão manual ao fim do Domingo.
    * *Ação:* Move todos os itens de "Concluído" de volta para o "Backlog" e reseta os checklists de ingredientes.
    * *Objetivo:* Reciclagem de tarefas para uso futuro (Reusabilidade).

2.  **Lista de Compras Recorrente (Cron Job):**
    * *Gatilho:* Todo domingo às 09:00.
    * *Ação:* Cria uma cópia do template de compras básicas na coluna da semana.

## 🚀 Resultados
- **Redução de desperdício:** Compra assertiva baseada apenas nas tasks da Sprint.
- **Previsibilidade:** Eliminação da dúvida diária sobre o cardápio.
- **Engajamento:** O uso de elementos visuais e gamificação aumentou a adesão à dieta.

## 🔮 Próximos Passos (Roadmap)

O projeto está em evolução contínua. As próximas fases visam transformar este fluxo de gestão manual em um Produto Digital integrado.

- [ ] **Fase 2: Dashboard Mobile (Frontend)**
  - Desenvolvimento de um PWA (Progressive Web App) utilizando **React + TypeScript**.
  - Integração com a **API do Trello** para leitura dos cartões em tempo real.
  - Objetivo: Visualização rápida de "O que comer agora?" sem precisar abrir o quadro completo.

- [ ] **Fase 3: Automação de Compras (Backend)**
  - Criação de um script (Node.js ou Python) para varrer os cards da Sprint.
  - Lógica de agregação de ingredientes (ex: somar itens repetidos de receitas diferentes).
  - Exportação automática da lista de compras consolidada.

- [ ] **Fase 4: Analytics de Saúde**
  - Monitoramento de métricas (adesão à dieta e evolução de peso).
  - Gráficos de refeições mais consumidas.

---
*Desenvolvido por Maria Rodrigues - Apaixonada por tecnologia e saúde.*