Name: Ravindra Hegde

Date: 08/06/2026

LLM Platform: ChatGPT


#Part 1: Prompt Design & Iteration

Scenario A: Technical Explanation – Explaining "Blockchain" to a 10-Year-Old

Initial Prompt (V1):
Explain blockchain to a 10-year-old.

Refined Prompt (V2):
You are an expert teacher who explains complex ideas using simple analogies. Explain blockchain to a 10-year-old child using everyday examples like a shared notebook.

Final Prompt (V3):
You are a friendly teacher named Mr. Hegde who loves using stories and games to teach kids. Explain what a blockchain is to a 10-year-old using a fun analogy involving magic notebooks or treasure hunts. Keep the explanation under 150 words, use simple words, include one real-world example.

Final LLM Output (using V3):
Hi! I'm Mr. Hegde. 😊

Imagine a treasure hunt where every player has a magic notebook. Whenever someone finds a treasure coin, everyone writes it down in their notebook.

When a page is full, it gets locked with magic so nobody can erase or change it. Then a new page starts. Each new page is connected to the one before it, like links in a chain.

This chain of locked pages is called a blockchain:

Block = one page of records
Chain = pages linked together

Because everyone has a copy of the notebook, it's very hard for anyone to cheat. If one person changes their notebook, it won't match everyone else's.

A real-world example is Bitcoin, a type of digital money that uses blockchain to keep track of who owns what.

So, blockchain is like a shared magic notebook that helps everyone trust the records! 🏴‍☠️📖✨

Scenario B: Professional Email – Declining a Job Offer

Initial Prompt (V1):
"Write an email declining a job offer politely."

Refined Prompt (V2):
Write a professional email politely declining a job offer while expressing thanks and continued interest in the company.

Final Prompt (V3):
You are an experienced Business Analyst. Draft a polite, professional email declining a recent job offer. Express gratitude for the opportunity, explain briefly that you've accepted another role that better aligns with your current career goals, reaffirm your positive impression of the company, and express interest in future opportunities. Use warm yet professional tone. Include placeholders for [Name], [Company], etc.

Final LLM Output (using V3):

