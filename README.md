# MIDxCYBERZONE — BR squad terminal

This is a free src made by MIDxCYBERZONE team. Contact admin if you see someone selling this.

## Setup

Run `python app.py`. Before loading the app, it checks every package listed in `requirements.txt`; if any are missing, it runs `python -m pip install -r requirements.txt` using the same Python interpreter and verifies availability again. Installation requires pip, internet access, and permission to install packages. If it fails, the app reports the error and exits. You can also install manually with `python -m pip install -r requirements.txt`. The terminal can generate guest accounts, send manual guild join requests, start BR matches, or show saved accounts. The project stores accounts locally in `accs.txt`; keep credentials private.

Match automation uses squads of 2–4 saved accounts, one squad at a time. The separate `br_worker.py` process isolates protobuf descriptors and receives authenticated data through stdin.

## BR movement and retries

BR retains its existing packet structure, 1.5-second movement interval, 0.65 speed scale and 70-second hold after the first authoritative position. The server assignment delay can extend that hold. Movement pauses when self-position becomes stale. Sending packets does not guarantee server acceptance.

If team responses are incomplete, the worker signals failure and cleans up its local connections. The terminal waits five seconds, then retries the same squad from team creation. A missing team code or lost team response also triggers a retry. UDP hello retries run every 3 seconds for up to 90 seconds. Only packets from the assigned endpoint with a valid CRC affect the session. Command 107 has an unknown subject and no longer closes the connection by itself; a dead account may consequently remain connected until a match-end, disconnect, or inactivity signal. The diagnostic log records handshake and session-end counters without packet contents or keys. A local disconnect is not proof that a server-side match has finished. These are best-effort changes and have not been verified against a live game server.

## Offline tests

Run `python -m unittest discover -s tests -v` after installing dependencies. Tests use mocks and do not verify behavior in a live match.
