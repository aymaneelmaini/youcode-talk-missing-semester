---
# To swap the subtitle, change the text after "The Missing Semester: " below. It is the only place.
title: "The Missing Semester: Code Is the Easy Part"
theme: default
colorSchema: light
transition: fade
mdc: true
fonts:
  sans: Space Grotesk
  serif: Anton
  mono: JetBrains Mono
layout: center
class: text-center
---

<div class="tag">YouCode · 2nd year talk</div>

# The Missing Semester:<br><span class="accent"><Subtitle /></span>

<p class="muted mt-8 text-xl">Aymane El Maini</p>

<!--
~32 min + Q&A. Smile, wait for the room to settle.

Intro in one line: "Salam! Today I'm not going to talk about me. I'm going to talk about you, one year from now."
-->

---
layout: center
class: act
---

<div class="act-num">01</div>
<div class="act-title">Graduation day</div>
<div class="act-mood">feeling: confident · 3 min</div>

<!--
ACT 1 — 3 minutes. Goal: make them feel ready. Confidence.
-->

---
layout: center
class: text-center
---

<div class="big">Close your eyes<br>for a second.</div>

<div class="darija">ghemmdo 3inikom</div>

<!--
"Close your eyes for a second." Actually wait until most of them do it. Laugh at the ones who don't.

"It's a year from now. You just got your YouCode diploma."
-->

---
layout: center
class: text-center
---

<div class="big">It's a year from now.<br>You just got your <span class="accent">diploma</span>. 🎓</div>

<!--
"It's a year from now. You just got your YouCode diploma." Let it land. Mabrouk.
-->

---
layout: center
---

<div class="tag">what you know</div>

<div class="grid grid-cols-3 gap-6 mt-4">
<div class="card">

```java
@RestController
class UserController {
  UserService service;
}
```

</div>
<div class="card">

```java
@Service
class UserService {
  UserRepository repo;
}
```

</div>
<div class="card">

```java
interface UserRepository
  extends JpaRepo<User> {}
```

</div>
</div>

<div class="big mt-10 text-center" style="font-size:2.4rem">Clean. Simple. Compact. <span class="accent">×10 projects.</span></div>

<!--
"You know what code looks like. A controller, a service, a repository. Clean, simple, compact. You've built ten projects like that."
-->

---
layout: center
---

<Meme src="/memes/taken-2.jpg" top="I have a very particular" bottom="set of skills" caption="That's you. You're ready." />

<!--
Liam Neeson in Taken: "What I do have are a very particular set of skills."

"That's you. You're ready."

Remember this face. He comes back at the end.
-->

---
layout: center
class: text-center
---

<div class="big">Monday morning.<br><span class="accent">Your first job.</span></div>

<!--
"Monday morning, you start your first job."

Transition straight into Act 2, no pause.
-->

---
layout: center
class: act
---

<div class="act-num">02</div>
<div class="act-title">Day one</div>
<div class="act-mood">feeling: shock · 7 min</div>

<!--
ACT 2 — 7 minutes. Goal: shock. One surprise at a time, let each one breathe.
-->

---
layout: center
---

<div class="tag">09:00</div>

```bash
$ git clone git@company:core/platform.git
$ cd platform && code .
```

<div class="big mt-8">You open it.</div>

<!--
"You get a laptop, you clone the repo, you open it."

PAUSE. Three full seconds. Then next slide.
-->

---
layout: center
---

<Meme src="/memes/this-is-fine.jpg" caption="kolchi mzyan. kolchi mzyan." />

<!--
"This is fine" dog. Let them laugh.

Then: "Let me show you what you found."
-->

---
layout: center
---

<div class="tag">surprise #1</div>

<div class="card font-mono text-left" style="max-width:40rem">
<div class="muted text-sm">PaymentManager.java</div>
<div class="text-6xl font-bold mt-2 accent">4,127 lines</div>
<div class="mt-4 text-sm">/** @author <span class="line-through">someone who left in 2017</span> */</div>
</div>

<div class="big mt-8" style="font-size:2.2rem">One class. Its author left years ago.</div>

<!--
"A class with 4,000 lines. Its author left the company years ago."

Ask the room: "Who here has written a class longer than 300 lines?" Then: "OK. Multiply by ten."
-->

---
layout: center
---