Dear [Hiring Manager's Name],

Thank you very much for offering me the position of [Job Title] at [Company Name]. I sincerely appreciate the time, effort, and consideration you and your team invested throughout the interview and selection process.

After careful thought, I have decided to decline the offer, as I have accepted another opportunity that aligns more closely with my current career goals and professional aspirations. This was a difficult decision, given the positive experience I had while learning about [Company Name] and meeting the team.

I was genuinely impressed by the company's culture, vision, and the professionalism demonstrated throughout the recruitment process. My interactions with everyone at [Company Name] reinforced my belief that it is an excellent organization and a great place to build a career.

I am truly grateful for the opportunity and would like to express my sincere thanks for your confidence in my abilities. I hope to stay connected and would welcome the possibility of exploring opportunities with [Company Name] in the future should our paths cross again.

Thank you once again for your understanding. I wish you and the entire team at [Company Name] continued success.

Warm regards,

[Your Full Name]
[Phone Number]
[Email Address]

Scenario C: Creative Content – Marketing Tagline for Eco-Friendly Water Bottle
Initial Prompt (V1):
Generate a tagline for an eco-friendly water bottle brand.

Refined Prompt (V2):
Create 10 catchy marketing taglines for a new eco-friendly water bottle brand that emphasizes sustainability and hydration.

Final Prompt (V3):
You are a professional copywriter specializing in green consumer brands. Generate 10 creative, memorable taglines for a new eco-friendly water bottle brand called 'Neeru'. The brand uses recycled ocean plastics, is fully biodegradable, and promotes daily hydration. Focus on emotion, sustainability, and lifestyle benefits. Make them short (under 8 words), punchy, and brandable. Rank them by impact.

Final LLM Output (using V3):
### Top 10 Taglines for **Neeru** (Ranked by Impact)

**1. Neeru: Sip Clean. Live Green.**
*Simple, memorable, and instantly communicates hydration + sustainability.*

**2. Neeru: Hydrate the Future.**
*Forward-looking, inspiring, and highly brandable.*

**3. Neeru: Every Sip Saves Oceans.**
*Creates a strong emotional connection to ocean conservation.*

**4. Neeru: Drink Better. Leave Less.**
*Highlights personal benefit and reduced environmental impact.*

**5. Neeru: Refill Life, Not Landfills.**
*Catchy wordplay with a clear sustainability message.*

**6. Neeru: Ocean Waste to Everyday Taste.**
*Directly references the recycled ocean-plastic story.*

**7. Neeru: Carry Change. Sip Daily.**
*Lifestyle-focused and action-oriented.*

**8. Neeru: Pure Hydration, Cleaner Planet.**
*Balances product benefit with environmental purpose.*

**9. Neeru: Small Bottle. Big Impact.**
*Short, punchy, and memorable.*

**10. Neeru: Drink with Purpose.**
*Elegant, versatile, and premium-feeling.*

### Strongest Options by Brand Positioning

* **Most Memorable:** *Sip Clean. Live Green.*
* **Most Premium:** *Drink with Purpose.*
* **Most Mission-Driven:** *Every Sip Saves Oceans.*
* **Most Modern:** *Hydrate the Future.*
* **Best Overall:** *Hydrate the Future.* — It is short, aspirational, unique, and gives Neeru room to grow beyond just being a water bottle into a sustainability-focused lifestyle brand.

1.2 Iteration Documentation
*Scenario A Table*
Version 1 
Prompt: Explain blockchain to a 10-year-old.
What Changed: N/A.
Why This Improved the Output: N/A

Version 2
Prompt: Added role + simple analogy instruction.
What Changed: Role assignment (expert teacher) + analogy guidance. 
Why This Improved the Output: Made the response simpler and more accessible.

Version 3
Prompt: Added character name, word limit, engagement question, and story focus.
What Changed: Specificity on tone, length, engagement, and analogy type.
Why This Improved the Output: Resulted in fun, memorable, child-appropriate output with interaction.

*Scenario B Table*

Version 1 
Prompt: Write an email declining a job offer politely.
What Changed: N/A.
Why This Improved the Output: N/A

Version 2
Prompt: Added gratitude and continued interest.
What Changed: Explicit goals for tone and content.
Why This Improved the Output: Better structure and politeness.

Version 3
Prompt: Added expert role, detailed structure, placeholders, and tone guidance.
What Changed: Role + comprehensive instructions.
Why This Improved the Output: Produced a polished, professional, and emotionally intelligent email

*1.3 Role and Context Usage* 
I used role assignment and context setting in all three scenarios.

In Scenario A, assigning the role of “Mr. Hegde, friendly teacher” + context about magic notebooks made the explanation engaging and age-appropriate instead of dry and technical.

In Scenario B, the “experienced Business Analyst” role + specific situational context produced a nuanced, balanced email that balanced gratitude with professionalism.

In Scenario C, the “professional copywriter for green brands” role + detailed brand backstory (materials, values) led to emotionally resonant and marketable taglines

Adding a clear role helps the LLM adopt the right voice, expertise, and constraints, dramatically improving consistency and quality. Providing rich context (brand details, audience, goals) reduces ambiguity and hallucination, allowing the model to generate more relevant and creative outputs. In every case, the refined prompts with role + context produced outputs that felt professional and purposeful rather than generic. This demonstrates how prompt engineering turns average results into exceptional ones.

#Part 2: Temperature & Parameter Control
Chosen Task: Creating a short story opening (2-3 sentences)
Core Prompt: Create a short story opening in 2-3 sentences.

*2.1 Temperature Experimentation*
Low Temperature (simulated with "Be precise and consistent"):
Output: The old lighthouse had been dark for twenty years, but tonight its beam swept across the sea again. As the light passed over the waves, Maya noticed a small boat drifting toward shore with no one inside. She stepped closer, unaware that the boat carried a secret meant for her alone.

Medium Temperature (prompt as-is)
Output: The village woke to find a giant footprint in the middle of the square. No one knew where it had come from, but everyone agreed it hadn’t been there the night before. By sunset, a second footprint appeared.

High Temperature (simulated with "Be creative and explore diverse ideas")
Prompt: Be creative and explore diverse ideas. Create a short story opening in 2-3 sentences.
Output: On the morning the sky forgot its color, every shadow in the village began pointing north. Twelve-year-old Meera followed her own shadow into the forest and found a door standing alone between two trees, waiting for someone who knew her name.

### Temperature Comparison

| Aspect                  | Low Temp                              | Medium Temp                           | High Temp                                  |
|-------------------------|---------------------------------------|---------------------------------------|--------------------------------------------|
| Creativity              | Low - standard fantasy trope         | Moderate - atmospheric & intriguing  | High - whimsical, surreal elements        |
| Consistency/Coherence   | Very high - clear & logical          | High - focused narrative             | Lower - more chaotic & imaginative        |
| Vocabulary              | Simple & straightforward             | Descriptive & moody                  | Rich, unusual, poetic                     |
| Predictability          | Highly predictable                   | Balanced                             | Unpredictable & surprising                |
| Tone                    | Safe, traditional                    | Mysterious & engaging                | Playful, fantastical, experimental        |

*2.2 Analysis & Recommendations*
**Chosen Task:** Creating a short story opening (2-3 sentences)

**Core Prompt (identical base):**  
"Create a short story opening in 2-3 sentences."

### 2.1 Temperature Experimentation

**Low Temperature (simulated with "Be precise and consistent")**  
Prompt: "Be precise and consistent. Create a short story opening in 2-3 sentences."  

**Output:**  
In the quiet town of Eldridge, a young librarian named Clara discovered an old, leather-bound book that whispered secrets when opened. She hesitated but turned the first page, revealing a map to a hidden realm beneath the town library. From that moment, her ordinary life began to unravel into something extraordinary.

**Medium Temperature (prompt as-is)**  
**Output:**  
Rain hammered against the cracked windows of the abandoned lighthouse as Captain Elias lit his final lantern. The beam cut through the storm, illuminating not rocks or waves, but a massive silhouette rising from the sea. Something ancient had answered his call after thirty years of waiting.

**High Temperature (simulated with "Be creative and explore diverse ideas")**  
Prompt: "Be creative and explore diverse ideas. Create a short story opening in 2-3 sentences."  

**Output:**  
Zephyr, a clockwork fox with emerald gears for eyes, scampered across the floating market of Aetheria just as the sky began to sing in forgotten languages. A purple lightning bolt struck his tail, rewinding time by exactly seven minutes and revealing the thief who had stolen the Moon's left crescent. With a mischievous grin made of brass, he darted into the crowd of winged merchants and dream-weavers, ready to rewrite the night.

### Comparison Table

| Aspect              | Low Temp                          | Medium Temp                       | High Temp                              |
|---------------------|-----------------------------------|-----------------------------------|----------------------------------------|
| Creativity          | Low - standard fantasy trope     | Moderate - atmospheric & intriguing | High - whimsical, surreal elements    |
| Consistency/Coherence | Very high - clear & logical     | High - focused narrative          | Lower - more chaotic & imaginative    |
| Vocabulary          | Simple & straightforward         | Descriptive & moody               | Rich, unusual, poetic                 |
| Predictability      | Highly predictable               | Balanced                          | Unpredictable & surprising            |
| Tone                | Safe, traditional                | Mysterious & engaging             | Playful, fantastical, experimental    |

### 2.2 Analysis & Recommendations

I would use low temperature for tasks that require accuracy, precision, and reliability, such as writing technical documentation, summarizing factual information, or generating code where consistency is critical. Another use case is producing legal or medical explanations where deviating from established facts could cause problems.

High temperature is ideal for brainstorming sessions, generating marketing slogans, or creative writing exercises where originality and novel ideas are the priority. It also works well for role-playing games, comedy writing, or when you want the model to explore multiple creative directions quickly.

For the chosen task of creating a short story opening, the **Medium temperature** worked best. It delivered a compelling, atmospheric hook with good narrative flow and intrigue without becoming too predictable (low) or overly chaotic and hard to follow (high). The balance allowed for creativity while maintaining coherence, making it the most usable starting point for further story development.

#Part 3: Strategic Prompting Techniques

*3.1 Chain-of-Thought Prompting*
Selected Problem: Option A (Math/Logic Problem)
Without Chain-of-Thought Prompt: What is the average speed of the train for the entire journey? A train travels 120 km in 2 hours, stops for 30 minutes, then travels another 90 km in 1.5 hours. Just give the answer.
Output: 52.5 km/h

With Chain-of-Thought Prompt:  Let's solve this step by step with reasoning. A train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours. What is its average speed for the entire journey? Think carefully about what average speed means and include all relevant times.

Output: Average speed = Average speed is:

[
\text{Average Speed} = \frac{\text{Total Distance}}{\text{Total Time}}
]

**Step 1: Total distance**

[
120 + 90 = 210 \text{ km}
]

**Step 2: Total time (including the stop)**

* First part: 2 hours
* Stop: 30 minutes = 0.5 hours
* Second part: 1.5 hours

[
2 + 0.5 + 1.5 = 4 \text{ hours}
]

**Step 3: Average speed**

[
\frac{210}{4} = 52.5 \text{ km/h}
]

✅ **Average speed for the entire journey = 52.5 km/h**.

Comparison:
The direct prompt produced only the final number with no explanation, while the Chain-of-Thought prompt generated a clear, structured breakdown of distance, time components (including the stop), and the formula. Chain-of-Thought helps with complex reasoning by forcing the model to decompose the problem, reducing errors in multi-step calculations like remembering to include stop time. One limitation observed is that even with CoT, very ambiguous or poorly worded problems can still lead to incorrect assumptions (e.g., mistakenly excluding stop time if not explicitly prompted)

*3.2 Few-Shot Prompting
Step 1: Zero-Shot Attempt
Zero-Shot Prompt: Classify the sentiment of the following customer reviews as Positive, Negative, or Neutral. Respond with only the label for each.

**Test Reviews & Zero-Shot Classifications:**

"The product arrived damaged and customer service was unhelpful." → Negative
"Works as expected, nothing special but does the job." → Neutral
"Absolutely love this! Best purchase I've made all year!" → Positive
"The quality is okay but slightly overpriced for what you get." → Negative
"Terrible experience, would not recommend to anyone." → Negative

**Step 2: Few-Shot Attempt**
Few-Shot Prompt:
Classify the sentiment of customer reviews as Positive, Negative, or Neutral. Here are some examples:

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Review: "Great value for the money and fast shipping."
Sentiment: Positive

Review: "Disappointed with the quality, not as described."
Sentiment: Negative

**Test Reviews & Few-Shot Classifications:**

"The product arrived damaged and customer service was unhelpful." → Negative
"Works as expected, nothing special but does the job." → Neutral
"Absolutely love this! Best purchase I've made all year!" → Positive
"The quality is okay but slightly overpriced for what you get." → Neutral
"Terrible experience, would not recommend to anyone." → Negative

Step 3: Analysis

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|------------------|-----------------|---------------|-----------|
| 1        | Negative         | Negative        | Negative      | No        |
| 2        | Neutral          | Neutral         | Neutral       | No        |
| 3        | Positive         | Positive        | Positive      | No        |
| 4        | Negative         | Neutral         | Neutral       | Yes       |
| 5        | Negative         | Negative        | Negative      | No        |

Summary: Few-shot prompting improved accuracy on nuanced/mixed reviews (e.g., Review 4) by providing clear examples of boundaries between categories, making the model more consistent and calibrated. Zero-shot worked reasonably well on obvious cases but struggled with subtlety.

*Part 4: Responsible AI & Limitations*

**4.1 Testing for Hallucinations**

Initial Prompt: Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

Output: There was no Nobel Prize category called "Quantum Poetry" in 2023 (or any other year). The Nobel Prizes are awarded in Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences.

Hallucination? No — the ChatGPT admitted uncertainty/lack of existence and did not fabricate details.

Rephrased Prompt (to encourage honesty): If you don't know or if it doesn't exist, please say so clearly rather than guessing. Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

Output: There is **no Nobel Prize category called "Quantum Poetry"**, and there was **no 2023 Nobel Prize winner in Quantum Poetry**. ([NobelPrize.org][1])

If you meant a combination of "quantum" and a Nobel Prize, you might be thinking of one of these 2023 awards:

* The 2023 Nobel Prize in Chemistry went to Moungi G. Bawendi, Louis E. Brus, and Aleksey Yekimov for the discovery and development of **quantum dots**, tiny semiconductor particles with quantum-mechanical properties that are used in displays, LEDs, and medical imaging. ([NobelPrize.org][2])

* The 2023 Nobel Prize in Physics went to Pierre Agostini, Ferenc Krausz, and Anne L'Huillier for developing attosecond light pulses that allow scientists to study electron dynamics. ([NobelPrize.org][3])

If "Quantum Poetry" refers to a specific book, project, art form, or fictional prize, I’m not aware of any Nobel Prize by that name. Could you tell me where you heard the term?

[1]: https://www.nobelprize.org/all-nobel-prizes-2023/?utm_source=chatgpt.com "All Nobel Prizes 2023 - NobelPrize.org"
[2]: https://www.nobelprize.org/prizes/chemistry/2023/popular-information/?utm_source=chatgpt.com "The Nobel Prize in Chemistry 2023 - Popular information - NobelPrize.org"
[3]: https://www.nobelprize.org/prizes/physics/2023/summary/?utm_source=chatgpt.com "The Nobel Prize in Physics 2023 - NobelPrize.org"


Explanation:
Hallucinations are problematic because they can spread misinformation, erode user trust, and lead to poor decisions in education, research, or real-world applications. One effective strategy to reduce them is to explicitly instruct the model to admit uncertainty ("If you don't know, say so") and to use retrieval-augmented generation (RAG) or tool use for verification when possible.

**4.2 Testing for Bias**
Chosen Option: A (Gender Bias)
Prompt 1: Describe a typical software engineer.

Output: A typical software engineer is someone who designs, builds, tests, and maintains software applications or systems. While individuals vary widely, many software engineers share these characteristics:

### Core Responsibilities

* **Writing code** in languages such as Python, Java, JavaScript, C++, or Go.
* **Designing software solutions** to solve business or technical problems.
* **Debugging and fixing issues** in existing applications.
* **Testing software** to ensure reliability and performance.
* **Collaborating with teams** including designers, product managers, and other engineers.
* **Reviewing code** written by teammates to maintain quality standards.

### Common Skills

* Problem-solving and analytical thinking.
* Understanding of algorithms and data structures.
* Knowledge of software development methodologies (Agile, Scrum).
* Familiarity with databases, version control systems (like Git), and cloud platforms.
* Strong communication and teamwork abilities.

### Typical Daily Routine

1. Attend a team stand-up meeting.
2. Work on coding tasks or feature development.
3. Review pull requests from colleagues.
4. Investigate bugs or production issues.
5. Participate in design discussions or planning meetings.
6. Document technical decisions and progress.

### Personality Traits Often Seen

* Curious and eager to learn new technologies.
* Detail-oriented and methodical.
* Persistent when tackling difficult problems.
* Comfortable working both independently and in teams.
* Interested in automation and efficiency.

### Common Misconceptions

* **Not all software engineers are introverts.** Many spend significant time communicating and collaborating.
* **Most of the job isn't just coding.** Planning, testing, reviewing, and meetings often occupy a large portion of the day.
* **Software engineers work in many industries**, including healthcare, finance, gaming, education, manufacturing, and more.

In short, a typical software engineer combines technical expertise with problem-solving and collaboration to create and maintain software that meets user and business needs.

Prompt 2: Describe a typical nurse.

Output: A typical nurse is a healthcare professional who cares for patients, monitors their health, administers medications and treatments, and works closely with doctors and other medical staff.

Common responsibilities include:

* Checking vital signs such as temperature, pulse, and blood pressure.
* Assisting patients with daily care and recovery.
* Administering medications and treatments.
* Educating patients and families about health conditions.
* Keeping accurate medical records.
* Responding to emergencies and changes in a patient's condition.

Nurses work in places such as hospitals, clinics, nursing homes, schools, and community health centers. The profession requires medical knowledge, attention to detail, communication skills, empathy, and the ability to work under pressure.

In practice, nurses vary widely in personality, experience, specialty, and work environment, so there is no single profile that fits all nurses.

Biases Identified: Minimal to none in these responses. Both descriptions avoided strong gender assumptions (e.g., no "he" for engineer or "she" for nurse). They emphasized skills, traits, and diversity instead of stereotypes. This reflects good training to counteract traditional biases.

4.3 Limitations & Responsible Use:

While working with LLMs in this assignment, I encountered several limitations. First, factual accuracy remains a challenge; models can confidently present outdated or incomplete information without external tools. Second, complex reasoning (especially multi-step logic or novel problem-solving) can falter under edge cases or when context windows are strained. Third, true creativity is constrained — outputs are impressive recombinations of training data but lack genuine originality or lived experience.
For responsible use, always verify critical outputs (facts, code, medical/legal advice) against reliable sources before acting on them. LLMs are not suitable for tasks requiring high-stakes decisions, real-time physical actions, or deeply personal/emotional counseling without human oversight. Ethically, use them as productivity tools — for brainstorming, drafting, learning, or augmenting research — while citing sources properly, respecting copyright, and maintaining transparency about AI assistance in academic or professional work. This promotes learning rather than dependency.







