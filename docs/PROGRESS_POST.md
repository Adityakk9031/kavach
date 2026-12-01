# Kavach progress posts

## LinkedIn

Progress update on Kavach, the app that protects families from scam calls.

A quick reminder of what it does. Kavach listens during a call on a parent's phone. When the call starts to look like a scam, it warns them in their own child's voice, tells the family at once, and can take over the call and keep the scammer talking while it collects evidence.

What changed since the hackathon:

1. The takeover now sounds like the real person.
Until now Kavach answered every scammer as the same elderly man. That is wrong for a mother, a young professional, or anyone else. Now the family says who the phone belongs to, and Kavach answers in that person's own cloned voice, at their age, in their manner.

2. It learns how the person talks.
With the family's permission, Kavach studies the person's own side of their calls and keeps only the manner: how long their replies are and the small phrases they repeat. It keeps no names, no numbers and nothing about what was said. The family can switch it off or erase it at any time.

3. Replies come faster.
I measured where the delay was and removed a fixed wait and a database round trip from the live call path. A pause is what gives a decoy away, so every fraction of a second matters.

4. It is now a real multi-family product.
Proper accounts, one family per account, a pairing code for the parent's phone, and six languages: English, Spanish, Portuguese, German, French and Italian.

What is still open: the new build is going onto real phones this week, and that is where the honest results come from. I will share them, good or bad.

If someone in your family has had one of these calls, I would like to hear what the caller said.

#ScamPrevention #AI #VoiceAI #BuildInPublic

## X (thread)

1/
Kavach progress.

Kavach listens to a call on your parent's phone. If it turns into a scam, it warns them in your voice, alerts the family, and can take over the call.

Here is what changed since the hackathon.

2/
The takeover used to answer every scammer as the same old man.

Now the family says who the phone belongs to. Kavach answers in that person's own cloned voice, at their age, in their manner. A mother sounds like a mother.

3/
It also learns how the person talks.

With the family's permission it studies their side of calls and keeps only the manner: reply length, the little phrases they repeat. No names, no numbers, nothing about what was said. One switch turns it off.

4/
Faster replies too. A pause is what gives a decoy away, so I removed a fixed wait and a database round trip from the live call.

Plus real accounts, one per family, and six languages.

Next: real phones this week. I will post what actually happens.

## Reddit

**Title:** Progress on Kavach: the scam-call decoy now sounds like the actual person, not a generic old man

A while ago I posted about Kavach, an app that listens during a call on a parent's phone, warns them in their child's voice when the call looks like a scam, alerts the family, and can take over the call to keep the scammer busy and collect evidence.

Here is what I have built since, and what is still unproven.

**The problem I was fixing**

When Kavach took over a call, it always played the same character: a confused elderly man. That breaks the moment the phone belongs to a mother, a 30-year-old, or anyone who does not talk like that. The scammer was just talking to one person and is now talking to someone else.

**What changed**

- The family says who the phone belongs to (a man or a woman, and an age group). The takeover uses that person's own cloned voice if they have recorded one, and a matching character.
- With the family's permission, Kavach studies the person's own side of their calls and keeps only the manner of speaking: how long their replies are and the small filler phrases they actually repeat. A phrase is kept only if the person really said it more than once. No names, numbers or call content are kept, and the family can switch it off or erase it.
- The safety rules did not move. The decoy still only ever says made-up details, and every reply is checked for anything that looks like a number, a code or an address before it is spoken.
- Replies are faster. On my test calls the decoy started speaking about 2.2 seconds after the caller stopped. I found a fixed 0.7 second wait and a database write sitting in the live call path, and took both out of the way.
- It is now multi-family: accounts, a pairing code for the parent's phone, and six languages (English, Spanish, Portuguese, German, French, Italian).

**What I have not proven yet**

- The new build has not been through real phone calls. The speed-up is from the code path, not yet measured on a live call.
- Learning from real calls depends on the phone being able to record the person's own side while it listens to the call directly. That works on paper and compiles; whether every phone allows it is what I am testing next.

Questions I would like opinions on:

1. Is "learn only the manner, keep no content" a line you would be comfortable with for a parent's phone?
2. For those who have handled these calls: what made you realise it was a scam, and how long did it take?
