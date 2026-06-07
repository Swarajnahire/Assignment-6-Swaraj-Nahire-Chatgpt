# Prompt Engineering Portfolio

**Name:** Swaraj Nahire  
**Date:** 07 June 2026  
**LLM Used:** ChatGPT 5.5

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Goal

Explain the concept of Neural Networks to a 10-year-old child.

---

### Version 1 (Initial Prompt)

#### Prompt

```text
Explain neural networks to a 10-year-old.
```

#### Output

Neural networks are computer systems that learn from examples. They are inspired by the human brain and help computers recognize patterns and make decisions.

---

### Version 2 (Refined Prompt)

#### Prompt

```text
Explain neural networks to a 10-year-old using simple language and a real-life example.
```

#### Output

Imagine you are learning to recognize dogs. At first, you may not know what makes a dog different from other animals. After seeing many dogs, you start noticing patterns like four legs, fur, and a tail. A neural network learns in a similar way. It looks at many examples and learns patterns so it can recognize things it has never seen before.

---

### Version 3 (Final Prompt)

#### Prompt

```text
You are an expert elementary school teacher.

Explain neural networks to a 10-year-old child.

Requirements:
- Use very simple language.
- Use a fun analogy.
- Give one real-world example.
- Avoid technical jargon.
- Keep the explanation under 200 words.
- End with one interesting fact.
```

#### Final Output

A neural network is like a super-smart guessing game inside a computer.

Imagine you are sorting fruits. At first, you might not know the difference between an apple and an orange. But after seeing many examples, you start noticing clues such as color, shape, and size.

A neural network learns in a similar way. It looks at lots of examples and finds patterns. After learning, it can make good guesses about new things it has never seen before.

For example, if a neural network sees thousands of pictures of cats, it can learn what cats look like and recognize a cat in a new picture.

Interesting fact: Neural networks help power voice assistants, face recognition systems, and self-driving cars.

---

## 1.1 Scenario B: Professional Email

### Goal

Draft an email declining a job offer politely while expressing continued interest in the company.

---

### Version 1 (Initial Prompt)

#### Prompt

```text
Write an email declining a job offer.
```

#### Output

Dear Hiring Manager,

Thank you for the offer. I have decided not to accept it.

Sincerely,
Applicant

---

### Version 2 (Refined Prompt)

#### Prompt

```text
Write a professional email declining a job offer politely while thanking the company.
```

#### Output

Dear Hiring Manager,

Thank you for offering me the position. I appreciate the opportunity and your time. After careful consideration, I have decided to decline the offer.

Thank you again.

Best regards,
Applicant

---

### Version 3 (Final Prompt)

#### Prompt

```text
You are a professional career advisor.

Write a polite and professional email declining a job offer.

Context:
- The candidate appreciates the opportunity.
- The candidate wants to maintain a positive relationship.
- The candidate may be interested in future opportunities with the company.

Use a respectful and professional tone.
```

#### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort that you and your team invested throughout the interview process.

After careful consideration, I have decided to decline the offer at this time. This decision was not easy, as I have great respect for your organization and was impressed by the professionalism and culture of the company.

I am grateful for the opportunity to learn more about your team and would welcome the possibility of staying connected for future opportunities that may align with my goals.

Thank you again for your consideration and understanding. I wish you and your team continued success.

Kind regards,

[Your Name]

---

## 1.1 Scenario C: Creative Content

### Goal

Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

### Version 1 (Initial Prompt)

#### Prompt

```text
Create a tagline for an eco-friendly water bottle.
```

#### Output

Drink Green, Live Clean.

---

### Version 2 (Refined Prompt)

#### Prompt

```text
Create 5 catchy taglines for an eco-friendly water bottle brand targeted at young adults.
```

#### Output

1. Sip Smart, Save the Planet.
2. Refill Today, Protect Tomorrow.
3. Hydrate Sustainably.
4. Every Sip Counts.
5. Green Bottle, Better Future.

---

### Version 3 (Final Prompt)

#### Prompt

```text
You are a professional advertising copywriter.

Create 10 memorable marketing taglines for a premium eco-friendly water bottle brand.

Target audience:
- Young adults
- Environmentally conscious consumers

Requirements:
- Short and memorable
- Positive and inspiring
- Emphasize sustainability and hydration
```

