# Session inventory: the problem

Several coding-agent sessions run at once inside a terminal multiplexer, spread over many workspaces and signed in to different accounts. Looking at the multiplexer, you cannot tell which session is which conversation or which account it is using.

Without a verified inventory, the only clues are tab titles, folder names and process arguments. Those clues give wrong labels, and they keep giving wrong labels after a rename or a restart. Every remote action built on top, such as sending a prompt or switching accounts, could then land on the wrong session, a closed one, or one that was replaced in the same pane.
