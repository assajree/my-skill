# Global Rule — `/grill-me` & Multiple-Choice Questions

- Whenever running `/grill-me` or presenting multiple-choice questions to the user, **always emit the `ask_question` tool call in the same turn** rather than writing a plain-text prompt without interactive options (do not tell the user "please choose below" unless `ask_question` is actually invoked in that turn).
