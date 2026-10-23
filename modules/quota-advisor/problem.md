# Quota advisor: the problem

Each account has two usage limits: a short rolling window and a weekly window, each with its own reset time. With several accounts in use at once, nothing shows all of them together or says how fresh each reading is.

Without that view, you learn an account is exhausted only when a session stops mid-task. The next account is picked by guesswork: often one that is nearly out, or one whose capacity was about to reset anyway, which wastes that capacity. Percentages from different plans look comparable when they stand for very different amounts of work.
