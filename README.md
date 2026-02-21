🤖🌡️ Telegram Chatbot - Temperatura (n8n)

Workflow desenvolvido no n8n que recebe uma mensagem via Telegram no
formato:

    Cidade,UF

Exemplo:

    Santos,SP

------------------------------------------------------------------------

⚙️ Funcionamento

1️⃣ Telegram Trigger recebe a mensagem do usuário.

2️⃣ Code Node normaliza o texto: - Remove espaços extras
- Capitaliza o nome da cidade
- Converte o estado para maiúsculo
- Adiciona automaticamente ,BR

3️⃣ 🤖 (Opcional) AI Agent (Gemini) corrige erros leves de digitação.

4️⃣ 🌍 HTTP Request consulta a API do OpenWeather.

5️⃣ 🌡️ Retorna a temperatura atual em °C.

6️⃣ ❌ Em caso de erro, retorna mensagem informando cidade inválida.

------------------------------------------------------------------------

🔌 APIs Utilizadas

-   📲 Telegram Bot API
-   🌦️ OpenWeather API
-   🧠 Google Gemini (opcional)

------------------------------------------------------------------------

🔑 Credenciais Necessárias

-   🔐 Telegram Bot Token
    -   Criar credencial com o nome exato:

        TELEGRAM_BOT_TOKEN
-   🔐 OpenWeather API Key
    -   Criar credencial com o nome exato:

        OPENWEATHER_API_KEY
-   🔐 Google Gemini API Key (opcional)

------------------------------------------------------------------------

📥 Importação

1.  Importar o arquivo do workflow (.json) no n8n
2.  Associar as credenciais necessárias
3.  Ativar o workflow

------------------------------------------------------------------------

▶️ Exemplo de Uso

Entrada:

    Santos,SP

Saída:

    🌤️ A temperatura em Santos é de 28°C.

------------------------------------------------------------------------

🛡️ Observações

-   Nenhuma credencial está incluída no JSON exportado.
-   O workflow continua funcionando mesmo sem IA configurada.
-   Estrutura preparada para avaliação acadêmica.

------------------------------------------------------------------------

💡 Projeto desenvolvido para fins acadêmicos (Pós‑Graduação).
