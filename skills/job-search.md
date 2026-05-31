# Habilidades de Busca de Vagas

## Comandos Firecrawl
- Descoberta: `firecrawl search "vagas [area_de_interesse] em [localizacao]" --json`
- Detalhes: `firecrawl scrape <url> --format markdown`

## Análise de Resultados
1. O resultado da busca retorna JSON. Analise os campos `url`, `titulo`, `descricao`, `cargo`.
2. Para cada vaga relevante, execute o scrape da `url` para obter os requisitos detalhados.

## Comparação de Habilidades
1. Extraia a lista de habilidades do arquivo `data/user-profile.md`.
2. Compare com as habilidades requeridas na descrição da vaga (case-insensitive).
3. Liste:
   - `habilidades_correspondentes`: [lista]
   - `habilidades_faltantes`: [lista]
   - `contagem_correspondencia`: [X de Y]

## Filtragem por Nível
- Priorize vagas que correspondam ao nível do perfil (Júnior, Pleno, Sênior).
- Se não encontrar no nível, inclua vagas de nível adjacente e anote a discrepância.

## Resposta ao Maestro
- Retorne um Envelope de Resposta com:
  - `estado`: [sucesso | erro]
  - `resumo`: [resumo breve]
  - `dados`: [Lista de até 5 vagas formatada]
  - `erros`: [se houver]

## Tratamento de Erros
- Se a busca falhar, reporte o erro exato no campo `erros`.
- Se o scrape falhar, utilize as informações do JSON inicial da busca.