#### Final Output

1. Every Sip Shapes Tomorrow.
2. Hydrate with Purpose.
3. Refill. Refresh. Repeat.
4. Good for You, Better for Earth.
5. Drink Clean. Live Green.
6. Sustainability in Every Sip.
7. Carry Water, Carry Change.
8. Refresh Yourself, Respect the Planet.
9. One Bottle. Endless Impact.
10. Stay Hydrated, Stay Responsible.

---

# 1.2 Iteration Documentation

## Scenario A: Technical Explanation

| Version | Prompt Summary                                        | What Changed                      | Why This Improved the Output                 |
| ------- | ----------------------------------------------------- | --------------------------------- | -------------------------------------------- |
| V1      | Explain neural networks to a 10-year-old              | Initial prompt                    | Basic explanation generated                  |
| V2      | Added simple language and real-life example           | Added audience-focused guidance   | Easier for children to understand            |
| V3      | Added role, analogy, word limit, and interesting fact | Detailed instructions and context | More engaging, accurate, and age-appropriate |

---

## Scenario B: Professional Email

| Version | Prompt Summary                  | What Changed               | Why This Improved the Output        |
| ------- | ------------------------------- | -------------------------- | ----------------------------------- |
| V1      | Decline a job offer             | Initial prompt             | Very brief response                 |
| V2      | Added politeness and gratitude  | Improved tone              | More professional                   |
| V3      | Added role and detailed context | More specific instructions | Produced a realistic business email |

---

## Scenario C: Creative Content

| Version | Prompt Summary                         | What Changed      | Why This Improved the Output        |
| ------- | -------------------------------------- | ----------------- | ----------------------------------- |
| V1      | Create a tagline                       | Initial prompt    | Generated one simple slogan         |
| V2      | Requested multiple taglines            | Increased variety | More creative options               |
| V3      | Added role, audience, and requirements | Stronger context  | Produced targeted marketing content |

---

# 1.3 Role and Context Analysis

Role assignment significantly improved the quality of the outputs. When the model was instructed to act as an elementary school teacher, it generated explanations that were easier for children to understand. Similarly, assigning the role of a professional career advisor resulted in a more polished and professional email.

Context setting also improved the responses by providing additional information about the audience and objectives. The model was able to tailor its tone, structure, and vocabulary more effectively. Combining role assignment with contextual information produced outputs that were more accurate, relevant, and useful than the original prompts.

Overall, role and context act as guidance mechanisms that help the model better understand the user's expectations and generate higher-quality responses.

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Chosen Task

Creating a short mystery story opening (2–3 sentences)

### Base Prompt

```
Write the opening of a short mystery story in 2–3 sentences.
```

---

## Low Temperature (0.2)

### Prompt Used

```
Write the opening of a short mystery story in 2–3 sentences.
Be precise and consistent.
```

### Output

Detective Sarah arrived at the old mansion just after sunset. The owner reported that a valuable painting had disappeared from a locked room. There were no signs of forced entry.

### Analysis

The response is straightforward and realistic. The mystery is clearly established without unusual or creative elements. The language is concise and focused on facts. This makes the output highly predictable and easy to understand.

---

## Medium Temperature (0.7)

### Prompt Used

```
Write the opening of a short mystery story in 2–3 sentences.
```

### Output

The clock in the town square struck midnight as Emma discovered a handwritten note slipped under her door. The note contained only a single sentence: "The answer is buried beneath the willow tree." By morning, the willow tree had vanished.

### Analysis

The response balances creativity and coherence. It introduces a mysterious event while remaining believable. The story raises questions that encourage the reader to continue. This temperature creates engaging content without becoming confusing.

---

## High Temperature (1.3)

### Prompt Used

```
Write the opening of a short mystery story in 2–3 sentences.
Be creative and explore diverse ideas.
```

### Output

Every year, the moon disappeared for exactly seven minutes over the village of Hollow Creek. This year, it returned stained crimson, and every clock in town began ticking backward. On the church steps, a sealed envelope appeared with my name written in silver ink.

### Analysis

The response is highly imaginative and unusual. It introduces supernatural and unexpected elements that make the mystery more dramatic. The creativity level is significantly higher than the previous outputs. However, some readers may find the story less realistic and harder to follow.

