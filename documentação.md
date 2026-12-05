# Contexto e Objetivo
Atue como um Engenheiro de Software Sênior especialista em Azure AI Foundry. Preciso implementar a integração de um assistente virtual para um hotel que responde dúvidas com base em documentos internos.

# Arquitetura (Percepção -> Raciocínio -> Ação)
Estruture o código seguindo exatamente este fluxo:
1. **Percepção:** Receber o input do usuário (`content`) e adicioná-lo como uma mensagem dentro de uma sessão ativa (`thread`).
2. **Raciocínio:** Executar o agente no Azure AI Foundry para buscar a resposta na base de conhecimento do hotel (`create_and_process`).
3. **Ação:** Listar as mensagens atualizadas (`messages.list`), extrair a última resposta gerada pelo assistente e exibi-la ao usuário.

# Configurações da API
- **Project Endpoint:** `https://kaikmartins-9837-resource.services.ai.azure.com/api/projects/kaikmartins-9837`
- **Formato esperado da mensagem (Payload):**
```json
{
  "role": "user",
  "content": "Qual o horário do check-in?"
}
