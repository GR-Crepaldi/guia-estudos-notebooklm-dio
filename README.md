# 📚 Caderno Temático no NotebookLM: Framework Scrum e Metodologias Ágeis

## 🎯 Contexto e Objetivos
Este repositório foi desenvolvido como entrega do projeto prático da **DIO (Digital Innovation One)**, com o objetivo de consolidar e organizar o conhecimento sobre o **Framework Scrum**. Utilizando o **Google NotebookLM** como ferramenta de aprendizagem ativa, este caderno de estudos visa aprofundar os conceitos de agilidade, papéis, eventos e artefatos, além de estruturar um material de consulta rápida e revisão eficiente para o dia a dia do desenvolvimento de software.

---

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM e garantir uma base sólida de conhecimento, foram selecionadas e integradas as seguintes fontes de dados:

1.  **Scrum.PDF (Material Teórico Principal):** Guia completo abordando desde o Manifesto Ágil de 2001, fundamentos, os 3 pilares empíricos, até os radiadores de informação e ferramentas visuais.
2.  **Papéis Fundamentais do Scrum:** Documentação detalhada sobre as atribuições do Product Owner (PO), Scrum Master (SM) e do Time de Desenvolvimento.
3.  **Perguntas sobre Metodologias Ágeis e Scrum / Socrative SCRUM:** Simulados práticos contendo 15 questões conceituais reais extraídas e respondidas para validar o entendimento prático das regras do framework.
4.  **Scrum - Aprenda em 9 minutos & Dicionário do Programador:** Transcrições de conteúdos dinâmicos e audiovisuais focados em simplificar termos técnicos do dialeto Scrum e contextualizar cenários complexos vs. caóticos.

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante as sessões de estudo com a IA do NotebookLM, o foco foi extrair explicações didáticas e estruturar revisões. Abaixo estão documentados os testes e os aprendizados desse processo de engenharia de prompts.

### 🧪 Caso 1: Análise e Justificativa de Simulados
* **Prompt Inicial:** *"Explique as questões do questionário que te mandei."*
* **Resultado/Dificuldade:** A IA tendeu a dar respostas curtas ou acabou pulando questões devido à limitação de saída de caracteres, gerando um texto incompleto.
* **Ajuste de Prompt (Solução):** Foi criado um prompt dividindo a tarefa por blocos e definindo regras rígidas de saída: *"Com base nas fontes anexadas (como 'Socrative SCRUM'), aja como um especialista e explique de forma clara e objetiva o porquê de cada resposta correta. Caso o texto fique muito longo, divida a explicação de 1 a 5 e aguarde meu comando de continuar."*

### 🧪 Caso 2: Geração de Roteiro e Resumos de Áudio
* **Prompt Inicial:** *"Me dá um resumo do conteúdo para eu estudar ouvindo."*
* **Resultado/Dificuldade:** O chat tentou descrever o texto, mas não captou o formato dinâmico que a ferramenta de *Audio Overview* (Podcasts do NotebookLM) exige.
* **Ajuste de Prompt (Solução):** O prompt foi refinado para guiar os parâmetros de voz no painel do Studio: *"Faça um resumo de 8 minutos cobrindo detalhadamente o Manifesto Ágil, os 3 pilares, os 3 papéis (PO, SM, Time), os 5 eventos, os 3 artefatos e os radiadores de informação como Kanban, Burn Down e o calendário Niko-Niko."*

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📝 Resumos Estruturados do Assunto

#### 1. Fundamentos e os 3 Pilares do Empirismo
O Scrum é um framework projetado para gerenciar projetos complexos onde os requisitos e as tecnologias são adaptativos e mutáveis. Sua base sustenta-se em três pilares:
* **Transparência:** Todos os membros têm conhecimento visível dos processos e do andamento.
* **Inspeção:** Avaliação constante do que está sendo construído (nos eventos diários e revisões).
* **Adaptação:** Capacidade de ajustar o produto e o processo rapidamente para corrigir desvios.

#### 2. Os 3 Papéis (The Scrum Team)
* **Product Owner (PO):** Ponto focal único. Responsável por maximizar o valor do produto e gerenciar/ordenar o *Product Backlog* conforme as necessidades de negócio.
* **Scrum Master (SM):** Líder servidor e coach. Garante que o framework seja compreendido, protege o time de interferências externas e foca na remoção de impedimentos.
* **Time de Desenvolvimento:** Equipe multidisciplinar e auto-organizável. É o único que pode alterar ou trabalhar no *Sprint Backlog* para gerar um incremento real.

#### 3. Artefatos Oficiais vs. Radiadores de Informação
* **Product Backlog:** Lista mestre com tudo o que o produto necessita, ordenada por valor.
* **Sprint Backlog:** Conjunto de itens selecionados para a Sprint atual junto com o plano de entrega.
* **Incremento:** Funcionalidade pronta, testada e usável que atende à Definição de Pronto (*Definition of Done - DoD*).
* **Radiadores Visuais:** Ferramentas complementares de transparência como o **Quadro Kanban**, o **Gráfico Burn Down** (predição de progresso no tempo) e o **Calendário Niko-Niko** (rastreamento visual do humor e clima do time).

### 📕 Glossário de Conceitos-Chave
* **Timebox:** Período de tempo máximo e fixo definido para a realização de um evento (ex: a Sprint possui timebox de 2 a 4 semanas; a Daily de até 15 minutos).
* **Grooming / Refinamento:** Atividade de atualização, detalhamento e estimativa dos itens do Product Backlog.
* **Sprint Review:** Reunião ao fim da Sprint para inspecionar o incremento do produto e adaptar o Product Backlog com feedbacks de stakeholders.
* **Sprint Retrospective:** Evento focado na inspeção do *processo* e das relações humanas, coletando lições aprendidas para melhoria contínua da equipe.

### 🔄 Prompts Reutilizáveis para Revisão futura
Copie e cole estes comandos no chat do NotebookLM para simular testes e revisar:

1.  > *"Aja como um examinador de certificação Scrum. Com base exclusivamente nas minhas fontes, gere um simulado inédito de 5 questões de múltipla escolha focadas nas regras de gerenciamento do Sprint Backlog, trazendo as respostas justificadas no final."*
2.  > *"Gere um resumo executivo em tópicos curtos comparando os objetivos principais e os participantes obrigatórios da Sprint Review versus a Sprint Retrospective."*

---
🎨 Desenvolvido por Gabriel Crepaldi para o Desafio de Projeto da DIO.
