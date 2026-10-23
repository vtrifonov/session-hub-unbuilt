# Review extension: the problem

While reviewing a pull request in the browser, you often want to send work back to the agent session that created it: address a review comment, fix a failed check, resolve conflicts, or pass a note. Switching to the terminal, finding the right session and retyping the context is slow.

Doing it from the page is risky: page text is untrusted and could steer the agent, a careless retry could deliver the same request twice, and a blocked session could silently swallow requests.
