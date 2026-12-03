# Substitution points

Each point names something the original took from its environment. A build replaces each one with what its own environment offers, as long as the replacement meets the contract in that point's file.

| Module | terminal-multiplexer | agent-hooks | quota-source | account-profiles | agent-launcher | private-network | push-delivery | code-host | os-services |
|---|---|---|---|---|---|---|---|---|---|
| SESS | required | required | - | optional | - | - | - | - | - |
| QUOTA | optional | required | required | required | - | - | - | - | - |
| SWITCH | required | required | required | required | required | - | - | - | - |
| CONV | required | required | - | - | - | - | - | - | - |
| SEND | required | required | - | - | - | - | - | - | required |
| TERM | required | - | - | - | - | required | - | - | - |
| ACCESS | - | - | - | - | - | required | - | - | required |
| NOTIFY | - | required | - | - | - | required | required | - | - |
| CLIENT | required | - | - | - | - | required | optional | optional | required |
| PRBAR | required | required | - | - | - | - | - | required | - |
| ASK | required | required | - | - | - | - | optional | - | required |
| SLOTS | - | required | - | - | - | - | - | - | required |
