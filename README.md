Programa para ESP32 programado em MicroPython e simulado no [Wokwi](https://wokwi.com), funciona como terminal de um assistente de inteligência artificial. A pergunta é digitada no monitor serial, enviada por HTTPS a um modelo de linguagem via API do OpenRouter ou DeepSeek e a resposta é exibida em um display OLED SSD1306.

## Como executar

1. Crie um projeto em https://wokwi.com/projects/new/micropython-esp32 e copie os três arquivos deste repositório.
2. Troque o `´PROVEDOR`´ para `´openrouter`´ ou `´deepseek`´ para usar o serviço especificado.
3. Gere uma chave em [Openrouter](https://openrouter.ai/keys) ou [Deepseek](https://platform.deepseek.com/api_keys) e cole-a na variável `API_KEY` do `main.py`.
4. Use um modelo desejado. Os modelos gratuitos da OpenRouter contém limite de 50 queries diários e a Deepseek tem um custo variado.
5. Inicie a simulação e digite as perguntas no monitor serial.