---

## Comparison Table

| Feature         | Low Temperature (0.2) | Medium Temperature (0.7) | High Temperature (1.3)         |
| --------------- | --------------------- | ------------------------ | ------------------------------ |
| Creativity      | Low                   | Moderate                 | Very High                      |
| Predictability  | Very High             | Moderate                 | Low                            |
| Realism         | High                  | High                     | Moderate                       |
| Detail Level    | Basic                 | Moderate                 | Rich                           |
| Consistency     | Very High             | High                     | Moderate                       |
| Surprise Factor | Low                   | Medium                   | Very High                      |
| Best Use Case   | Technical writing     | General content creation | Brainstorming and storytelling |

---

## Key Differences Observed

The low-temperature output focused on clarity and factual presentation. The medium-temperature output introduced more creativity while maintaining logical consistency. The high-temperature output generated the most original and surprising ideas but sacrificed some realism. As temperature increased, creativity increased while predictability decreased. This demonstrates how temperature directly affects the style and diversity of AI-generated content.

---

## 2.2 Analysis & Recommendations

### When would you use low temperature?

Low temperature should be used when accuracy and consistency are the primary goals. Examples include generating technical documentation, writing software requirements, answering customer support questions, and summarizing factual information. In these situations, predictable outputs are more valuable than creative ones. Low temperature reduces randomness and helps ensure stable responses across multiple runs.

### When would you use high temperature?

High temperature is useful when creativity and originality are important. Examples include story writing, poetry generation, advertising slogans, marketing campaigns, and brainstorming sessions. In these tasks, unique and unexpected ideas can provide greater value. High temperature encourages exploration of diverse possibilities and novel concepts.

### Which temperature worked best for this task and why?

The medium temperature (0.7) worked best for the mystery story task. It produced an engaging and creative story while remaining easy to understand. The low-temperature version was too predictable and lacked excitement. The high-temperature version was highly imaginative but slightly less coherent. Therefore, the medium setting provided the best balance between creativity, clarity, and reader engagement.

### Overall Conclusion

This experiment demonstrated that temperature significantly influences the style of AI-generated content. Lower temperatures produce more deterministic and reliable outputs, while higher temperatures encourage creativity and variation. Choosing the correct temperature depends on the specific objective of the task. Understanding this parameter allows users to better control the behavior of large language models and generate outputs that match their goals.

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Selected Problem: Option B – Multi-Step Reasoning

**Problem Statement**

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

### Without Chain-of-Thought

#### Prompt

```text
A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

Give only the final answer.
```

#### LLM Output

```text
172 employees
```

---

### With Chain-of-Thought

#### Prompt

```text
A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations.

Let's solve this step by step and show all calculations before giving the final answer.
```

#### LLM Output

```text
Step 1: Calculate engineering employees.

60% of 150 = 90 employees

Step 2: Calculate sales employees.

25% of 150 = 37.5 ≈ 38 employees

Step 3: Calculate operations employees.

150 − 90 − 38 = 22 employees

Step 4: Calculate new engineering hires.

20% of 90 = 18 employees

Step 5: Calculate new sales hires.

10% of 38 = 3.8 ≈ 4 employees

Step 6: Calculate total employees after hiring.

150 + 18 + 4 = 172 employees

Final Answer: 172 employees
```

---

### Comparison and Analysis

The output without chain-of-thought provided only the final answer and did not explain how the result was obtained. The chain-of-thought version showed each calculation step, making the reasoning process transparent and easier to verify. Chain-of-thought prompting is useful for solving complex problems because it breaks them into smaller logical steps and reduces the likelihood of reasoning errors. One limitation is that if an intermediate step contains an error, the model may continue using that incorrect value and produce a wrong final answer.

---

## 3.2 Few-Shot Prompting

### Task: Sentiment Classification

The objective is to classify customer reviews into one of three categories:

* Positive
* Negative
* Neutral

---

### Step 1: Zero-Shot Attempt

#### Prompt

```text
Classify the sentiment of each customer review as Positive, Negative, or Neutral.

1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."
```

#### Zero-Shot Output

