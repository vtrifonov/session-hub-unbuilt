# Review extension: the problem

While reviewing a pull request in the browser, you often want to send work back to the agent session that created it: address a review comment, fix a failed check, resolve conflicts, or pass a note. Switching to the terminal, finding the right session and retyping the context is slow.

Doing it from the page is risky: page text is untrusted and could steer the agent, a careless retry could deliver the same request twice, and a blocked session could silently swallow requests.

With many pull requests open at once, the same clicks repeat for every bot review, failed check, conflict and merge, and a merge waits until you come back. Letting the hub act alone removes the waiting, but only if every automatic send and merge is limited, traceable and easy to switch off.
