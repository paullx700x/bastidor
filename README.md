# Bastidor

Observabilidade para agentes de IA: timeline de execução, chamadas de ferramentas, latência, tokens reportados, erros e cancelamento.

## Modos

### Demo local
Funciona sem modelo e sem custo. Executa ferramentas reais locais (calculadora e relógio) em um fluxo determinístico para demonstrar a UI e a instrumentação.

### Modelo conectado
Aceita um endpoint **OpenAI-compatible** como Ollama, LM Studio, vLLM ou uma API opcional. O app implementa um loop de tool calling com até 5 rodadas.

## Ferramentas
- `calculator`
- `clock`
- `echo`

A chave opcional não é persistida. Para modelos locais, o servidor precisa permitir CORS para a origem da página. O identificador do modelo é configurável e depende do runtime/provedor usado.