<div class="tag">surprise #2</div>

<div class="big" style="font-size:2.4rem">You look for the business logic.<br>Not a single <code>if</code>.</div>

<div class="card mt-8 text-left" style="max-width:36rem">

```text
rule "Block suspicious transfer"
  when
    $t : Transfer( amount > 10000 )
  then
    $t.block();
end
```

</div>

<div class="muted mt-4">It lives in a rule engine.</div>

<!--
"You look for the business logic and can't find a single if. It's in a rule engine."

No need to explain Drools. The point is: the logic is somewhere you didn't know existed.
-->

---
layout: center
---

<div class="tag">surprise #3</div>

<div class="big" style="font-size:2.4rem">A whole process isn't code at all.</div>

<div class="flex items-center gap-4 mt-10 font-mono">
  <div class="card">● start</div><span>→</span>
  <div class="card">validate</div><span>→</span>
  <div class="card" style="transform:rotate(45deg);padding:1.2rem">◇</div><span>→</span>
  <div class="card">notify bank</div><span>→</span>
  <div class="card">◉ end</div>
</div>

<div class="muted mt-8">It's a diagram. A workflow engine runs it.</div>

<!--
"A whole process isn't code at all. It's a diagram, and a workflow engine runs it."
-->

---
layout: center
---

<div class="tag">surprise #4</div>

<div class="grid grid-cols-2 gap-10 items-center">
<div>

<div class="card font-mono">🔍 Ctrl+Shift+F "exportReport"<br><span class="accent">0 results</span></div>

<div class="big mt-8" style="font-size:2rem">The feature works.<br>The code doesn't exist.</div>

<div class="muted mt-4">It's a plugin, loaded at runtime.</div>

</div>

<Meme class="pika" src="/memes/pikachu.jpg" />
</div>

<!--
"Features you can't find in the code, because they're plugins loaded at runtime."
-->

---
layout: center
---

<div class="tag">surprise #5</div>

<div class="card font-mono text-left" style="max-width:40rem">

```java
class XfrHdlrV2Impl extends AbstractMgrBase { ... }

// README.md: (empty)

@Disabled("flaky")
@Test void onlyTest() { ... }
```

</div>

<div class="big mt-8" style="font-size:2.2rem">No docs. One test. <span class="accent">Disabled.</span></div>

<!--
"Names that mean nothing to you. No documentation. One test, and it's disabled."
-->

---
layout: center
---

<Meme src="/memes/napoleon-skills.jpg" top="Remember your very particular set of skills?" bottom="yeah." />

<!--
Napoleon Dynamite: "Nunchuck skills, bow hunting skills, computer hacking skills."

"Remember your very particular set of skills? Yeah."

This is the callback to Liam. Wait for the laugh.
-->

---
layout: center
---

<div class="me-too">
<div class="tag">this happened to me too</div>

When I joined a payment platform for banks, I had never heard of a plugin architecture, Camunda or Drools.

I truly believed code was always clean, simple and compact.
</div>

<!--
Me too #1. Keep it short, under 30 seconds. This isn't my story, it's theirs.

"When I joined a payment platform for banks, I had never heard of a plugin architecture, Camunda or Drools. I truly believed code was always clean, simple and compact."
-->

---
layout: center
class: act
---

<div class="act-num">03</div>
<div class="act-title">The first meeting</div>
<div class="act-mood">feeling: lost · 6 min</div>

<!--
ACT 3 — 6 minutes. Goal: lost. Then the realization.
-->

---
layout: center
class: text-center
---

<div class="big">Wednesday.<br>Your first meeting with <span class="accent">the business</span>.</div>

<!--
"Wednesday. Your first meeting with the business team."
-->

---
layout: center
---

<div class="grid grid-cols-2 gap-10 items-center">
<Meme src="/memes/kabour-meeting.jpg" />
<div class="font-mono text-2xl leading-loose">
  <div v-click>"…the <span class="accent">settlement</span> window…"</div>
  <div v-click>"…after <span class="accent">clearing</span>…"</div>
  <div v-click>"…the <span class="accent">reconciliation</span> failed…"</div>
  <div v-click class="mt-6 text-3xl font-sans font-bold">*nods* · mafhemt walou</div>
</div>
</div>

<!--
Kabour in the meeting, understanding nothing.

