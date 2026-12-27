# Administração do Quiz UFV

## Regras do jogo

- 10 níveis.
- 20 perguntas por tentativa de nível.
- 8 alternativas por pergunta (A–H).
- Cada resposta correcta vale 5 pontos.
- São necessárias pelo menos 10 respostas certas em 20 para avançar.
- Os pontos acumulam-se no ranking geral, mesmo quando o participante não passa de nível.
- O servidor guarda as respostas e o progresso; actualizar a página não reinicia a tentativa.

## Configurar as chaves

No Supabase, abre o projecto **UFV Quiz Online** e vai a **Edge Functions → Secrets**. Adiciona:

- `GEMINI_API_KEY`: a chave da API Gemini.
- `QUIZ_ADMIN_TOKEN`: um token aleatório e privado com pelo menos 20 caracteres.

Não coloques estas chaves no HTML, no JavaScript do navegador, no GitHub ou numa conversa. As chaves são usadas apenas pela função de geração no servidor.

## Gerar o banco de perguntas

Endpoint da função:

`https://mrakluarybddunvljwla.supabase.co/functions/v1/quiz-generate-questions`

Exemplo para gerar candidatos do nível 1:

```bash
curl -X POST "https://mrakluarybddunvljwla.supabase.co/functions/v1/quiz-generate-questions" \
  -H "Content-Type: application/json" \
  -H "x-quiz-admin-token: O_TEU_QUIZ_ADMIN_TOKEN" \
  -d '{"level":1,"count":40}'
```

Repete a chamada para os níveis 2 a 10, alterando o valor de `level`.

A função pede ao Gemini perguntas adequadas à dificuldade do nível, pesquisa fontes na Wikipedia e guarda as perguntas na base de dados. As perguntas cuja resposta correcta não aparece no texto consultado ficam em rascunho para revisão; apenas as verificadas são publicadas automaticamente.

Cada nível precisa de pelo menos 20 perguntas verificadas e publicadas para poder iniciar uma tentativa. O banco guarda perguntas de reserva para reduzir repetições quando alguém tenta novamente um nível.

## Páginas

- `passatempo.html`: autenticação, quiz e ranking resumido.
- `ranking-quiz.html`: classificação pública dos participantes.
- `header.html`: ligação para o ranking no menu do site.