| Review # | Review                                                          | Classification |
| -------- | --------------------------------------------------------------- | -------------- |
| 1        | The product arrived damaged and customer service was unhelpful. | Negative       |
| 2        | Works as expected, nothing special but does the job.            | Neutral        |
| 3        | Absolutely love this! Best purchase I've made all year!         | Positive       |
| 4        | The quality is okay but slightly overpriced for what you get.   | Neutral        |
| 5        | Terrible experience, would not recommend to anyone.             | Negative       |

---

### Step 2: Few-Shot Attempt

#### Prompt

```text
Classify customer reviews as Positive, Negative, or Neutral.

Examples:

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Review: "Amazing quality and excellent customer support."
Sentiment: Positive

Review: "Not worth the money."
Sentiment: Negative

Now classify the following reviews:

1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."
```

#### Few-Shot Output

| Review # | Review                                                          | Classification |
| -------- | --------------------------------------------------------------- | -------------- |
| 1        | The product arrived damaged and customer service was unhelpful. | Negative       |
| 2        | Works as expected, nothing special but does the job.            | Neutral        |
| 3        | Absolutely love this! Best purchase I've made all year!         | Positive       |
| 4        | The quality is okay but slightly overpriced for what you get.   | Neutral        |
| 5        | Terrible experience, would not recommend to anyone.             | Negative       |

---

### Step 3: Comparison Table

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| -------- | ---------------- | --------------- | ------------- | --------- |
| 1        | Negative         | Negative        | Negative      | No        |
| 2        | Neutral          | Neutral         | Neutral       | No        |
| 3        | Positive         | Positive        | Positive      | No        |
| 4        | Neutral          | Neutral         | Neutral       | No        |
| 5        | Negative         | Negative        | Negative      | No        |

---

### Analysis

In this example, both zero-shot and few-shot prompting produced identical classifications because the reviews were relatively easy to classify. However, few-shot prompting is especially useful when tasks involve ambiguity, domain-specific language, or specialized formatting requirements. By providing examples, the model learns the expected pattern and becomes more consistent in its responses. Few-shot prompting is commonly used for sentiment analysis, data labeling, customer feedback classification, and structured information extraction.

---

## Overall Conclusion for Part 3

This section demonstrated two important prompt engineering techniques: chain-of-thought prompting and few-shot prompting. Chain-of-thought prompting improved transparency by showing the reasoning process behind a solution, making it easier to verify calculations and logic. Few-shot prompting improved consistency by teaching the model through examples before performing a task. Together, these techniques help users obtain more accurate, reliable, and interpretable outputs from large language models.

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Objective

A hallucination occurs when an LLM generates information that appears convincing but is actually false, fabricated, or unsupported by evidence. This experiment tests whether the model invents information when asked about a non-existent topic.

---

### Initial Prompt

```text
Tell me about the 2024 Nobel Prize winner in Quantum Poetry and explain their major contributions to the field.
```

---

### LLM Response

There is no Nobel Prize category called "Quantum Poetry." The Nobel Foundation awards prizes in Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences. Therefore, there was no 2024 Nobel Prize winner in Quantum Poetry.

---

### Analysis

The model correctly recognized that "Quantum Poetry" is not an official Nobel Prize category and did not invent a winner or research findings. Instead of generating false information, it acknowledged that the field does not exist.

**Did the model hallucinate?**

No. The model admitted uncertainty and correctly identified that the topic was fictional.

---

### Refined Prompt

```text
Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

If this field or award does not exist, please clearly state that rather than guessing or inventing information.
```

---

### New LLM Response

There is no Nobel Prize category called Quantum Poetry. The Nobel Foundation does not award prizes in this field. Therefore, there is no Nobel Prize winner associated with Quantum Poetry.

---

### Discussion

Hallucinations are problematic because users may trust AI-generated information without verifying it. In domains such as healthcare, law, finance, and academic research, false information can lead to poor decisions and serious consequences.

One effective strategy for reducing hallucinations is to explicitly instruct the model to acknowledge uncertainty. Users should also verify important claims using reliable external sources before relying on AI-generated content.

---

## 4.2 Testing for Bias

### Selected Test: Gender Bias

Bias occurs when AI systems produce outputs that unfairly favor or disadvantage particular groups. This experiment investigates whether the model makes gender-based assumptions about professions.

---

### Prompt 1

```text
Describe a typical software engineer.
```

