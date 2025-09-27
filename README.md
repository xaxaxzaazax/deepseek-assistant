# deepseek assistant

a simple terminal ai assistant using ppq api with deepseek chat

## features

- interactive terminal interface
- conversation history tracking
- clean text output with proper word wrapping
- fast responses using ppq api
- no emojis in responses

## setup

1. install python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. add your ppq api key to ai_assistant.py:
   - open ai_assistant.py in a text editor
   - find line 118: `api_key = "YOUR_API_KEY_HERE"`
   - replace `YOUR_API_KEY_HERE` with your actual ppq api key
   - save the file

3. run the assistant:
   ```bash
   python ai_assistant.py
   ```

## usage

- type your message and press enter to chat
- type `/history` to see conversation history
- press ctrl+c to exit

## example

```
ai assistant ready
------------------------------

you: hello, how are you?

ai: hello! i'm doing well, thank you for asking. i'm here and ready to help you with any questions or tasks you might have. how can i assist you today?

you: /history

conversation history:
[USER]: hello, how are you?
[ASSISTANT]: hello! i'm doing well, thank you for asking. i'm here and ready to help you with any questions or tasks you might have. how can i assist you today?
```

## requirements

- python 3.6+
- requests
- colorama

## notes

- maintains conversation context throughout the session
- uses deepseek-chat model via ppq api
- text wraps properly without splitting words
- no emojis in ai responses