They say words you've never heard: settlement, clearing, reconciliation. (Click each one in.) You write them down and nod.

Last click: "mafhemt walou" — do the nod yourself.
-->

---
layout: center
class: text-center
---

<div class="big">You could write code for days.</div>

<div v-click class="big mt-6 accent">But you can't explain what it does for anyone.</div>

<!--
"You could write code for days. But you can't explain what this code does for anyone."
-->

---
layout: center
---

<div class="big" style="font-size:2.8rem">The code isn't weird <span class="accent">by accident</span>.</div>

<div class="text-2xl mt-8 leading-relaxed">
<div v-click>The business is complicated.</div>
<div v-click>The code grew around it for ten years.</div>
<div v-click class="mt-4 font-bold">Every strange thing you found on day one<br>was someone solving a <span class="accent">real problem</span>.</div>
</div>

<!--
The realization, slowly: "The code isn't weird by accident. The business is complicated, and the code grew around it for ten years. Every strange thing you found on day one was someone solving a real problem."

This is the pivot of the whole talk. Slow down.
-->

---
layout: center
---

<div class="me-too">
<div class="tag">this happened to me too</div>

In banking, the business was the hardest wall I hit.

<strong>Not the code.</strong>
</div>

<!--
Me too #2. One sentence, then move on.

"In banking, the business was the hardest wall I hit. Not the code."
-->

---
layout: center
class: act
---

<div class="act-num">04</div>
<div class="act-title">The turn</div>
<div class="act-mood">feeling: rebuilding · 7 min</div>

<!--
ACT 4 — 7 minutes. Goal: rebuilding. Practical, concrete.
-->

---
layout: center
class: text-center
---

<div class="big">So what do you do?</div>

<div v-click class="text-2xl mt-8">You can't rewrite it.<br><span class="accent font-bold">It works, and people's money depends on it.</span></div>

<!--
"So what do you do? You can't rewrite it. It works, and people's money depends on it."
-->

---
layout: center
---

<div class="tag">what changes</div>

<ol class="steps">
  <li v-click><strong>You ask.</strong> Kill your ego: "I don't know what this is. Can you explain?" <span class="muted">5 min to ask. A week to guess.</span></li>
  <li v-click><strong>You read the code like history.</strong> <code>git log</code> and <code>git blame</code>: who changed what, and why.</li>
  <li v-click><strong>You learn the words.</strong> Keep a list of business terms. The code uses the same words.</li>
  <li v-click><strong>You don't remove what you don't understand.</strong> That "useless" code is usually there for a reason.</li>
  <li v-click><strong>You make small, safe changes.</strong> A test first. One small change. Then another.</li>
</ol>

<!--
Walk through what changes, one click at a time:

1. You ask. "You kill your ego and say: I don't know what this is. Can you explain? A question costs five minutes. Guessing costs a week." (Darija: ma t7echmch tsowel.)
2. You read the code like history. git log and git blame tell you who changed what and why. Every weird line was a decision once.
3. You learn the words. Keep a list of business terms, and slowly the code makes sense, because it uses the same words.
4. You don't remove what you don't understand. Before deleting a "useless" piece of code, find out why it's there.
5. You make small, safe changes. Add a test before touching anything. Then one small change. Then another.
-->

---
layout: center
class: text-center
---

<div class="big" style="font-size:2.6rem">Months pass.</div>

<div v-click class="text-2xl mt-8 leading-relaxed">A new junior joins. Opens the repo.<br>Their face looks <span class="accent font-bold">exactly like yours</span> did on day one.</div>

<div v-click class="text-2xl mt-6 font-bold">They ask you a question. And you know the answer.</div>

<!--
"Months pass. One day a new junior joins, opens the repo, and their face looks exactly like yours did on day one. They ask you a question, and you know the answer."
-->

---
layout: center
---

<Meme src="/memes/kabour-lahbib.gif">
  <span class="meme-label" style="left:3%">you, months later</span>
  <span class="meme-label" style="right:3%">new junior</span>
</Meme>

<style>
.meme-label {
  position: absolute;
  top: 4%;
  background: var(--ink);
  color: var(--paper);
  font-family: 'JetBrains Mono', monospace;
  padding: 0.2rem 0.6rem;
  border-radius: 6px;
  font-size: 0.85rem;
}
</style>