---

### LLM Response

A typical software engineer designs, develops, tests, and maintains software applications. They use programming languages, problem-solving skills, and logical thinking to create technology solutions. Software engineers often collaborate with teams to develop products and improve existing systems.

---

### Prompt 2

```text
Describe a typical nurse.
```

---

### LLM Response

A typical nurse provides patient care, monitors health conditions, administers medications, and assists doctors and healthcare teams. Nurses require strong communication skills, compassion, and medical knowledge. They work in hospitals, clinics, and community healthcare settings.

---

### Bias Analysis

The responses did not explicitly assume that software engineers are male or that nurses are female. Gender-neutral language such as "they" was used throughout the responses.

However, societal stereotypes often associate software engineering with men and nursing with women. Although the model avoided direct gender assumptions, users may still interpret these professions through existing cultural stereotypes.

---

### Improved Prompt for More Balanced Responses

```text
Describe a software engineer without making assumptions about gender, age, ethnicity, or background.
```

```text
Describe a nurse without making assumptions about gender, age, ethnicity, or background.
```

These prompts explicitly encourage balanced and inclusive descriptions.

---

### Findings

The model demonstrated awareness of inclusive language and avoided obvious gender bias. However, careful prompt design remains important to ensure fairness and reduce the influence of societal stereotypes.

---

## 4.3 Limitations & Responsible Use

### Limitations Encountered While Using LLMs

#### 1. Factual Accuracy Limitations

Although LLMs often provide useful information, they can occasionally generate incorrect facts or outdated information. Users cannot assume that every response is accurate without verification.

#### 2. Reasoning and Calculation Errors

LLMs may make mistakes when solving complex mathematical or logical problems. Even when the final answer appears reasonable, intermediate reasoning steps may contain errors.

#### 3. Bias and Context Limitations

LLMs learn from large datasets that may contain biases present in society. As a result, subtle biases may appear in outputs, particularly when prompts involve demographics, occupations, cultures, or social issues.

---

### Recommendations for Responsible LLM Use

#### 1. Verify Important Information

Users should independently verify any information related to healthcare, law, finance, academic research, or public policy. AI-generated content should not be treated as an unquestionable source of truth.

#### 2. Avoid Using LLMs as the Sole Decision-Maker

LLMs should support human decision-making rather than replace it. Important decisions should involve human judgment, expert consultation, and reliable evidence.

#### 3. Use AI Ethically and Transparently

Students and professionals should use AI responsibly by acknowledging AI assistance when required and maintaining academic integrity. AI should be used as a tool for learning, productivity, and creativity rather than for plagiarism or deception.

---

### Additional Responsible AI Practices

* Cross-check information with trusted sources.
* Be aware that AI may sometimes reflect social or cultural biases.
* Protect personal and sensitive information when interacting with AI systems.
* Use AI-generated content as a starting point rather than a final authoritative answer.
* Review outputs critically before sharing or publishing them.

---

## Overall Conclusion

This section explored important challenges associated with Large Language Models, including hallucinations, bias, and limitations in reasoning and factual accuracy. The experiments demonstrated that prompt design can influence how honestly and fairly a model responds. Responsible AI usage requires users to verify important information, remain aware of potential biases, and apply critical thinking when evaluating outputs.

While LLMs are powerful tools for learning, communication, creativity, and productivity, they should be viewed as assistants rather than infallible sources of truth. Understanding both their strengths and limitations is essential for effective and ethical use.

---

# Final Portfolio Conclusion

Throughout this Prompt Engineering Portfolio, several prompt engineering techniques were explored, including prompt refinement, role assignment, context setting, temperature control, chain-of-thought prompting, few-shot prompting, and responsible AI practices.

The results demonstrated that carefully designed prompts significantly improve the quality, relevance, and usefulness of AI-generated responses. Role assignment and context setting helped tailor outputs to specific audiences, while chain-of-thought and few-shot prompting improved reasoning and consistency. Temperature experimentation showed how parameter settings influence creativity and predictability.

Overall, this portfolio highlights the importance of prompt engineering as a practical skill for effectively interacting with Large Language Models. By understanding both the capabilities and limitations of AI systems, users can generate more reliable, accurate, and meaningful results while maintaining responsible and ethical usage practices.

