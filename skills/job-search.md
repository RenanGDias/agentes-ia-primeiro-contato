# Skill: Job Search

Esta habilidade capacita o agente Scout a realizar o ciclo completo de busca, raspagem, análise e correspondência de vagas de emprego baseando-se no perfil do usuário e utilizando a CLI do Firecrawl.

## Fluxo de Operação do Scout

### 1. Descoberta de Vagas (Busca Inicial)
Execute o comando de pesquisa através da ferramenta `terminal` utilizando a área de interesse e localização obtidas do perfil do usuário:

```bash
firecrawl search "vagas [area_de_interesse] [localizacao]" --json
```

**Análise do JSON Retornado:**
O Firecrawl retornará uma lista de objetos. Cada objeto possui campos como `url`, `title` e `description`. O Scout deve selecionar até 5 links promissores para detalhar. Se a busca inicial retornar vazia, o Scout deve tentar termos de busca alternativos ou mais amplos (ex: omitir a localização física caso seja remota) antes de desistir.

### 2. Detalhes de Requisitos (Scrape Individual)
Para cada vaga pré-selecionada, execute o comando de scrape para capturar os requisitos completos:

```bash
firecrawl scrape <url> --format markdown
```

**Regras de Falha de Scrape:**
- Se o comando de scrape falhar ou der timeout para uma URL, use o título e a descrição contidos no resultado do `firecrawl search`.
- Registre a falha do scrape internamente, mas continue processando as outras vagas da lista.

### 3. Extração e Análise de Dados da Vaga
Para cada vaga identificada, extraia as seguintes informações estruturadas:
- **Título**: Nome do cargo.
- **Empresa**: Identificada a partir da URL, do título ou do corpo do texto.
- **Localização**: Cidade, estado ou indicação de vaga Remota.
- **Link**: A URL de origem da vaga.
- **Habilidades Requeridas**: Identificar termos técnicos (linguagens, frameworks, ferramentas, metodologias) citados na descrição ou requisitos da vaga.

### 4. Filtragem por Nível de Experiência
- O Scout deve examinar se o título ou o texto da vaga menciona requisitos de senioridade (Júnior, Pleno, Sênior).
- Priorize vagas que correspondam ao nível de experiência do usuário (descrito em `data/user-profile.md`).
- Se não houver vagas suficientes no nível exato do usuário, o Scout deve selecionar vagas de níveis adjacentes, adicionando uma nota explícita sobre a discrepância (ex: "Nota: Vaga Sênior, recomendável para perfil Pleno em transição").

### 5. Correspondência de Habilidades (Skills Matching)
Compare as habilidades requeridas pela vaga com as habilidades atuais do usuário (de `data/user-profile.md`):
- Use comparação de strings simples, insensível a maiúsculas/minúsculas (ex: "react" corresponde a "React").
- Identifique as **habilidades correspondentes** (presentes no perfil do usuário e exigidas na vaga).
- Identifique as **habilidades em falta** (exigidas na vaga mas não listadas no perfil do usuário).
- Calcule a proporção de correspondência (ex: "3 de 5 habilidades correspondem").

---

## Formato de Dados da Resposta (Response Envelope)

A saída final retornada ao Maestro deve obrigatoriamente seguir a seguinte estrutura de dados (sem tabelas markdown, utilizando listas numeradas e pares chave-valor):

```
1. titulo: [título da vaga]
   empresa: [nome da empresa]
   localizacao: [cidade ou Remoto]
   link: [URL]
   habilidades_correspondentes: [habilidade1, habilidade2]
   habilidades_faltantes: [habilidade3, habilidade4]
   contagem_correspondencia: [X de Y habilidades correspondem]

2. titulo: [título da vaga 2]
   ...
```

---

## Tratamento de Erros

- **Sem conexões / Erro de Chave**: Se o Firecrawl falhar sistematicamente (retornando erros de API, chaves ausentes ou problemas de rede), use o fallback para `curl` ou simulação amigável informando o erro exato na seção de erros da resposta e pare a execução.
- **Nenhum resultado**: Se nenhum resultado for encontrado, indique explicitamente no retorno do envelope para o Maestro que zero vagas foram encontradas.
