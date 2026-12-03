# Heavy jobs scenarios

## The limit holds across sessions

Covers: SLOTS-1, SLOTS-2

- Given a limit of two heavy jobs and two sessions each running a full test suite
- When a third session starts a type check in the background
- Then its command is prefixed with the slot-acquire step and waits
- And a plain file listing in the same session runs at once without a prefix

## First come, first served

Covers: SLOTS-3

- Given one free slot and three background jobs that queued in order
- When slots free one at a time
- Then the jobs start in the order they queued

## Load holds jobs, but not forever

Covers: SLOTS-4

- Given free slots and machine load above the limit
- When a background job reaches the head of the queue
- Then it waits while load stays high
- And it starts by itself within a few minutes even if load never drops

## Foreground and subagent waits

Covers: SLOTS-5

- Given all slots are busy
- When the main session runs a heavy command in the foreground
- Then the command is denied with a message naming the holders and telling it to rerun in the background
- And the same command from a subagent gets a short foreground wait and never a background hint

## A broken limiter runs the command

Covers: SLOTS-6

- Given the limiter's state directory is unreadable
- When a session runs a heavy command
- Then the command runs without a slot and a one-line notice says so

## Dead holders are reclaimed

Covers: SLOTS-7

- Given a slot record whose process ID was reused by a different process
- When the next job tries to acquire
- Then the record is treated as dead and its slot is handed out

## The hub only reads

Covers: SLOTS-8, SLOTS-9, SLOTS-12

- Given two jobs running and one queued
- When the dashboard loads
- Then the strip shows two in use, one waiting and the load
- And the API reply carries labels and projects but no process IDs or full paths
- And stopping the hub does not change which jobs run

## Stopping a holder needs the phone

Covers: SLOTS-10, SLOTS-11

- Given a job has held a slot for longer than the threshold
- When the hub raises its card
- Then the stop action runs only after the owner approves it on the phone
- And no holder is ever stopped without that approval

## The menu bar tab and switch

Covers: SLOTS-13

- Given the limiter is off
- When the owner turns it on in the menu bar tab
- Then a confirmation is asked first, and turning it off later is instant

## Waiting jobs say why

Covers: SLOTS-14

- Given a background job starts waiting
- When it waits more than a minute
- Then it has printed the current holders once and a still-waiting line each minute

## A raised limit applies at once

Covers: SLOTS-15

- Given jobs are waiting at a limit of two
- When the limit is raised to three
- Then the next poll admits one more job
