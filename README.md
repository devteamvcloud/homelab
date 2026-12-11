# The homelab

**A one-person datacentre that has been broken, rebuilt and made boring again. Notes from running
around forty containers on hardware in a spare room — and the rules that came out of it.**

This page describes the estate and what it taught us. No configuration, addresses or credentials are
published; see [License](#license).

---

## What it is

Two Proxmox hosts (one live, one cold), a pair of TrueNAS boxes holding the data, and roughly forty
LXC containers doing the work: file sync, media, DNS, documentation, a wiki, source control, a
dashboard, an AI model server on two consumer GPUs. Everything that can be self-hosted is self-hosted.

The point was never to stop paying for a subscription. The point was that the data, the failure modes
and the recovery all belong in-house, and none of them can be changed by someone else's pricing page.

## The rules that survived contact with reality

**1. Own the hardware, own the failures.** A hosted service fails politely and tells you when. Hardware
fails at 2 a.m. and takes the reason with it. The second kind is the one worth being good at.

**2. A backup you have not restored is a rumour.** Every restore path here has been walked, not
assumed — including the one where the archive is fine and the guest's network identity quietly starts a
second copy of the same machine beside the first.

**3. A standby that is not synchronised is worse than none.** A cold copy becomes a false comfort the
moment the primary changes. The current discipline is a checksum comparison of the files that matter
before believing any claim about the standby — two lines, and it settles the question every time.

**4. Boring beats clever, because clever needs a maintainer.** The cleverest thing in the estate is the
thing I dread touching.

**5. Silence is the correct output of a monitoring job.** An alert that fires weekly for nothing stops
being read within a month, and then the real one is missed too. Watchdogs here print nothing when all
is well.

**6. Fail closed at the edge, and check the gate is still there.** A public door must refuse by default
and add a deliberate exception. The failure mode to fear is not "the door broke" but "the door opened
silently" — which is why the origin refuses anything that did not come through the gate, rather than
trusting the gate to be configured.

**7. One canonical implementation of any control.** Two copies of a risk check mean each can be
mistaken for the other's cover. This bit twice.

**8. Name the thing you are actually touching.** A guest and a repository with the same name, a
hostname and a service that differ by one letter, an address that works from the LAN and was never
published to the internet — each of those has produced a confident, wrong answer.

## Failures worth remembering

- **A host was reinstalled bare, and the container built from a stale copy looked fine.** It ran, it
  answered, and it was three weeks behind. Since then a copy is not believed until a marker file inside
  it proves it is the current one.
- **A restored container tried to start beside its primary**, on the same address and the same MAC
  address, because the restore brought back the "start at boot" flag. The fix is one setting, applied
  before the first boot rather than after.
- **A DNS resolver was pointed at as the router's upstream**, which turned ordinary lookups into a
  rebind-protection puzzle and made the whole house look broken. A local resolver serves local clients;
  it is not an upstream for the router that hands it out.
- **A name was added to the wrong host.** TLS terminates where the certificate lives, so a record
  pointing at the application instead of the gateway gives plain HTTP — and a browser then refuses the
  microphone with no useful error at all.
- **An unprivileged container could not mount the storage share** the way a privileged one could. The
  answer was a host-level mount handed into the container, not a privileged container.

## Why this matters to the work we do

Every one of those is an enterprise problem in miniature: identity, backup, change control, the
difference between "the service is up" and "the service is correct", and the cost of a silent failure.
The scale is small; the failure modes are not.

If you run systems for a business, we have probably broken something similar already, on our own
hardware, where the only person affected was us.

## License

Text on this page: © 2026 VCloud Casa Consulting. All rights reserved.

No configuration, addresses, credentials or estate inventory are published. See `NOTICE`.
