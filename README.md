# 🌤️ Telegram Weather Bot - n8n

Este projeto é um chatbot para Telegram desenvolvido no n8n que informa a temperatura atual de cidades brasileiras. O bot recebe o nome da cidade e o estado, consulta a API do OpenWeather e retorna uma resposta curta, clara e amigável.

## 🚀 Descrição do Chatbot
O chatbot foi projetado para ser intuitivo e resiliente, seguindo os requisitos técnicos do desafio:
- **Tratamento de Entrada Inteligente**: O nó `padronizaLocalidade` utiliza expressões regulares (Regex) para remover acentos e eliminar espaços extras entre a cidade e o estado (ex: transforma "São Paulo, SP" em "sao paulo,sp").
- **Localização Garantida**: O fluxo adiciona automaticamente o sufixo `,br` à consulta para garantir que a busca seja restrita ao território nacional.
- **Camada de IA (Enriquecimento)**: Integração com Google Gemini para gerar respostas naturais com emojis.
- **Arquitetura de Resiliência**: Sistema de fallback automático para garantir que o bot responda mesmo se a API de IA falhar.

## 📥 Passos para Importar o Workflow
1. No seu n8n, clique em **Workflows** > **Add Workflow**.
2. No menu superior direito (`...`), selecione **Import from File**.
3. Escolha o arquivo `workflow-chatbot-telegram.json` presente neste repositório e salve.

## 🔐 Configuração de Credenciais

Para o funcionamento pleno do bot, configure as seguintes chaves no n8n:

### 1. OpenWeather (API)
- **Onde obter**: [OpenWeatherMap API](https://openweathermap.org/api).
- **Configuração**: No nó `obtem clima`, insira sua chave no parâmetro `appid`. 
*Nota: Para produção, recomenda-se o uso da variável de ambiente `OPENWEATHER_API_KEY`.*

### 2. Telegram (Credencial Nativa)
- **Tipo**: Telegram API.
- **Configuração**: No n8n, crie uma credencial chamada `TELEGRAM_BOT_TOKEN` e insira o Token gerado pelo @BotFather. Vincule-a ao nó `Telegram Trigger` e aos nós de resposta.

### 3. Google Gemini (Opcional & IA)
Este workflow utiliza o **Google Gemini 1.5 Flash** para humanizar as interações.
- **Localização do Nó**: O nó chamado `Humaniza resposta` está posicionado estrategicamente após o nó `Estrutura Fallback`.
- **Como Ativar**: 
    1. Obtenha sua API Key no [Google AI Studio](https://aistudio.google.com/).
    2. No n8n, vá em **Credentials** > **Add Credential** > **Google Gemini API**.
    3. Cole sua chave e salve. No fluxo, abra o nó `Humaniza resposta` e selecione esta credencial.
- **Funcionamento do Fallback**: O nó Gemini está configurado com a opção **"Continue On Fail"**. Se a credencial não for inserida ou a API falhar, o fluxo seguirá para o nó `Mensagem de FallBack - Forma Gratuita`, utilizando a resposta técnica gerada pelo nó de código JavaScript.

## ⚡ Como Executar e Testar
1. Certifique-se de que o workflow está **Ativo** (botão no canto superior direito).
2. No Telegram, envie para o bot o nome da **Cidade e o Estado**.
3. **Exemplos de teste**: 
   - `São Paulo, SP`
   - `Curitiba, PR`
   - `Fortaleza, CE`
4. **O que esperar de retorno**:
   - **Com IA Ativa**: Uma mensagem simpática como: *"Olá! Em Curitiba o céu está limpo e faz 18°C. Tenha um excelente dia! ☀️"*
   - **Via Fallback (Sem IA)**: Uma resposta direta: *"🌤️ A temperatura em Curitiba é de 18°C."*
   - **Erro de localidade**: Se a cidade não for encontrada, o bot orientará o uso do formato `Cidade,UF`.
