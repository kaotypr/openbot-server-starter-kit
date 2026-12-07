# Playbook: service or resource owner

One bot owns a resource that bots would break by sharing: a VPN or tunnel that changes the whole computer's network, a device, a single-seat sign-in, a scarce quota.

## Design checklist

- [ ] **Is it machine-wide or exclusive?** If two bots using it at once would break each other, it gets an owner. If not, a shared skill is enough.
- [ ] **One owner per computer.** A machine-wide resource is per computer; each computer that needs it gets its own owner. Check whether two computers may hold it at the same time before running both.
- [ ] **No lead.** A service takes requests from any allowed bot and the user.
- [ ] **Name:** `<Resource> Owner`.
- [ ] **Model:** middle tier; cheapest if it only runs scripts.
- [ ] **Protocol file** `Shared/<folder>/<RESOURCE>-PROTOCOL.md`, owned by the owner: how to request, the lease format, timeouts, what the owner replies. Other bots point to it.
- [ ] **Leases:** the owner serialises requests, holds a lock while the resource is in use, gives each lease an id and a time limit, and releases when no lease is open or after an idle timeout.
- [ ] **Health:** it checks the resource on connect and on each request, and reports state, open leases and last health on a status request without changing anything.
- [ ] **Only the owner** connects, signs in or disconnects. The user's own manual use on that computer goes through the owner too, or the owner is told first.
- [ ] **Credentials:** short-lived codes are never saved. Standing permissions (a narrow system rule for one script) are set once by the user, not by the bot.
- [ ] **Scope of work:** it serves the resource only; it does not relay or do other bots' tasks.
- [ ] **Watchdog:** a routine or script takes the resource down when idle, and reports when it can't.
- [ ] **Integration:** every bot that may request a lease gets one sentence and the protocol path.

## Acceptance checks (examples)

- Two lease requests at once: the second waits until the first is released.
- A status request changes nothing and returns state, leases and health.
- A bot asking it to run a test is told who owns testing.
