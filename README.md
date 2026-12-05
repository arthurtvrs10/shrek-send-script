# 🎬 Shrek Send Script

## O que é?

Script para mandar mensagens automáticas para golpistas e caloteiros no **WhatsApp Web** e **Instagram Direct Web**. Envia em lote, linha por linha, rápido e sem digitação manual.

---

## 📁 Estrutura do Repositório

| Arquivo | Plataforma |
| :--- | :--- |
| `shrekSendScriptWhatsApp.js` | WhatsApp Web |
| `shrekSendScriptInstagram.js` | Instagram Direct Web |

---

## 📱 Como usar?

### 1. No WhatsApp Web

1. **Acesse o WhatsApp Web:** Abra [web.whatsapp.com](https://web.whatsapp.com) e faça login.
2. **Abra a Conversa:** Selecione o contato para quem quer enviar a mensagem e deixe a conversa aberta.
3. **Abra o Inspetor:** Clique com o botão direito na página e selecione **Inspecionar** (ou aperte `F12` / `Ctrl + Shift + I`).
4. **Vá para o Console:** Procure pela aba **Console** no painel do inspetor.
5. **Copie e Cole o Código:** Copie o código do arquivo `shrekSendScriptWhatsApp.js`, cole no console e aperte `Enter`.
6. **Veja a Mágica Acontecer ✨:** O script vai digitar e enviar cada linha sozinho!

### 2. No Instagram Direct

1. **Acesse o Instagram:** Abra [instagram.com/direct/inbox](https://www.instagram.com/direct/inbox/).
2. **Abra o Chat:** Abra o bate-papo da pessoa.
3. **Abra o Console:** Pressione `F12` e navegue até a aba **Console**.
4. **Copie e Cole o Código:** Copie o código do arquivo `shrekSendScriptInstagram.js`, cole no console e aperte `Enter`.

---

## ⚙️ Ajustar o Tempo de Envio

Por padrão, o script aguarda um tempo seguro entre cada mensagem:

* **WhatsApp:** `250ms` (~0.25 segundos)
* **Instagram:** `600ms` (~0.6 segundos)

Se quiser alterar essa velocidade, procure por esta linha no código:

```javascript
await new Promise(resolve => setTimeout(resolve, 250)); // Troque 250 pelo tempo desejado em ms
