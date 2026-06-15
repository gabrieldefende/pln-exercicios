# Exercícios Complementares — PLN

## Objetivo

Reunir notebooks de **prática e consolidação** dos conteúdos da disciplina: redes recorrentes (RNN/LSTM), processamento de voz e síntese de fala (TTS).

## Conteúdo do repositório

| Arquivo / Pasta | Descrição |
|-----------------|-----------|
| `rnn_exercicios.ipynb` | Exercícios de RNN com PyTorch (vocabulário, padding, embeddings) |
| `LSTM.ipynb` | Implementação de LSTM para classificação de discurso de ódio |
| `TarefaPLN/pyttsx3_exercicios.ipynb` | Exercícios de gravação, Whisper, NLU e TTS com pyttsx3 |
| `TarefaPLN/dependencias.ipynb` | Instalação e verificação de dependências do projeto |
| `TarefaPLN/audio.wav` | Áudio de exemplo para testes de transcrição |

## O que foi aprendido

- Reforço de **RNN** e **LSTM** com PyTorch (`Dataset`, `DataLoader`, `BCELoss`)
- Pré-processamento de texto com regex, vocabulário e padding
- Pipeline completo de assistente: **gravação → Whisper → NLU → pyttsx3**
- Tratamento de exceções, visualização de áudio e parametrização de modelos Whisper
- Assistente em loop contínuo com contagem regressiva

## Dependências

```bash
pip install torch pandas numpy scikit-learn
pip install openai-whisper sounddevice scipy pyttsx3 matplotlib
```

No Windows, pode ser necessário: `pip install pywin32`

## Como executar

1. Execute `TarefaPLN/dependencias.ipynb` para instalar dependências.
2. Escolha o notebook conforme o tema: RNN, LSTM ou assistente de voz.
3. Notebooks com gravação de áudio exigem microfone; use `audio.wav` para testes offline.
