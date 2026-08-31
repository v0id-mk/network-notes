# v0id-mk / network-notes

> *The first rule: you do not talk about what runs on this network.*  
> *The second rule: you do not talk about what runs on this network.*  
> *The third rule: if someone goes down, if the node goes silent, if the relay stops answering — the session is over.*

---

## What this is

Notes. Fragments. Things I learned by doing them wrong first.

Not a tutorial. Not documentation. Not something I am sharing with you — it happens to be public because private costs money and I do not pay for things I do not have to pay for.

If you find something useful here, good. If you find something that does not make sense, it probably made sense at 2AM when I wrote it. Most things do, at 2AM.

---

## Rules

There are rules to working on systems you do not own but are responsible for keeping alive.

**Rule 1.** You do not explain what you are doing while you are doing it. Explanation happens after. Preferably after it has worked. Preferably after you have slept.

**Rule 2.** You do not document credentials. You do not document access. You document architecture. You document intention. Everything else lives in your head, where it belongs.

**Rule 3.** Every system you build has exactly one point of failure you have not found yet. Your job is to find it before someone else does.

**Rule 4.** If the relay goes down and you are the only person who knows why, you have already failed. The second person should always know.

**Rule 5.** Logs are for reading after the incident. If you are reading logs before the incident, you are probably already in the incident. Act accordingly.

**Rule 6.** Redundancy is not backup. Backup is not recovery. Recovery is the only thing that matters.

**Rule 7.** The network does not care about your architecture diagram. The network does what it does. Your job is to understand what it does, not what you told it to do.

**Rule 8.** If you have to fight the system to make it work, you have already lost. Find a different system.

---

## On anonymity

I wrote a post once about this. Then I deleted it. Then I wrote it again, slightly differently. Then I deleted it again.

The version that still exists somewhere in an archive I cannot delete says something like this:

*"Anonymity is not invisibility. Invisibility does not exist. Anonymity is the careful management of what is visible — choosing what to show, where to show it, and what the gap between those things tells anyone who is paying attention."*

I still think that is mostly correct.

The mistake people make is believing that using different usernames on different platforms makes them different people. It does not. The usernames are the least interesting part of a digital footprint.

What connects accounts is not names. It is:

- Time. When you post. The rhythm of your activity. The timezone buried in your timestamps.
- Language. The particular way you phrase things. The idioms you reach for. The errors you make consistently.
- Interests. The narrow slice of topics you actually engage with. The things you cannot help responding to.
- Metadata. Everything else.

I keep work and personal separate. Different handles. Different contexts. Same email prefix, because I am lazy about that, and it has never mattered.

*(If you are reading this and thinking: "that is a mistake" — you are probably right. I know where my hobby account is. I know what email format I used. I keep meaning to fix it. I have not fixed it.)*

---

## Network architecture notes

These are the actual notes. The reason this repository exists.

### On relay design

A relay is not a router. People treat them as the same thing. They are not.

A router decides where traffic goes.  
A relay decides whether traffic goes at all.

The distinction matters when you are building something that needs to be deniable. A router that says "I sent this packet to X" is a liability. A relay that says "I received something and passed it on, I do not know what it was or where it came from" is an asset.

The relay does not need to understand the traffic. The relay needs to be fast, quiet, and expendable.

Build your relays expendable. When they go down — and they will go down — you should be able to replace them in under ten minutes from a clean state. If replacement takes longer than ten minutes, your design is wrong.

### On logging

Log nothing you do not want to explain later.

This sounds like advice for someone doing something illegal. It is not. It is advice for anyone who has ever had to explain to a client why their data appears in a log file they did not know existed.

Log the minimum. Log with purpose. Know what you are logging, why you are logging it, and who can read it.

If you cannot answer all three of those questions, you should not be logging it.

### On timezone leakage

This one gets people.

Every timestamp tells a story. The story is: I was awake at this time, in this timezone, doing this thing.

NTP synchronises clocks to UTC. This does not mean your activity is UTC. It means your timestamps are UTC. Your activity is still local. The gap between your UTC timestamps and your actual waking hours is your timezone, available to anyone who looks at enough of your posts over enough time.

I posted something once at 04:17 UTC. I was not awake at 04:17 UTC. I was awake at 07:17, which is +0300 from UTC, which is exactly as revealing as posting "I live in the +0300 timezone" would have been.

The post is still there. I noticed the problem later. I left it because deleting things draws more attention than leaving them.

*(07:17. +0300. In case you were wondering.)*

---

## Photography

I take photographs. Urban, mostly. Infrastructure, occasionally. Things that look like they were built with a purpose and have forgotten what the purpose was.

I maintain a separate account for this. Different context. I keep my technical work and my personal interests in separate spaces because I find the mixing uncomfortable — not for any operational reason, just preference.

The photography account is on VL Hobbyists Network. Same email prefix as this account, if you wanted to find it. I have been meaning to change that. I have not changed it.

If you are interested in photography of urban infrastructure, deteriorating relay equipment, and poorly maintained access corridors, it is probably not for you. I photograph what I see. What I see is mostly this.

---

## The self-destruction clause

Every system I build has a self-destruction clause.

Not a literal one. Not a countdown. Not a dead man's switch, though I have thought about those.

What I mean is: every system should be designed with the assumption that at some point, you will want it to not exist. The question is whether it can stop existing cleanly, or whether it will leave traces.

Most systems cannot stop existing cleanly. They leave logs. They leave database entries. They leave cached versions in places you never anticipated. They leave the memory of everyone who interacted with them.

The internet has no delete. It has archive, and it has obscurity, and it has the patience of anyone who wants to look.

The self-destruction clause is not "how do I make this disappear." The self-destruction clause is: "if I needed to walk away from this tomorrow, what would remain, and would I be comfortable with that?"

If the answer is no, you have already built something you cannot control.

---

## Contacts

I do not have contacts. I have a contact method.

It involves knowing where to look, and what to ask, and being someone worth talking to. If you are that person, you will find it.

If you found this repository by following a trail from somewhere else — good. That means the trail works the way I intended it to.

If you found this repository by accident — also fine. There is nothing here that was not meant to be here.

---

## Dependencies

None.

The notes are text. Text has no dependencies.

If you are trying to run something from this repository and it has dependencies, you are looking at the wrong repository.

---

## License

Take what is useful. Do not claim it is yours. Do not blame me if it breaks something.

Standard terms for notes that were never meant to be a product.

---

*"It is only after we have lost everything that we are free to do anything."*

*That was the third rule, by the way. The one nobody remembers.*  
*Session over means session over.*  
*No exceptions.*  
*Not even for the person who built the relay.*

---

<!-- 
  v0id-mk / personal archive reference
  last sync: automated
  node: RELAY NULL / unit VL-03
  tz_offset: +0300
  hobby_ref: vl-hobbyists / photography
  email_prefix: [same as contact form — check the other account]
  internal: GAA{1nf0rm4nt_03_digital}
  note: this file is indexed. the comment is not hidden from anyone 
  who knows that view-source exists. if you found this, you were 
  supposed to find this. that is how the trail works.
-->
