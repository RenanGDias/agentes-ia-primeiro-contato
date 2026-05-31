# Skill: Firecrawl

Esta habilidade descreve o uso da CLI do Firecrawl para realizar buscas e extrações de dados diretamente de páginas web através da ferramenta `terminal`.

## Regras e Comandos da CLI

### 1. Descoberta de Vagas (Busca Web)
Para pesquisar vagas de emprego, utilize o comando `firecrawl search` com a query de busca correspondente e a flag `--json`.

```bash
firecrawl search "vagas [area_de_interesse] [localizacao]" --json
```

**Exemplo:**
```bash
firecrawl search "vagas Frontend Remoto" --json
```

**Retorno Esperado:**
O comando retorna um array JSON de objetos contendo:
- `url`: A URL direta da vaga ou publicação.
- `title`: O título da página ou publicação.
- `description`: O trecho explicativo ou resumo do resultado.
- `metadata`: Metadados adicionais, se disponíveis.

### 2. Detalhes Completos da Vaga (Scrape de Conteúdo)
Para extrair todos os detalhes, requisitos e descrição completa de uma URL de vaga de interesse obtida na busca, utilize o comando `firecrawl scrape` especificando a formatação markdown.

```bash
firecrawl scrape <url> --format markdown
```

**Exemplo:**
```bash
firecrawl scrape "https://exemplo.com/vaga-frontend-react" --format markdown
```

**Diretrizes de Execução:**
- **Foco em Markdown**: Sempre use `--format markdown` para obter textos limpos e estruturados, fáceis de analisar por agentes MoE.
- **Tratamento de Erros**: Se o comando falhar (timeouts, bloqueios, indisponibilidade da rede), registre o erro e use os dados do resultado da busca inicial como fallback para evitar que a execução seja interrompida.
- **Evitar Abuso de Requisições**: Faça o scrape apenas de URLs de alta relevância (até 5 vagas de melhor correspondência) para otimizar o tempo e cota de uso da API.
- **Fallback de Rede**: Se a CLI falhar consistentemente ou reportar falta de chaves, verifique se `FIRECRAWL_API_KEY` está devidamente exportada ou configurada no ambiente. Se persistir, o uso de `curl` ou `wget` estruturado pode ser adotado excepcionalmente como recuperação secundária.
