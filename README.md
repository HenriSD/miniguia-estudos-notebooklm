# Miniguia de Estudos: Engenharia de Prompts 

Repositório criado para o desafio de projeto da DIO, utilizando o NotebookLM para criar um ecossistema de aprendizagem sobre como interagir com LLMs.

##  Contexto e Objetivos
O objetivo deste caderno é dominar as técnicas de estruturação de comandos para modelos de linguagem (LLMs), visando respostas mais precisas, criativas e úteis no dia a dia profissional.

##  Curadoria de Fontes
As fontes utilizadas no NotebookLM foram:
* *OpenAI Prompt Engineering Guide* (Documentação oficial).
* *Learn Prompting* (Guia open-source de técnicas avançadas).
* *Papers de Pesquisa sobre Chain-of-Thought (CoT)*.

##  Engenharia de Prompts e "Cicatrizes" (O que aprendi)

### O teste do "Contexto Faltante"
* **Prompt inicial:** "Como fazer um bom prompt?"
* **Resposta da IA:** Deu dicas genéricas (seja claro, seja específico).
* **Cicatriz (Ajuste):** Percebi que sem um framework, a resposta variava muito. 
* **Prompt Refinado (Framework Persona-Contexto-Tarefa):** "Atue como um Engenheiro de IA Sênior. Com base nas fontes, crie um checklist de 5 pontos para validar se um prompt está bem estruturado antes de ser enviado."
* **Resultado:** A IA passou a usar termos técnicos das fontes, como 'Few-shot prompting' e 'Delimitadores'.

##  Miniguia de Estudo (Consolidado)

###  Resumo Estruturado
A Engenharia de Prompts não é "mágica", mas sim a arte de reduzir a ambiguidade. Os pilares principais são:
1. **Atribuição de Papel (Role):** Definir quem a IA deve ser (ex: "Aja como um historiador").
2. **Contexto:** Fornecer dados de fundo.
3. **Instruções Claras:** Usar verbos de ação.
4. **Formato de Saída:** Definir se quer em JSON, Tabela, Markdown ou Lista.

###  Glossário de Conceitos
* **Zero-Shot:** Pedir algo sem dar exemplos prévios.
* **Few-Shot:** Dar 2 ou 3 exemplos do formato desejado antes de pedir a resposta.
* **Chain-of-Thought (CoT):** Pedir para a IA "pensar passo a passo" antes de concluir.
* **Temperature:** Parâmetro que define a criatividade vs. previsibilidade da resposta.

###  Prompts Reutilizáveis para Revisão
* "Analise o prompt abaixo e sugira melhorias para torná-lo menos ambíguo: [COLE SEU PROMPT]"
* "Crie um cenário de teste complexo para aplicar a técnica de Chain-of-Thought."
