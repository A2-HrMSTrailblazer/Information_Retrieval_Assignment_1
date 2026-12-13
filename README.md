## 13. AI Usage Report

**Tools used**
- Gemini (Auto): to learn the concepts (Bayes' theorem, Monte Carlo).
- Claude (Opus 5.5, claude.ai): to write and run the code for sections 9–12 and help me to practice the problem over and over again.

**Prompts, and why I wrote them that way**
1. Gemini: "As my study partner, explain me about the Bayes' Theorem and Monte Carlo method so that I can understand better about those"
   Why: I asked it to act as a study partner so it would explain step by step instead of just giving answers.
2. Gemini: "Regarding with the theorems, write me a sample usage for the theorems using the dataset I gave you."
   Why: I wanted an example on job data, not a textbook example.
3. Claude: "help me understand with the tasks of the assignment in the slide" (with my notebook and the slides attached)
   Why: I attached the slides so it could read the exact tasks.
4. Claude: "what is lift?". Why: the code used lift in Task 2 and I didn't know what it meant, so I asked before writing my answer.

**Expected vs got**
- Gemini: I expected a breakdown of the theorems → I got an explanation of Bayes' theorem and Monte Carlo simulation.
- Claude: I expected help solving the tasks → I got code for sections 9–12, results on the real data, and two bug fixes (parse_db overwrite, c++/c# tokenizer).

**What I checked myself**
I ran the notebook and got the same numbers. I also read some senior/junio titles and changed MIN_JOBS and saw DB2 → MongoDB

**Concepts that I have learnt**
- Bayes: P(senior | MongoDB) = P(MongoDB | senior) × P(senior) / P(MongoDB) = 0.0487 × 0.07 / 0.0390 ≈ 8.75%, a bit above the 7% base rate.
- Monte Carlo: my counts are one sample, so I redrew them 10,000 times (Poisson for counts, Beta for the 7% prior) to see how stable the winner is.
- Lift: It tells me whether two skills appear together more than chance would predict. For senior Java jobs, Python has a lift of 1.41, so employers really do want them as a pair. JavaScript is 1.01, which means it's common everywhere rather than tied to Java. I only used lift after removing pairs seen fewer than 20 times, because small counts like Kotlin's 13 jobs aren't reliable.