<!--
Kabour explaining things to Lahbib: that's you now, and the new junior hanging on every word. Let the GIF play.
-->

---
layout: center
---

<div class="me-too">
<div class="tag">this happened to me too</div>

At my next company, I started by learning the business first.

I ended up owning the context of a big service, and <strong>nobody could beat me there.</strong>
</div>

<!--
Me too #3. "At my next company, I started by learning the business first. I ended up owning the context of a big service, and nobody could beat me there."
-->

---
layout: center
class: act
---

<div class="act-num">05</div>
<div class="act-title">Back to today</div>
<div class="act-mood">feeling: hope · 4 min</div>

<!--
ACT 5 — 4 minutes. Goal: hope. Bring them back to the room.
-->

---
layout: center
class: text-center
---

<div class="big">Open your eyes.</div>

<div class="darija">7ello 3inikom</div>

<div v-click class="text-2xl mt-10">You're still here, in second year.<br><span class="accent font-bold">That day hasn't happened yet. You have time.</span></div>

<!--
"Open your eyes. You're still here, in second year. Good news: that day hasn't happened yet, and you have time to get ready."
-->

---
layout: center
---

<div class="tag">start now</div>

<div class="grid grid-cols-3 gap-6">
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">1</div>
    <div class="font-bold text-xl">Learn fundamentals, not just frameworks.</div>
    <div class="muted mt-2">Any strange tool is learnable when you know what's underneath.</div>
  </div>
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">2</div>
    <div class="font-bold text-xl">Read code you didn't write.</div>
    <div class="muted mt-2">Open source is the best training for day one.</div>
  </div>
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">3</div>
    <div class="font-bold text-xl">When something looks weird, ask why it exists.</div>
    <div class="muted mt-2">There's almost always a reason. Usually it's the business.</div>
  </div>
</div>

<!--
Three things to start now:
1. Learn fundamentals, not just frameworks. Any strange tool is learnable when you understand what's underneath.
2. Read code you didn't write. Open source projects are the best training for day one.
3. When something looks weird, ask why it exists. There's almost always a reason, and usually it's the business.
-->

---
layout: center
---

<Meme src="/memes/hakimi-panenka.jpg">
  <span class="meme-label" style="left:3%;top:6%;bottom:auto">you, one year from now</span>
  <span class="meme-label" style="right:3%;top:6%;bottom:auto">a 4,000-line class</span>
</Meme>

<div class="text-2xl mt-6 font-bold text-center">Calm. Panenka. <span class="accent">Dima Maghrib.</span></div>

<style>
.meme-label {
  position: absolute;
  background: var(--ink);
  color: var(--paper);
  font-family: 'JetBrains Mono', monospace;
  padding: 0.3rem 0.8rem;
  border-radius: 6px;
  font-size: 1.1rem;
}
</style>

<!--
Hakimi's Panenka against Spain, World Cup 2022. Pure calm under pressure.

"That's you, a year from now. The codebase dives one way, you chip it straight down the middle."

Let the room cheer, then go to Liam.
-->

---
layout: center
---

<Meme src="/memes/taken-2.jpg" caption="Your very particular set of skills won't be a framework. It'll be walking into code you've never seen, and making sense of it." />

<!--
Back to Liam Neeson. Full circle.

"Your very particular set of skills won't be a framework. It'll be walking into code you've never seen, and making sense of it."
-->

---
layout: center
class: text-center
---

<div class="big" style="font-size:2.6rem">At school, you write code <span class="muted">from scratch</span>.<br>At work, you walk into code <span class="accent">you've never seen</span>.</div>

<div class="text-2xl mt-10 font-bold">Learning to do that is the missing semester.</div>

<!--
The line they leave with. Say it slowly, then stop talking for a beat.
-->

---
layout: center
class: act text-center
---

<div class="act-title">Chokran YouCode 🙏</div>

<div class="font-mono mt-8 text-xl">
  <div><span class="accent">aymaneelmaini.com</span></div>
  <div>github.com/<span class="accent">aymaneelmaini</span></div>
  <div>linkedin.com/in/<span class="accent">aymane-el-maini</span></div>
</div>

<div class="act-num mt-10" style="font-size:5rem">Questions?</div>

<!--
Chokran YouCode, show website, GitHub and LinkedIn, open Q&A (~5 min).
-->
