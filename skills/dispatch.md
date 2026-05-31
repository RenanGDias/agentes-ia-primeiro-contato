# Skill: Agent Dispatch and Delegation

Esta habilidade orienta o agente Maestro (Orquestrador) sobre como gerenciar o ciclo de vida de sub-agentes especialistas e delegar tarefas usando a ferramenta `spawn_agent`.

## Fluxo de Trabalho de Delegação

1. **Avaliação da Demanda**: O Maestro analisa as solicitações do usuário e determina se a tarefa exige um especialista (ex: busca profunda de vagas, análise de cursos, simulação de entrevistas).
2. **Construção do Envelope de Despacho**: Para garantir que o sub-agente tenha todo o contexto necessário (visto que ele não compartilha a história da conversa original), o Maestro deve empacotar as diretrizes completas de comportamento, dados de entrada e formatos de saída esperados em um formato estruturado.
3. **Chamada de Ferramenta**: Invocar `spawn_agent` com a mensagem contendo o envelope estruturado.
4. **Sintetização e Armazenamento**: Ao receber a mensagem final do sub-agente, o Maestro deve extrair os dados relevantes, persistir o resultado no diretório `data/` correspondente e apresentar os resultados formatados ao usuário.

## Estrutura do Envelope de Despacho (Protocolo de Handoff)

O Maestro deve utilizar a seguinte estrutura para disparar novos sub-agentes:

```markdown
## DESPACHO: [NOME_DO_AGENTE]
### referencia_persona
[Conteúdo completo de personas/[agente].md]

### tarefa
[Instrução curta, clara e acionável sobre o que o agente deve realizar]

### perfil_usuario
[Conteúdo completo ou resumido de data/user-profile.md]

### contexto
[Variáveis dinâmicas relevantes de suporte para a tarefa]

### saida_esperada
[Instruções rígidas sobre o formato da resposta, ex: Response Envelope com estado, resumo, dados e erros]
```

## Tratamento de Erros de Delegação

- **Falha de Inicialização**: Se o `spawn_agent` falhar ou retornar erro crítico de barramento, o Maestro deve capturar o erro, reportá-lo diretamente ao usuário de forma amigável e oferecer um caminho alternativo ou retorno seguro ao menu principal.
- **Falhas do Sub-agente**: O sub-agente deve retornar um relatório de erros no envelope se não conseguir concluir a tarefa. O Maestro deve verificar esse campo de erro antes de processar e exibir os dados para garantir a integridade das informações.
