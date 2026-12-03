# Heavy jobs: the problem

With many agent sessions on one computer, several of them start full test suites, type checks, builds or simulator runs at the same time. The machine slows to a crawl, timing-sensitive tests fail, and every session's work takes longer than if the jobs had run in turn.

A limiter that blocks commands has its own risks: an agent stuck waiting forever, a subagent that cannot wait at all, a job that starves behind others, and a limiter fault that stops all work.
