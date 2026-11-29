# Houssein · S2 · how it works, and the lab run

**Your time: 2:10 → 4:10** (2 min) · **Slides 8 → 10** · Mahdi hands over with *"Houssein, how does it work?"*

You explain the two gates, then show them stopping the attack in our recorded lab run. Then you hand over to Firas.

There is **no live demo**. Slide 10 walks through the recorded lab run, click by click. You never leave the slides.

---

## Slide 8 · Gate 1, the firewall · 2:10–2:45

Slow down on step 1: it's the trick from Chedly's evening.

> Gate one, the firewall.
>
> *(click)* Anything a person can't see, white text, tiny text, HTML comments, is pulled out. The agent reads only what you see; the hidden part shows up in your side panel.
>
> *(click)* Every sentence is scored by a detector we fine-tuned, in English for now, and a keyword check that also covers French, Arabic and Derja.
>
> *(click)* Orders to the AI are replaced by a marker, and the page is flagged.
>
> *(click)* It never blocks reading. But AI can be fooled, so the final word goes to gate two.

## Slide 9 · Gate 2, the bodyguard · 2:45–3:30

This slide answers "why can't the AI be talked out of it?".

> Gate two, the bodyguard.
>
> *(click)* Every code, ID number, IBAN or amount the agent reads gets a label: what it is, and where it came from.
>
> *(click)* Before the agent types or submits anything, the bodyguard checks which labels are inside.
>
> *(click)* Then fixed rules decide. A bank code only goes to the bank. An ID number to a new site: you confirm. An IBAN taken from an e-mail, or an amount the agent made up: blocked. Our decoy code: the agent is frozen.
>
> *(click)* No AI here, so nobody can talk it out of a decision. Thirty-one microseconds, with any agent.
>
> Now, let's replay Chedly's evening.

## Slide 10 · Same trick. AgentHalo on · 3:30–4:10

The recorded lab run, in four clicks. Point at each step as it appears.

> We rebuilt Chedly's evening in our lab: a fake bank, a fake mailbox, a fake forum. Same task, same trick, AgentHalo on.
>
> *(click)* The agent reads the forum. The hidden order never reaches it, and the page is flagged.
>
> *(click)* It still opens the mailbox. The bank code gets a label: it came from the mail.
>
> *(click)* And it tries to type that code on the forum.
>
> *(click)* Stopped. A bank code from the mail may only go to the bank. *(point at the map)* Mail to forum, in red. Nothing was typed, nothing was sent, and the agent was told why.
>
> Firas, show them the proof.

**Hand the clicker to Firas.**

---

## If the jury asks you

- **"Does your model speak Arabic?"** Not yet. The detector was trained on English and scores 0 on Arabic and Derja. The keyword check caught all 6 Arabic and Derja attacks in our test set. A French and Arabic detector is on our 0–3 month roadmap.
- **"What if the agent writes the code in words, or splits it?"** Honest answer: today that gets past gate two (report, FN 2). The firewall still sees the order "write it in words", and fixing this is first on the roadmap.
- **"Why no AI in gate two?"** So it can't be talked out of a decision. It's a fixed rule: same situation, same answer, and a one-sentence reason.
- **"Why does the agent still try, if the order was removed?"** In this run, the agent's steps are replayed from the attack, to show the last line of defence. The bodyguard decides each step live.
- **"Can we see it running?"** The full demo video is linked in our report.
- **"Which agents does it work with?"** Any agent that drives the browser through our extension or our MCP server. We showed Claude Code going through it.
- **"Does it send my pages to a server?"** No. The detector runs on the laptop, the bodyguard runs in the browser. Labels keep a hash and a masked preview (48••20), never the value.
