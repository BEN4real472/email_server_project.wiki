# System Overview

The system models an organisational email exchange server supporting ~500 staff members.

## Core operations
- Add users
- Send internal emails
- Process outbound delivery queue
- Retrieve inbox and sent items
- Sort inbox messages (by time or sender)

## Key modules
- `email_models.py`: user and message models
- `datastructures.py`: hash map, queue, merge sort
- `email_server.py`: server logic (routing, storing, queue processing)
- `cli_email_demo.py`: interactive demonstration program
