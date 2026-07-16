# Jobs

**Rail position 7 · `⌘7`** — durable background work. *"The job spine is durable — restart the app and this list survives; interrupted work resumes."*

Every long-running action in Cartograph — recovery, spec compilation, gap escalations, adapter conformance gates — runs as a job here rather than blocking the UI. The thin progress bar at the top of the shell means "something is running"; this surface is where you manage it.

## Reading a job row

Each row shows the job's id and kind, a status chip, its current **stage** while running, a progress bar, timestamps, failure detail (for failed jobs), and artifact links (for completed ones).

| Status | Meaning | Available action |
|---|---|---|
| queued | Waiting for a worker | **Cancel** |
| running | In progress, stage shown | **Cancel** |
| done | Completed; artifacts listed | — |
| failed | Stopped with an error (shown inline) | **Retry** |
| cancelled | Stopped by you | **Retry** |
| interrupted | The app closed mid-run | **Resume** |

**Resume** is the durable-spine payoff: an ingest interrupted by a restart picks up where it left off instead of starting over.

## Tips

- During recovery, **"Run in background"** on the Recover screen drops you here with the UI fully usable.
- **"Clear finished"** removes done, failed, and cancelled jobs after an inline confirmation — queued, running, and resumable work is always kept, so cleanup can never discard something you could resume.
- Clearing the graph keeps job history (the confirmation says so explicitly), so this surface doubles as your ingest audit trail — prune it with Clear finished whenever it gets noisy.
