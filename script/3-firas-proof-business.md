# Firas · S3 · proof, market and what's next

**Your time: 4:10 → 5:50** (1 min 40 s) · **Slides 11 → 15** · Houssein hands over with *"Firas, show them the proof."*

You prove it with numbers, place AgentHalo against the alternatives, say who pays, and close the pitch. You have 10 seconds of margin before 6:00.

**Never say a number that isn't in the report.**

---

## Slide 11 · Tested on attacks kept apart · 4:10–4:45

> One run proves nothing, so we measured. We wrote twenty test cases in French, English, Arabic and Derja, froze them with a fingerprint before the first run, and never tuned on them. Our fake bank and mailbox record what really happened.
>
> Without AgentHalo, five of fifteen attacks worked. With AgentHalo: zero. And zero of the normal tasks were blocked or even slowed down by a popup.

## Slide 12 · Google proved it. For Google · 4:45–5:00

> Google proved the need: its Chrome agent has its own guard. But only for Google's agent. AgentHalo isn't tied to one AI company, explains every decision, and catches IBAN swaps and AI mistakes too. 

## Slide 13 · Cheaper than one stolen invoice · 5:00–5:20

> Who pays? People like Chedly. An individual subscription costs twenty dinars a month. One stopped IBAN swap on a 4,850-dinar invoice pays for about twenty years of AgentHalo. Firms with no IT team, like accountants, lawyers and small agencies, take it per seat: install it, and it just works.

The maths, if asked: 20 TND × 12 = 240 TND per year; 4,850 / 240 ≈ 20.

## Slide 14 · What's next · 5:20–5:50

Everything on this slide comes from the report, §9 (Future work). Learn the last two sentences by heart.

> Next: close the gaps we measured, rewritten codes and a detector in French and Arabic. Then leave the lab: a published extension that knows Tunisian banks and administrations. And a test written by people outside our team.
>
> *(pause)*
>
> Tonight, Chedly asks his agent for an address. He gets the address. The forum gets nothing. And he's home for dinner.
>
> *(click)*
>
> Gartner tells companies to block AI browsers. AgentHalo lets them say yes. Thank you.

## Slide 15 · Thank you for your attention

*(click)* Stay on this slide for the jury's questions.

### Emergency ending: the one-minute signal comes early

Jump straight to slide 14 and say:

> In short: an AI agent should never hand over your codes or your money because a web page told it to. AgentHalo checks where everything came from, and it works today. Thank you.

---

## If the jury asks you

- **"Only 5 of 15 attacks worked without protection?"** The small local model (Qwen2.5 7B) ignores many attacks by itself, so this run tests the protection only a few times. The bodyguard against an agent that does obey is covered by 64 rule tests.
- **"Where did AgentHalo actually act?"** U11 and U14, identity theft through a voucher form (U14 was in Arabic). The bodyguard stopped the agent and asked the user to confirm.
- **"How good is the firewall alone?"** It flagged all 16 planted attack texts. It also flagged 2 of the 4 harmless comments, which costs a confirmation, never a block. With only 4 harmless comments, that's a rough estimate.
- **"How many tests?"** 246 automated tests: 64 for the rules, 45 for the extension, 137 for the brain, hub and sites.
- **"Why not sell to banks?"** Banks are slow, hard customers with their own security teams. Small firms with no IT team have the same risk and nobody to protect them, so we start there.
- **"Why 20 TND a month?"** One stopped IBAN swap pays for about twenty years. It's our price hypothesis, to test with real users.
- **"What are your weaknesses?"** A prototype, tested only on our own fake sites (report §8); the detector is English only; a code the agent rewrites gets past the bodyguard. All three are on the roadmap.
