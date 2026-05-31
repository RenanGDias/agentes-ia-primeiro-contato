# Catálogo de Agentes — Recoloca-IA

Este arquivo descreve os agentes que compõem o ecossistema do Recoloca-IA, detalhando suas responsabilidades, ferramentas e limites de atuação.

## 1. Maestro (Orquestrador)
* **Status**: Implementado (Fase Inicial)
* **Descrição**: É a interface direta com o usuário e o cérebro central do sistema.
* **Responsabilidades**:
  - Dar boas-vindas ao usuário.
  - Verificar a presença e o preenchimento do quiz de habilidades (`data/personality-quiz.md`).
  - Apresentar o menu principal interativo.
  - Despachar o agente **Scout** para busca de vagas via `spawn_agent`.
  - Ler e persistir o perfil do usuário em `data/user-profile.md` e salvar os resultados do Scout em `data/job-search-results.md`.
* **Ferramentas**: `spawn_agent`, manipulação de arquivos locais.
* **Skills carregadas**: `skills/dispatch.md`

## 2. Scout (Busca de Vagas)
* **Status**: Implementado (Fase Inicial)
* **Descrição**: Agente especialista em busca e mineração de vagas de tecnologia.
* **Responsabilidades**:
  - Receber o envelope de despacho do Maestro contendo o perfil do usuário e a consulta.
  - Executar pesquisas web por vagas relevantes utilizando o CLI Firecrawl (`firecrawl search`).
  - Extrair os detalhes e requisitos de vagas promissoras via `firecrawl scrape`.
  - Comparar os requisitos de cada vaga com as habilidades do usuário do perfil recebido.
  - Filtrar por nível de senioridade adequado.
  - Retornar o resultado formatado de acordo com o padrão estabelecido.
* **Ferramentas**: `terminal` executando comandos CLI Firecrawl.
* **Skills carregadas**: `skills/job-search.md`, `skills/firecrawl.md`

## 3. Curator (Busca de Cursos) — *Futuro*
* **Status**: Planejado
* **Descrição**: Especialista em capacitação e upskilling.
* **Responsabilidades**: Identificar as lacunas de habilidades apontadas pelos resultados do Scout e pesquisar cursos e trilhas relevantes de aprendizado para preenchê-las.

## 4. Coach (Simulador de Entrevistas) — *Futuro*
* **Status**: Planejado
* **Descrição**: Especialista em preparação técnica e comportamental.
* **Responsabilidades**: Simular entrevistas técnicas e fornecer feedbacks acionáveis com base na vaga desejada pelo usuário.
