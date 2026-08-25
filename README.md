# Bastidor

Observabilidade para agentes de IA com **execução real apenas**: timeline de requisições, chamadas de ferramentas, latência medida, tokens reportados pelo provedor, erros e cancelamento.

## Conexão

O Bastidor exige um endpoint **OpenAI-compatible** real, como Ollama, LM Studio, vLLM ou uma API remota opcional. Não existe modo de demonstração nem resposta simulada.

O botão **Testar** consulta `/models`. A execução usa `/chat/completions` e implementa um loop de tool calling com até 5 rodadas.

## Ferramentas reais

- `calculator`: calcula uma expressão aritmética validada localmente;
- `clock`: lê a data e hora atuais do dispositivo;
- `echo`: devolve exatamente o texto recebido.

A chave opcional fica somente em memória e não é persistida. Para modelos locais, o servidor precisa permitir CORS para a origem da página.

Se não houver modelo, endpoint, CORS ou conectividade válidos, a interface mostra o erro real em vez de fabricar uma execução.