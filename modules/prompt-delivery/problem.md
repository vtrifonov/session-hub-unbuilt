# Prompt delivery: the problem

From the phone you want to send a prompt to one specific session, which may be idle or in the middle of a turn. A keystroke stream that lands in the wrong pane, types over a draft, or is sent twice by a retry corrupts real work. A failure after the write starts leaves you unsure whether the agent received the prompt, and a naive retry makes it run twice.

You also want a private record of what you sent from the phone, without the prompts leaking into logs, URLs or a cloud service.
