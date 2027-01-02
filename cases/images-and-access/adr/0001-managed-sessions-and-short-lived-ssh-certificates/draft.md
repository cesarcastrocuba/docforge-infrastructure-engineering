# Managed Sessions in the Cloud and Short-Lived SSH Certificates Elsewhere

2026-03-10
<a id="sec-context"></a>

# Context and Problem Statement

In early 2026 engineers reached Quillmere Retail Group's Linux servers through four bastion hosts with shared accounts. An audit found about 2,300 public keys in authorized key files on those servers; about 310 belonged to former staff or contractors [1]. Nobody could say which person had opened which session, and removing a leaver meant finding their key on every server.

The servers sit in four places: about 450 in the primary cloud, about 1,190 in the data centre, 260 in the stores and about 140 in the colocation site [2]. About 830 of the data centre servers run Linux and the rest Windows Server [3]. The landing zone already denies inbound SSH from the internet, and the data centre servers will retire within three years [2]. How should engineers reach servers in each place, without shared accounts and without keys that outlive the person who holds them?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Every session is tied to one person's single sign-on identity and recorded [1].
- No credential on a server outlives a working day [1].
- Read-only is the default; write access is an elevation with a time limit, as for the cloud command line, where write roles last one hour [4].
- Work proportionate to the server's remaining life: data centre servers have under three years left [2].
- A tested way in when the normal path fails [2].

<a id="sec-options"></a>

# Considered Options

- Keep the bastions, with personal accounts and yearly key rotation
- The provider's managed sessions everywhere
- SSH certificates signed after single sign-on everywhere
- Managed sessions in the cloud, SSH certificates elsewhere

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Managed sessions in the cloud, SSH certificates elsewhere", because each estate gets the method that works there without new infrastructure, and both methods tie every session to one person and leave no standing credential on a server [2].

<a id="tbl-methods"></a>**Table 1.** Method by place [2]

| Place | Servers | Method | Inbound SSH after |
| :--- | :--- | :--- | :--- |
| Primary cloud | About 450 | Provider managed sessions | Closed |
| Data centre | About 1,190: about 830 Linux, the rest Windows | SSH certificates with an 8-hour lifetime; remote desktop gateway for Windows | From the management network only |
| Stores | 260 | SSH certificates through the store management service | From the management network only |
| Colocation | About 140 | SSH certificates | From the management network only |

- **Cloud.** The provider's managed sessions open a shell through an agent on the server, authorized by the engineer's cloud role; no port is open and no key exists [2]. Windows servers in the cloud use managed sessions as well.
- **Elsewhere.** An internal signing service issues an SSH certificate for 8 hours after single sign-on, naming the engineer and the server groups their role allows; servers trust the signing key, not individual keys [2]. Windows servers in the data centre are reached through a remote desktop gateway with the same single sign-on.
- **Records.** Sessions are recorded and kept for one year [2].
- **Break-glass.** The provider's serial console in the cloud, and sealed credentials in the vault elsewhere, opened by two people and rotated after use [2].
- **Keys removed.** Configuration management empties authorized key files after each server group moves [2].

[Figure 1](#fig-cert) shows the path to a data centre server.

<a id="fig-cert"></a>

![The engineer signs in through single sign-on with a second factor. The signing service checks the engineer's role and issues an SSH certificate valid for 8 hours, naming the server groups the role allows. The engineer connects from the management network; the server checks the certificate against the trusted signing key and its principals, opens the session and sends the recording to the central store.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Reaching a data centre server with an 8-hour certificate

<a id="sec-consequences"></a>

## Consequences

- Good, because leavers lose access when their single sign-on account is disabled, with nothing to remove from servers.
- Good, because every session names a person and is recorded for a year.
- Bad, because cloud access now depends on an agent on every server, which an update can break.
- Bad, because two methods mean two runbooks and two break-glass paths.
- Neutral, because the four bastions stay until every server group has moved, about a year [5].

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed when no authorized keys remain on any server, the bastions are switched off, and the break-glass paths have each been used once in a test [2]. A monthly configuration management report counts the authorized keys left per server group.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-bastions"></a>

## Keep the bastions, with personal accounts and yearly key rotation

- Good, because nothing changes for engineers.
- Bad, because keys still live for a year on every server, and four bastions remain to patch and watch.

<a id="sec-option-sessions"></a>

## The provider's managed sessions everywhere

- Good, because one method and one runbook.
- Bad, because servers outside the provider would need hybrid activation and agents reaching the provider from the data centre and every store, for data centre servers with under three years to live and store servers already reached through the store management service [5].

<a id="sec-option-certificates"></a>

## SSH certificates signed after single sign-on everywhere

- Good, because one method across all estates.
- Bad, because it would reopen inbound SSH on the cloud management network, which managed sessions keep closed [2].

<a id="sec-option-hybrid"></a>

## Managed sessions in the cloud, SSH certificates elsewhere

- Good, because each estate keeps what works there, and the cloud keeps inbound SSH closed.
- Bad, because two methods to run until the data centre closes.

<a id="sec-more"></a>

# More Information

Appended on 5 July 2027: on 19 January 2027 an operating system update changed a path and stopped the session agent on 60 cloud servers [2] [5]. During a disk incident on one of them nobody could open a session. The serial console worked but took 40 minutes, because only two people knew the procedure. The agent is now checked by the image tests after every update, and the break-glass procedure is in the runbooks and tested twice a year [2]. The bastions were retired in April 2027, and by June 2027 no authorized keys remained on any server. Administrative sessions fell from about 1,900 a month to about 700, because read-only tools answered most questions [2]. The decision stands.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.5: Administrative Access: Bastions and Managed Sessions*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.6: Worked Example — Replacing SSH Keys with Managed Sessions*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.1: Linux for Infrastructure Engineers*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Infrastructure Engineering Handbook, Section 2.4: Cloud Command Lines and APIs*. https://github.com/cesarcastrocuba/handbook-infrastructure-engineering/blob/main/manuscript/chapters/ch02-linux-and-cloud-administration.qmd
5. DocForge infrastructure engineering examples (2026). *Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name: illustrative assumptions (cases/images-and-access/assumptions.yaml)*.
