# Skill "dr-contexto-whatsapp" (DR — contexto do casal)

Skill para o Claude que transforma a conversa de WhatsApp de um casal, exportada pelo app **DR**, no
**contexto do casal**: quem é quem, as pessoas em volta, os gatilhos de briga, as áreas da vida e o maior problema
atual. A resposta vem num bloco JSON que o app DR lê de volta.

A skill não guarda nenhuma conversa nem dado de ninguém: são só as instruções.

## Como instalar no claude.ai (web e app)

1. Baixe o arquivo `dr-contexto-whatsapp.zip`.
2. No claude.ai, abra **Configurações** e depois **Capacidades**, e ative as Skills (é preciso ter a execução de
   código ativada).
3. Toque em **Enviar skill** e escolha o .zip.
4. Pronto. Quando o app DR mandar o arquivo `DR-pedido-e-conversa.md`, o Claude usa a skill sozinho.

## Como usar com o app DR

1. No DR, abra **WhatsApp do casal** e toque em **"Levar para o meu Claude"**.
2. No app do Claude, segure a caixa de mensagem, toque em **Colar** (a frase já vem copiada) e envie.
3. Toque em **copiar** no bloco JSON da resposta e volte ao DR. Ele pergunta se quer usar a resposta.

## Regras da skill

O mediador é imparcial: não decide quem tem razão e usa a mesma régua para os dois. Se houver sinais de violência,
ameaça, medo ou controle, o contexto sai marcado com `safetyConcern` e os campos que poderiam ser usados contra quem
está com medo ficam vazios.

## Licença

MIT — pode usar, copiar e adaptar, mantendo o aviso de copyright (veja `LICENSE`).
