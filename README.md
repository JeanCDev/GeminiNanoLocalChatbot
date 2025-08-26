## 🚀 Chrome AI API (Gemini Nano) – Setup & Exemplo

Este guia mostra como ativar e usar o modelo de IA local (Gemini Nano) integrado no Google Chrome Canary, para rodar prompts direto no navegador, sem servidor externo.

## ⚙️ Pré-requisitos

- Google Chrome Canary atualizado (versão 141+).
- Windows, Linux ou MacOS.
- Espaço em disco (~1 GB) para o modelo local.

## 🔧 Configuração
1. Ativar as flags
- Abra chrome://flags e habilite:
- Prompt API for Gemini Nano
- Prompt API for Gemini Nano with Multimodal Input
- Summarization API for Gemini Nano
- Writer API for Gemini Nano
- Rewriter API for Gemini Nano
- Optimization guide on device → Enabled BypassPerfRequirement
2. Reinicie o navegador.
3. Baixar o modelo local
- Acesse chrome://components/.
- Procure Optimization Guide On Device Model.
- Clique em Check for update até baixar (pode demorar).
4. Servir o projeto em localhost
- A API só funciona em origens seguras (https:// ou http://localhost).
- Não abra arquivos direto com file://.

## 💻 Exemplo de uso – Chatbot básico

Crie um arquivo index.html e cole:

```html
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <title>Chatbot IA Local</title>
</head>
<body>
  <h1>🤖 Chatbot Gemini Nano</h1>

  <form onsubmit="iaRequest(event)">
    <input type="text" id="iaPromptInput" placeholder="Digite sua pergunta..." size="50" />
    <button type="submit">Enviar</button>
  </form>

  <pre id="response"></pre>

  <script>
    // Verifica disponibilidade a cada 500ms
    setInterval(async () => console.log(await LanguageModel.availability()), 500);

    async function iaRequest(e) {
      e.preventDefault();
      const promptText = document.getElementById('iaPromptInput').value;

      // Cria sessão de IA
      const ai = await LanguageModel.create({
        expectedInputLanguages: ["pt"],
        monitor(m) {
          m.addEventListener('downloadprogress', async (e) => {
            console.log(`Downloaded ${e.loaded * 100}%`);
          });
        },
      });

      console.log("Sessão:", ai);

      // Executa prompt
      const result = await ai.prompt(promptText);
      console.log("Resposta:", result);

      // Mostra resposta na tela
      document.getElementById('response').innerText = result;
      return result;
    }
  </script>
</body>
</html>
```

Agora você tem um chatbot 100% local rodando dentro do Chrome com o Gemini Nano, sem servidor externo ou API paga.