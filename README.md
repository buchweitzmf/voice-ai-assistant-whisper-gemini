🤖 Assistente de Voz Inteligente: Whisper + Gemini + gTTS
Este repositório contém o Desafio de Projeto da DIO (Digital Innovation One), focado na integração de tecnologias de Speech-to-Text (STT), Processamento de Linguagem Natural (LLM) e Text-to-Speech (TTS).

O projeto original foi atualizado e aprimorado para utilizar as tecnologias mais recentes (versões de 2025/2026), garantindo maior performance e acesso gratuito.

🚀 Melhorias Implementadas (Diferenciais)
Diferente da versão original do desafio, esta implementação traz:

Modernização da LLM: Migração da API Legada da OpenAI (v0.28) para o Google Gemini 1.5/2.5 Flash, utilizando uma arquitetura de detecção automática de modelos disponíveis.

Whisper Local: Utilização do modelo Whisper (OpenAI) rodando diretamente no ambiente do Google Colab para transcrição de áudio com alta precisão.

Resiliência de Código: Implementação de tratamento de erros para dispositivos de áudio e automação na seleção de modelos de IA, evitando erros comuns de "Model Not Found".

🛠️ Tecnologias Utilizadas
Python: Linguagem base do projeto.

OpenAI Whisper: Reconhecimento de fala e transcrição (Speech-to-Text).

Google Gemini API: "Cérebro" da IA para gerar respostas contextuais.

gTTS (Google Text-to-Speech): Sintetização de voz para a resposta final.

IPython Display: Para interface de áudio e interação no notebook.

📋 Como Funciona o Fluxo?
Entrada: O usuário grava um áudio diretamente no navegador (Google Colab).

Transcrição: O Whisper converte o áudio (.wav) em texto.

Processamento: O texto é enviado ao Gemini, que gera uma resposta inteligente.

Saída: O gTTS converte a resposta em áudio e o reproduz automaticamente.

⚙️ Como Executar
Clone este repositório.

Abra o arquivo .ipynb no Google Colab.

Obtenha uma chave de API gratuita no Google AI Studio.

Substitua a variável GOOGLE_API_KEY pela sua chave.

Execute as células em ordem.
