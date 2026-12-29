---
title: "Managed Sessions in the Cloud and Short-Lived SSH Certificates Elsewhere"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-03-10"
decision_makers:
  - "Cloud foundation team lead"
  - "Server operations lead"
  - "Security architecture"
consulted:
  - "Store and edge team lead"
  - "Network team lead"
  - "Head of infrastructure"
informed:
  - "All infrastructure engineers"
  - "Migration engineering partner"
tags:
  - "access"
  - "ssh"
  - "identity"
language: "en"
diagram_style: outline
---

# Context and Problem Statement {#sec-context}

In early 2026 engineers reached Quillmere Retail Group's Linux servers through four bastion hosts with shared accounts. An audit found about 2,300 public keys in authorized key files on those servers; about 310 belonged to former staff or contractors [@ima-handbook-2-5]. Nobody could say which person had opened which session, and removing a leaver meant finding their key on every server.

The servers sit in four places: about 450 in the primary cloud, about 1,190 in the data centre, 260 in the stores and about 140 in the colocation site [@ima-handbook-2-6]. About 830 of the data centre servers run Linux and the rest Windows Server [@ima-handbook-2-1]. The landing zone already denies inbound SSH from the internet, and the data centre servers will retire within three years [@ima-handbook-2-6]. How should engineers reach servers in each place, without shared accounts and without keys that outlive the person who holds them?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Every session is tied to one person's single sign-on identity and recorded [@ima-handbook-2-5].
- No credential on a server outlives a working day [@ima-handbook-2-5].
- Read-only is the default; write access is an elevation with a time limit, as for the cloud command line, where write roles last one hour [@ima-handbook-2-4].
- Work proportionate to the server's remaining life: data centre servers have under three years left [@ima-handbook-2-6].
- A tested way in when the normal path fails [@ima-handbook-2-6].

# Considered Options {#sec-options}

- Keep the bastions, with personal accounts and yearly key rotation
- The provider's managed sessions everywhere
- SSH certificates signed after single sign-on everywhere
- Managed sessions in the cloud, SSH certificates elsewhere

# Decision Outcome {#sec-outcome}

Chosen option: "Managed sessions in the cloud, SSH certificates elsewhere", because each estate gets the method that works there without new infrastructure, and both methods tie every session to one person and leave no standing credential on a server [@ima-handbook-2-6].

| Place | Servers | Method | Inbound SSH after |
| :--- | :--- | :--- | :--- |
| Primary cloud | About 450 | Provider managed sessions | Closed |
| Data centre | About 1,190: about 830 Linux, the rest Windows | SSH certificates with an 8-hour lifetime; remote desktop gateway for Windows | From the management network only |
| Stores | 260 | SSH certificates through the store management service | From the management network only |
| Colocation | About 140 | SSH certificates | From the management network only |

: Method by place [@ima-handbook-2-6] {#tbl-methods}

- **Cloud.** The provider's managed sessions open a shell through an agent on the server, authorized by the engineer's cloud role; no port is open and no key exists [@ima-handbook-2-6]. Windows servers in the cloud use managed sessions as well.
- **Elsewhere.** An internal signing service issues an SSH certificate for 8 hours after single sign-on, naming the engineer and the server groups their role allows; servers trust the signing key, not individual keys [@ima-handbook-2-6]. Windows servers in the data centre are reached through a remote desktop gateway with the same single sign-on.
- **Records.** Sessions are recorded and kept for one year [@ima-handbook-2-6].
- **Break-glass.** The provider's serial console in the cloud, and sealed credentials in the vault elsewhere, opened by two people and rotated after use [@ima-handbook-2-6].
- **Keys removed.** Configuration management empties authorized key files after each server group moves [@ima-handbook-2-6].

@fig-cert shows the path to a data centre server.

```diagram
type: sequence
id: fig-cert
title: "Reaching a data centre server with an 8-hour certificate"
alt: "The engineer signs in through single sign-on with a second factor. The signing service checks the engineer's role and issues an SSH certificate valid for 8 hours, naming the server groups the role allows. The engineer connects from the management network; the server checks the certificate against the trusted signing key and its principals, opens the session and sends the recording to the central store."
participants:
  - id: eng
    kind: person
    label: Engineer
  - id: sso
    kind: container
    label: Single sign-on
  - id: ca
    kind: container
    label: Signing service
  - id: srv
    kind: container
    label: Data centre server
messages:
  - from: eng
    to: sso
    label: Sign in with second factor
  - from: eng
    to: ca
    label: Request certificate with identity token
  - from: ca
    to: eng
    label: Certificate, 8 hours, allowed server groups
    kind: reply
  - from: eng
    to: srv
    label: SSH from the management network
  - from: srv
    to: eng
    label: Session opened and recorded
    kind: reply
```

## Consequences {#sec-consequences}

- Good, because leavers lose access when their single sign-on account is disabled, with nothing to remove from servers.
- Good, because every session names a person and is recorded for a year.
- Bad, because cloud access now depends on an agent on every server, which an update can break.
- Bad, because two methods mean two runbooks and two break-glass paths.
- Neutral, because the four bastions stay until every server group has moved, about a year [@ima-assumptions].

## Confirmation {#sec-confirmation}

The decision is confirmed when no authorized keys remain on any server, the bastions are switched off, and the break-glass paths have each been used once in a test [@ima-handbook-2-6]. A monthly configuration management report counts the authorized keys left per server group.

# Pros and Cons of the Options {#sec-pros-cons}

## Keep the bastions, with personal accounts and yearly key rotation {#sec-option-bastions}

- Good, because nothing changes for engineers.
- Bad, because keys still live for a year on every server, and four bastions remain to patch and watch.

## The provider's managed sessions everywhere {#sec-option-sessions}

- Good, because one method and one runbook.
- Bad, because servers outside the provider would need hybrid activation and agents reaching the provider from the data centre and every store, for data centre servers with under three years to live and store servers already reached through the store management service [@ima-assumptions].

## SSH certificates signed after single sign-on everywhere {#sec-option-certificates}

- Good, because one method across all estates.
- Bad, because it would reopen inbound SSH on the cloud management network, which managed sessions keep closed [@ima-handbook-2-6].

## Managed sessions in the cloud, SSH certificates elsewhere {#sec-option-hybrid}

- Good, because each estate keeps what works there, and the cloud keeps inbound SSH closed.
- Bad, because two methods to run until the data centre closes.

# More Information {#sec-more}

Appended on 5 July 2027: on 19 January 2027 an operating system update changed a path and stopped the session agent on 60 cloud servers [@ima-handbook-2-6] [@ima-assumptions]. During a disk incident on one of them nobody could open a session. The serial console worked but took 40 minutes, because only two people knew the procedure. The agent is now checked by the image tests after every update, and the break-glass procedure is in the runbooks and tested twice a year [@ima-handbook-2-6]. The bastions were retired in April 2027, and by June 2027 no authorized keys remained on any server. Administrative sessions fell from about 1,900 a month to about 700, because read-only tools answered most questions [@ima-handbook-2-6]. The decision stands.
