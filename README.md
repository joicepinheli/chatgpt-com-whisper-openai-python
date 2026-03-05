# Assistente de Voz Multi-Idiomas com Whisper e ChatGPT

Este projeto demonstra como criar um **assistente de voz inteligente** capaz de reconhecer fala em múltiplos idiomas usando o modelo **Whisper** da OpenAI e gerar respostas contextuais com o **ChatGPT**.

---

## 🎯 Objetivo
- Reconhecer fala em diferentes idiomas.  
- Transcrever o áudio para texto com Whisper.  
- Gerar respostas inteligentes usando ChatGPT.  
- Converter a resposta em áudio sintetizado para interação natural.  

---

## 🛠️ Tecnologias Utilizadas
- **Python 3**  
- **Google Colab** (ambiente de execução)  
- **OpenAI Whisper** (reconhecimento de fala)  
- **ChatGPT API** (geração de texto)  
- **Bibliotecas auxiliares**:
  - `openai`  
  - `gtts` ou `pyttsx3` (síntese de voz)  
  - `IPython.display` (para reprodução de áudio no notebook)  

---

## 🚀 Como Executar
1. Abra o notebook no Google Colab ou diretamente no GitHub:  
   [Assistente de Voz Multi-Idiomas](assistente_de_voz_multi_idiomas_com_whisper_e_chatgpt.ipynb)

2. Instale as dependências necessárias:
   ```bash
   !pip install openai gtts
