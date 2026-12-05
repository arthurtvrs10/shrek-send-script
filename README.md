🎬 Shrek Send Script

🤔 O que é?

Script para mandar mensagens automáticas para golpista e caloteiro no WhatsApp Web e Instagram Direct. Envia em lote, linha por linha, rápido e sem digitação manual.

📁 Estrutura do Repositório

Arquivo

Plataforma

shrekSendScriptWhatsApp.js

WhatsApp Web

shrekSendScriptInstagram.js

Instagram Direct Web

📱 Como usar?

1. No WhatsApp Web

Acesse o WhatsApp Web: Abra web.whatsapp.com e faça login.

Abra a Conversa: Selecione o contato para quem quer enviar a mensagem e deixe a conversa aberta.

Abra o Inspetor: Clique com o botão direito na página e selecione "Inspecionar" (ou aperte F12 / Ctrl + Shift + I).

Vá para o Console: Procure pela aba "Console" no painel do inspetor.

Copie e Cole o Código: Copie o código do arquivo shrekSendScriptWhatsApp.js, cole no console e aperte Enter.

Veja a Mágica Acontecer ✨: O script vai digitar e enviar cada linha sozinho!

2. No Instagram Direct

Acesse o Instagram: Abra instagram.com/direct/inbox.

Abra o Chat: Abra o bate-papo da pessoa.

Abra o Console: Pressione F12 e navegue até a aba Console.

Copie e Cole o Código: Copie o código de shrekSendScriptInstagram.js, cole no console e aperte Enter.

⚙️ Ajustar o Tempo de Envio

Por padrão, o script aguarda um tempo seguro entre cada mensagem:

WhatsApp: 250ms (~0.25 segundos)

Instagram: 600ms (~0.6 segundos)

Se quiser alterar essa velocidade, procure por esta linha no código:

await new Promise(resolve => setTimeout(resolve, 250)); // Troque 250 pelo tempo desejado

Exemplos de ajuste:

500 = meio segundo entre mensagens

1000 = 1 segundo entre mensagens

2000 = 2 segundos entre mensagens

💡 Dica: Quanto maior o número, mais lento fica, mas mais seguro é. No Instagram, recomendamos manter acima de 500ms para evitar bloqueios temporários.

📝 Mudando o Texto

No final dos arquivos você encontrará a chamada com a variável meuTexto:

const meuTexto = `
Seu texto ou roteiro gigante aqui...
Cada linha vira uma mensagem separada!
`;

É aí que você cola o texto que quiser (como o roteiro completo do Shrek).

⚠️ Cuidado!

NÃO ACELERE DEMAIS — Pode acionar os robôs anti-spam do WhatsApp ou Instagram e bloquear sua conta.

TESTE PRIMEIRO — Mande para uma conversa de teste ou para você mesmo antes.

USE COM RESPONSABILIDADE — Não é spam, é justiça! 😄

Boa sorte! 🎬