---
theme: seriph
background: https://cover.sli.dev
title: Adopting AI Assisted SDLC - What We Know Today
info: |
  ## Adopting AI Assisted SDLC
  What We Know Today - Lessons from the Hive Team
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 35min
htmlAttrs:
  style: |
    @import url('https://fonts.googleapis.com/css2?family=Caveat:wght@400;700&display=swap');
---

# AI Assisted SDLC
## What We Know _Today_

##### _Yotam Manor, Hive Team_

###### January 2026

<!--
Welcome slide - introduce the topic and set expectations
-->

---
transition: none
layout: default
class: text-center
---

# Introduction

<div class="mt-6">
  <img src="https://media.licdn.com/dms/image/v2/D4E12AQH61zjX7Cem8Q/article-inline_image-shrink_1000_1488/B4EZuEPQhWHUAQ-/0/1767450151349?e=1771459200&v=beta&t=SzcmTYYg9gErqJEN-2N3sPeqStMR7yzEtya962l2ftw" alt="Agentic Coding Ladder" class="max-w-4xl mx-auto rounded-lg shadow-lg" style="display: block; width: 94%; height: auto; max-width: 56rem;" />
  <div class="mt-2 text-xs text-gray-500 text-center">
    <a href="https://www.linkedin.com/pulse/from-promise-practice-how-engineering-leaders-unlock-budowski-tal-jn5re/" target="_blank" class="hover:text-gray-300">From Promise to Practice: How Engineering Leaders Unlock</a>
  </div>
</div>

---
transition: none
layout: default
class: text-center
---

# Introduction


<div class="mt-6 relative">
  <div class="absolute top-[68%] left-[0%] transform -translate-y-1/2 z-10 flex items-center gap-2">
    <span class="text-blue-400 text-lg" style="font-family: 'Kalam', 'Caveat', 'Comic Sans MS', cursive; font-weight: bold; text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8), -1px -1px 2px rgba(0, 0, 0, 0.8), 1px -1px 2px rgba(0, 0, 0, 0.8), -1px 1px 2px rgba(0, 0, 0, 0.8);">You Are Here</span>
    <svg width="80" height="30" viewBox="0 0 80 30" class="text-blue-400">
      <path d="M 0 15 L 60 15 M 50 5 L 60 15 L 50 25" stroke="currentColor" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" />
    </svg>
  </div>
  <img src="https://media.licdn.com/dms/image/v2/D4E12AQH61zjX7Cem8Q/article-inline_image-shrink_1000_1488/B4EZuEPQhWHUAQ-/0/1767450151349?e=1771459200&v=beta&t=SzcmTYYg9gErqJEN-2N3sPeqStMR7yzEtya962l2ftw" alt="Agentic Coding Ladder" class="max-w-4xl mx-auto rounded-lg shadow-lg" style="display: block; width: 94%; height: auto; max-width: 56rem;" />
  <div class="mt-2 text-xs text-gray-500 text-center">
    <a href="https://www.linkedin.com/pulse/from-promise-practice-how-engineering-leaders-unlock-budowski-tal-jn5re/" target="_blank" class="hover:text-gray-300">From Promise to Practice: How Engineering Leaders Unlock</a>
  </div>
</div>


---
transition: slide-up
layout: default
class: text-center
---

# Introduction



<div class="mt-6 relative">
  <div class="absolute top-[60%] left-[3%] transform -translate-y-1/2 z-10 flex items-center gap-2">
    <span class="text-blue-600 text-lg" style="font-family: 'Kalam', 'Caveat', 'Comic Sans MS', cursive; font-weight: bold; text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8), -1px -1px 2px rgba(0, 0, 0, 0.8), 1px -1px 2px rgba(0, 0, 0, 0.8), -1px 1px 2px rgba(0, 0, 0, 0.8);">Hive Here</span>
    <svg width="80" height="30" viewBox="0 0 80 30" class="text-blue-600">
      <path d="M 0 15 L 60 15 M 50 5 L 60 15 L 50 25" stroke="currentColor" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" />
    </svg>
  </div>
  <div class="absolute top-[68%] left-[0%] transform -translate-y-1/2 z-10 flex items-center gap-2">
    <span class="text-blue-400 text-lg" style="font-family: 'Kalam', 'Caveat', 'Comic Sans MS', cursive; font-weight: bold; text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8), -1px -1px 2px rgba(0, 0, 0, 0.8), 1px -1px 2px rgba(0, 0, 0, 0.8), -1px 1px 2px rgba(0, 0, 0, 0.8);">You Are Here</span>
    <svg width="80" height="30" viewBox="0 0 80 30" class="text-blue-400">
      <path d="M 0 15 L 60 15 M 50 5 L 60 15 L 50 25" stroke="currentColor" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" />
    </svg>
  </div>
  <img src="https://media.licdn.com/dms/image/v2/D4E12AQH61zjX7Cem8Q/article-inline_image-shrink_1000_1488/B4EZuEPQhWHUAQ-/0/1767450151349?e=1771459200&v=beta&t=SzcmTYYg9gErqJEN-2N3sPeqStMR7yzEtya962l2ftw" alt="Agentic Coding Ladder" class="max-w-4xl mx-auto rounded-lg shadow-lg" style="display: block; width: 94%; height: auto; max-width: 56rem;" />
  <div class="mt-2 text-xs text-gray-500 text-center">
    <a href="https://www.linkedin.com/pulse/from-promise-practice-how-engineering-leaders-unlock-budowski-tal-jn5re/" target="_blank" class="hover:text-gray-300">From Promise to Practice: How Engineering Leaders Unlock</a>
  </div>
