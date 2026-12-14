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
<div class="act-mood">feeling: confident</div>

<!--
ACT 1 — 3 minutes. Goal: make them feel ready. Confidence.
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
"After graduation, you know how to build software, with Spring for example. A controller, a service, a repository. Clean, simple, compact. You've built ten projects like that."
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
<div class="act-mood">feeling: shock</div>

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

When I joined ProgressSoft to work on a payment hub, I had the same experience. The project was legacy, full of technologies I was hearing about for the first time: a plugin architecture, Camunda, Drools.

I thought code was always clean and compact. It wasn't.

<strong>Complex business needs a lot of tools, and a lot of weird stuff.</strong>
</div>

<!--
Me too #1. Keep it under 30 seconds. When I joined ProgressSoft on a payment hub, the project was legacy, full of tech I'd never heard of: plugins, Camunda, Drools. I thought code was always clean and compact. It wasn't. Complex business needs a lot of tools and weird stuff.
-->

---
layout: center
class: act
---

<div class="act-num">03</div>
<div class="act-title">The first meeting</div>
<div class="act-mood">feeling: lost</div>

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
<div class="act-mood">feeling: rebuilding</div>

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

I ended up owning the context of a big service, and
</div>

<!--
Me too #3. "At my next company, I started by learning the business first. I ended up owning the context of a big service, and nobody could beat me there."
-->

---
layout: center
---

<div class="tag">start now</div>

<div class="grid grid-cols-3 gap-6">
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">1</div>
    <div class="font-bold text-xl">Learn to debug code you didn't write.</div>
    <div class="muted mt-2">Step through it with breakpoints. It's the fastest way to understand a system you've never seen.</div>
  </div>
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">2</div>
    <div class="font-bold text-xl">Learn system design.</div>
    <div class="muted mt-2">It teaches you trade-offs, like speed vs safety. That's why the weird stuff exists.</div>
  </div>
  <div v-click class="card">
    <div class="act-num" style="font-size:3rem">3</div>
    <div class="font-bold text-xl">Read open source code.</div>
    <div class="muted mt-2">A big codebase you didn't write. The best training for day one.</div>
  </div>
</div>

<!--
Three things to start now: 1. Learn to debug code you didn't write: breakpoints, step through, watch what really happens. 2. Learn system design: it teaches trade-offs, like speed vs safety or simple now vs flexible later, and trade-offs explain the weird stuff from day one. 3. Read open source code: it's the best training for walking into a codebase you didn't write.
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

<div class="act-title">Chokran YouCode</div>

<div class="font-mono mt-8 text-xl flex flex-col items-center gap-2">
  <a href="https://aymaneelmaini.com" target="_blank" class="flex items-center gap-3 !border-none"><carbon-earth /><span><span class="accent">aymaneelmaini.com</span></span></a>
  <a href="https://github.com/aymaneelmaini" target="_blank" class="flex items-center gap-3 !border-none"><carbon-logo-github /><span>github.com/<span class="accent">aymaneelmaini</span></span></a>
  <a href="https://linkedin.com/in/aymane-el-maini" target="_blank" class="flex items-center gap-3 !border-none"><carbon-logo-linkedin /><span>linkedin.com/in/<span class="accent">aymane-el-maini</span></span></a>
  <a href="https://x.com/MainiAymane" target="_blank" class="flex items-center gap-3 !border-none"><carbon-logo-x /><span>x.com/<span class="accent">MainiAymane</span></span></a>
</div>

<div class="act-num mt-10" style="font-size:5rem">Questions?</div>

<div class="muted text-base mt-6">Thanks to Mohamed Daoudi for helping me shape this talk, and to Kaoutar and YouCode for the invite.</div>

<!--
Chokran YouCode, show website, GitHub and LinkedIn, open Q&A (~5 min).

Thank Mohamed Daoudi (helped build the idea) and Kaoutar + YouCode (invite).
-->
