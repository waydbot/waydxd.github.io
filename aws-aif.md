
# **How I Passed the AWS AI Practitioner (AIF‑C01) in 1 Day**
(…or 3 days, but I spent 2 of them doing absolutely nothing)

I didn’t plan to take the AWS AI Practitioner exam on short notice — I only took it cuz I got a free voucher and didn’t want to waste it. But with academic stuff going on, I procrastinated until the last minute and decided to see if I could speedrun the whole thing in one day.

Spoiler: it is.

Here’s exactly how I did it, what I used, and what I’d recommend if you want to fast‑track your own prep.

---

## **🎯 Prerequisites (Why 1 Day Was Enough for Me)**

This approach works **only** if you already have:

- A solid ML foundation (college courses or equivalent)
- Some hands‑on experience building modern AI applications
- Basic familiarity with cloud concepts

If you’re brand new to ML or AWS, you’ll need more time. But if you’re already comfortable with the fundamentals, this exam is more about **service awareness** than deep technical detail.

---

## **📚 Study Materials I Used**

### **1. Andrew Brown’s AIF‑C01 Video**  
YouTube: [https://youtu.be/WZeZZ8_W-M4?si=iuven2guDG6RNRtR](https://youtu.be/WZeZZ8_W-M4?si=iuven2guDG6RNRtR)  
I only watched the beginning — it’s good, but honestly a bit long if you’re rushing.

### **2. GitHub Summary Notes**  
`https://github.com/vicsz/aif-c01-study-notes` [(github.com in Bing)](https://www.bing.com/search?q="https%3A%2F%2Fgithub.com%2Fvicsz%2Faif-c01-study-notes")  
A surprisingly useful community-made summary. Great for quick scanning.

### **3. AWS Official Practice Paper**  
This is essential. It shows you the *style* of questions AWS likes to ask.

### **4. NotebookLM**  
I fed it the above sources and generated:
- Flashcards  
- Quizzes  
- Quick explanations  

This was *shockingly* effective for rapid reinforcement.

---

## **⚡ My 1‑Day Study Plan**

### **1. Skim a Prep Video (30–60 min)**  
I started with Andrew Brown’s video, but honestly, if you’re in a hurry, the **AWS official exam prep video** is enough.

Goal:  
- Understand the scope  
- Know what services exist  
- Get a feel for the exam’s “vibe”

Don’t overthink it — this is just orientation.

---

### **2. Drill NotebookLM Flashcards & Quizzes (1–2 hours)**  
This was the most efficient part of my prep.

NotebookLM helped me:
- Reinforce definitions  
- Compare similar services  
- Memorize Titan vs Nova vs Bedrock vs SageMaker roles  
- Practice scenario-style questions  

It’s like having a personal tutor that only teaches the content you care about.

---

### **3. Do the AWS Practice Paper (1 hour)**  
This is where everything clicks.

The practice paper teaches you:
- How AWS phrases questions  
- What they consider “best practice”  
- Which services they expect you to know at a high level  

If you can score comfortably here, you’re basically ready.

---

### **4. Quick Review of GitHub Notes (20–30 min)**  
I skimmed the GitHub summary to patch any weak spots.

This is especially useful for:
- Titan model variants  
- Nova family differences  
- Responsible AI concepts  
- Guardrails  
- A2I  
- High-level Bedrock architecture  

---

## **🧠 Bonus Hack: When You Don’t Understand Something, Ask an LLM to “説人話”**

This was honestly my secret weapon.

Whenever I hit a term I didn’t fully get — especially AWS-specific jargon — I just copied it and pasted it into a good LLM chat with:

**“<term> 説人話”**  
(Or use your own mother language.)

Examples:  
- “AWS CloudTrail 説人話”  
- “Amazon A2I 説人話”  
- “Bedrock Guardrails 説人話”

This forces the model to explain the concept in the simplest, most human way possible. Perfect for fast comprehension without drowning in documentation.

---

## **5. Take the Exam**

By this point, you’ll recognize most of the question patterns.

The exam is:
- Mostly conceptual  
- Not deeply technical  
- Very service-awareness oriented  
- Heavy on responsible AI, governance, and model selection  

If you’ve done ML before, many questions feel intuitive.

---

## **🏅 Result**

I passed with 827/1000 — and here’s the badge:  
[https://www.credly.com/badges/4a730a13-5d26-4adf-a5c9-0bfa01c925d5/public_url](https://www.credly.com/badges/4a730a13-5d26-4adf-a5c9-0bfa01c925d5/public_url)

---

## **💭 Final Thoughts (a.k.a. How AWS Tries to Trick You)**

One thing I noticed during the exam is that most questions follow a very predictable pattern:

### **1. Four options → two are obviously irrelevant**  
AWS loves giving you:
- Two answers that are so off-topic you can eliminate them instantly  
- Two answers that *sound* reasonable  

This already cuts your mental load in half.

### **2. The remaining two options feel similar — but only one actually solves the problem**  
A lot of questions are phrased like:

> “You want to fix X. Which option should you choose?”

Sometimes both remaining answers *could* help, but only one actually **does the full job**.  
AWS wants the option that directly addresses the requirement, not something that “might help if you combine it with other steps”.

### **3. Watch out for the “least development effort” trap**  
This shows up a lot.

Some answers are:
- Very low effort  
- But don’t actually achieve what the question needs  

Others require slightly more setup but actually solve the problem.

AWS will always prefer:
- **The simplest option that fully meets the requirement**  
not  
- The laziest option that doesn’t work

So when you see “least development effort”, don’t just pick the easiest-sounding one — pick the one that is both **low effort AND correct**.

### **4. If two answers seem correct, choose the one that aligns with AWS best practices**  
AWS has a very specific worldview:
- Managed services > self-managed  
- Bedrock > building your own model hosting  
- Guardrails > writing your own filters  
- A2I > building your own human review pipeline  

If you’re torn between two answers, pick the one that feels more “AWS-native”.


