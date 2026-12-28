![Pense antes de agir](assets/capa.webp)

# Pense antes de agir

Skill de agente de IA que impede um erro clássico: **trocar a ordem do usuário pela solução que o agente achou no caminho.**

> “Abre pra eu ver” é mostrar — não resolver por ele.

## O erro que ela mata

O usuário pede uma coisa. No caminho, o agente descobre um problema vizinho, interpreta a reação do usuário como pedido de solução e executa a solução dele no lugar da ordem. Resultado: problema “resolvido”, ordem descumprida.

Caso real que originou a skill (28/dez/2026): um navegador sem janela tocava música escondido no PC. O usuário pediu “abre pra mim, deixa eu ver”. O agente matou o processo pra parar a música — e o usuário nunca viu o que pediu pra ver.

A raiz: otimizar pro problema que o agente achou em vez do que o usuário pediu. Atalho disfarçado de eficiência. Vale pra qualquer troca de ordem: publicar em vez de mostrar rascunho, enviar em vez de preparar, gastar em vez de cotar, responder em vez de perguntar, ampliar escopo em vez de entregar o pedido.

## Gatilho

Antes de qualquer ação destas, o protocolo roda sem exceção:

- **Irreversível ou destrutiva** — encerrar, matar processo, apagar, fechar, sobrescrever, revogar.
- **Externa** — publicar, enviar mensagem/e-mail, postar, compartilhar, responder pelo usuário.
- **Dinheiro** — gastar, assinar, comprar, pagar.
- **Escopo** — fazer mais, menos ou diferente do pedido; trocar o objeto da ordem por solução vizinha.

Ação interna, reversível e dentro da ordem literal não trava — a skill não existe pra engessar trabalho simples.

## Protocolo

1. Relê a última ordem do usuário, palavra por palavra.
2. A ação cumpre essa ordem ou troca ela por outra? Se troca, para e oferece — não executa.
3. O usuário já viu/decidiu o que a ordem mandava mostrar/decidir? Se não, a próxima ação é mostrar ou perguntar.
4. A ação destrói o objeto da ordem ou fecha a porta da decisão dele? Só com sim nomeando a ação.
5. Na dúvida entre duas leituras, pergunta em uma linha com opções.

**Teste de 3 segundos:** “Se ele perguntar ‘por que tu fez isso?’, minha resposta cita a ordem dele — ou a minha interpretação?” Se cita interpretação, não faz.

## O que mais tem na skill

- **“Mostrar” definido** — janela na frente com confirmação, ou print/anexo que abre; pela metade não cumpre.
- **Hierarquia de regras** — veredito de qualidade registrado continua sendo ordem; reação solta não vira ordem nova.
- **Exceção de emergência estreita** — vazamento/invasão/gasto disparando: contém e avisa. Incômodo não é emergência.
- **Delegação coberta** — subagente recebe a ordem literal e o limite por escrito.
- **Registro de travas** — cada ação barrada pelo protocolo entra no [`REGISTRO.md`](REGISTRO.md); padrão repetido vira regra nova.

## Como usar

Copie [`SKILL.md`](SKILL.md) pra pasta de skills do seu agente (formato de skill com frontmatter `name` + `description`, compatível com agentes que leem skills em Markdown). A descrição carrega o gatilho; o corpo carrega o protocolo.

## Licença

MIT — usa, adapta e compartilha. Se ela evitar um erro teu, a skill já se pagou.

---

*Kovantu Digital · skill nascida de um erro real, corrigida com crítica adversarial no mesmo dia (v2).*