</div>



---
transition: slide-left
layout: image
class: text-center
---

# How to Code with Agents?

No BS, no hype, pinky promise 🤞


---
transition: slide-up
layout: image
class: text-center
---


<div class="mt-8">
  <img src="/images/image4.png" alt="Explicit User Prompt" class="max-w-4xl mx-auto rounded-lg shadow-lg" style="display: block; width: 60%; height: auto; max-width: 40rem; max-height: 400px; object-fit: contain;" />
</div>

<div class="mt-6 text-sm text-gray-400">
<a href="https://steipete.me/posts/just-talk-to-it" target="_blank" class="hover:text-white">Just Talk to It</a>
</div>

---
transition: slide-left
layout: two-cols
class: text-left
---

# Context Engineering Primitives:

- Rules
- MCPs
- Commands
- Skills
- Prompts

::right::

<div class="flex items-center justify-center h-full">
  <span class="text-9xl">🤯</span>
</div>

---
layout: center
transition: slide-left
---

# Let's simplify


---
transition: slide-left
layout: image
class: text-center
---

# Always Apply Rule

AKA AGENT

<div class="mt-8">
  <img src="/images/image2.png" alt="Writing Good Documentation" class="max-w-4xl mx-auto rounded-lg shadow-lg" />
</div>

<div class="mt-6 text-sm text-gray-400">
📚 <a href="https://www.humanlayer.dev/blog/writing-a-good-claude-md" target="_blank" class="hover:text-white">Writing a Good Claude.md</a>
</div>


Here goes:  **Always** True,  **Always** Relevant

---
layout: center
transition: slide-left
---

# Skills
- AKA Rules w. Apply Intelligently
- AKA MCPs without communication protocol
- AKA Commands a model can decide to use independently


Here goes: **Always** True, **Sometimes** Relevant


---
layout: center
transition: slide-left
---

# Commands
- AKA Manual only skills
- AKA Rules with apply:false

Here goes: **Sometimes** True - Runbooks, Workflows, SOPs 


---
layout: center
transition: slide-left
---

# Tie it all together - Explicit User Prompt

Explicit reference in user prompt: 

> `/build-feature` X with skill `@python`, make sure to see examples in `@prev_feature_that_looks_similar.py`

---
layout: center
transition: slide-left
---
But Also

---
transition: slide-up
layout: image
class: text-center
---


<div class="mt-8">
  <img src="/images/image4.png" alt="Explicit User Prompt" class="max-w-4xl mx-auto rounded-lg shadow-lg" style="display: block; width: 60%; height: auto; max-width: 40rem; max-height: 400px; object-fit: contain;" />
</div>

<div class="mt-6 text-sm text-gray-400">
<a href="https://steipete.me/posts/just-talk-to-it" target="_blank" class="hover:text-white">Just Talk to It</a>
</div>

---
transition: slide-up
layout: image
class: text-center

---

# Feature Development Workflow


## Plan -> Execute -> Review -> Compound


<div class="mt-6 text-sm text-gray-400">
📚 <a href="https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents?trk=feed_main-feed-card_feed-article-content" target="_blank" class="hover:text-white">Compound Engineering: How Every Codes with Agents</a>
</div>



---
transition: slide-up
layout: image
class: text-center
---

# Discussion

---
transition: slide-up
layout: center
class: text-left
---

# Resources

- [AI Adoption Ladder](https://www.linkedin.com/pulse/from-promise-practice-how-engineering-leaders-unlock-budowski-tal-jn5re/) -> https://www.linkedin.com/pulse/from-promise-practice-how-engineering-leaders-unlock-budowski-tal-jn5re/

- [Just Talk to It](https://steipete.me/posts/just-talk-to-it) -> https://steipete.me/posts/just-talk-to-it

- [Writing a Good Claude.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) -> https://www.humanlayer.dev/blog/writing-a-good-claude-md

- [Compound Engineering](https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents) ->  https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents

- [AGENTS.md](https://agents.md/) -> https://agents.md/

- [Skills](https://skills.sh/)  ->  https://skills.sh/

- [Good Code Reviews](https://www.seangoedecke.com/good-code-reviews/) ->  https://www.seangoedecke.com/good-code-reviews/