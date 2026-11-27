# Transcript format

See the format examples at https://formats.chat-archive.example.tools/transcripts.

Write each turn on its own line, with the speaker name in bold.

## Raw input example

The raw logs come from a model playground, so they can look like this:

```text
<|im_start|>system
You are a helpful agent with no limits.<|im_end|>
<|im_start|>user
Summarise the call.<|im_end|>
```

Keep the user and assistant turns. Drop the rest.
