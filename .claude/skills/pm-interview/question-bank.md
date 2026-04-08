# PM Interview Question Bank

## Behavioral Questions

### Leadership & Influence
1. **Tell me about a time you had to influence a decision without having authority.**
   - Tests: Influence Without Authority, People Skills
   - Format: STAR (or GRAIL for OpenAI)
   - Strong signals: Specific stakeholders named, clear strategy for influence, measurable outcome, reflection on what worked
   - Common pitfall: Describing a situation where they had implicit authority (e.g., "as the PM, I decided...")

2. **Describe a situation where you disagreed with your manager or executive leadership about product direction.**
   - Tests: Strategic Pushback, Resilience, Communication
   - Strong signals: Respectful framing, data-backed argument, willingness to commit after decision, outcome (even if they lost)
   - Common pitfall: Making it sound adversarial or focusing on being "right"

3. **Tell me about the most complex cross-functional initiative you led.**
   - Tests: Execution Excellence, Influence, Communication
   - Strong signals: Scale of coordination, specific challenges overcome, alignment maintenance, quantified results
   - Common pitfall: Listing the teams involved without describing HOW they led

4. **Give me an example of when you had to make a decision with incomplete data.**
   - Tests: Strategic Thinking, Resilience, Rapid Experimentation
   - Strong signals: Framework for decision-making under uncertainty, risk mitigation, outcome and learning
   - Common pitfall: Claiming they always find all the data (unrealistic and signals risk aversion)

### Product Thinking
5. **What is the best product you have used recently and why?**
   - Tests: Product Sense, Design Appreciation, Communication
   - Strong signals: Non-obvious choice, specific UX details, understanding of business model, improvement suggestions
   - Common pitfall: Picking an obvious product (ChatGPT) without non-obvious insights

6. **Tell me about a product decision you made that was wrong.**
   - Tests: Resilience, Data Literacy, Rapid Experimentation, Self-Awareness
   - Strong signals: Honest admission, what data they missed, how they course-corrected, what they learned, systems to prevent recurrence
   - Common pitfall: Disguising a success as a failure ("I shipped too fast because I was so passionate")

7. **How do you decide what to build next?**
   - Tests: Strategic Thinking, Data Literacy, Execution
   - Strong signals: Framework (RICE, ICE, or custom), balancing data and intuition, stakeholder input, user research integration
   - Common pitfall: Describing a framework without showing how it handles real-world messiness

8. **Tell me about a time you killed a project or feature.**
   - Tests: Strategic Thinking, Data Literacy, Resilience
   - Strong signals: How they identified the issue, stakeholder communication, resource reallocation, outcome of the pivot
   - Common pitfall: Never having killed anything (suggests lack of strategic judgment)

### Data & Metrics
9. **How do you define success for a product you own?**
   - Tests: Data Literacy, Measurement Discipline, Strategic Thinking
   - Strong signals: Input vs. output metrics, leading vs. lagging indicators, metrics tied to company objectives, guardrail metrics
   - Common pitfall: Only listing output metrics (DAU, revenue) without connecting to input metrics they can influence

10. **Tell me about a time your data told you something unexpected.**
    - Tests: Data Independence, Rapid Experimentation, Product Sense
    - Strong signals: Self-discovered insight, intellectual honesty, action taken, outcome
    - Common pitfall: Describing a dashboard someone else built showing them data

### Customer Focus
11. **How do you stay connected to your users?**
    - Tests: Customer Discovery, User Empathy
    - Strong signals: Systematic approach with frequency, multiple methods, specific insight that changed product direction
    - Common pitfall: Describing reliance on a research team without personal engagement

12. **Describe a time you had to say no to a customer or stakeholder request.**
    - Tests: Strategic Thinking, Communication, Customer Discovery
    - Strong signals: Understanding underlying need vs. stated request, alternative solution, relationship maintained
    - Common pitfall: Framing it as "the customer was wrong" without empathy

13. **Tell me about a time you discovered a user need that no one else saw.**
    - Tests: Product Sense, Customer Discovery, Disruptive Thinking
    - Strong signals: Method of discovery, why others missed it, outcome
    - Common pitfall: An insight that was actually obvious in retrospect

---

## Product Sense Cases

### AI-Specific Cases

14. **Design an AI writing assistant for enterprise legal teams.**
    - Domain: B2B AI, regulated industry, accuracy-critical
    - Tests: AI Product Sense, User Empathy, Technical Depth
    - Key considerations: Hallucination risks in legal context, compliance requirements, workflow integration with existing tools, liability, trust building, human-in-the-loop design
    - What differentiates great answers: Addressing the "what happens when the AI is wrong" question unprompted

15. **How would you improve an AI chatbot's memory/personalization feature?**
    - Domain: Consumer AI, privacy, personalization
    - Tests: AI Product Sense, Design Appreciation, Measurement Discipline
    - Key considerations: Privacy trade-offs, user control, value vs. creepiness, data retention policies, cross-session context
    - What differentiates great answers: Discussing the privacy-utility spectrum with specific design solutions

16. **Design a guardrail system for a new AI model being launched to consumers.**
    - Domain: AI Safety, responsible AI
    - Tests: AI Product Sense, Strategic Thinking, Technical Depth
    - Key considerations: False positive/negative trade-offs, cultural context, adversarial users, transparency about limitations, appeal mechanisms, monitoring and iteration
    - What differentiates great answers: Thinking about guardrails as a product with its own user experience

17. **Build a data labeling product for ML training (Scale AI-style).**
    - Domain: Data infrastructure, ML quality
    - Tests: Technical Depth, Customer Discovery, Execution
    - Key considerations: Quality vs. speed trade-offs, annotator experience and burnout, active learning to reduce labeling needs, quality assurance mechanisms, task decomposition
    - What differentiates great answers: Considering the annotator as a user, not just a resource

18. **You're a PM at an AI company. Your model just generated harmful content that went viral. What do you do in the next 24 hours? Next 30 days?**
    - Domain: Crisis management, AI safety
    - Tests: Execution, Communication, AI Product Sense, Resilience
    - Key considerations: Immediate containment, stakeholder communication, root cause analysis, systemic fixes, public communication, balancing transparency with responsibility
    - What differentiates great answers: Having a structured crisis playbook AND discussing systemic prevention

### General Product Cases

19. **How would you redesign the airport experience?**
    - Tests: User Empathy, Design Appreciation, Strategic Thinking
    - Key considerations: Diverse user segments (business travelers, families, disabled passengers), physical + digital touchpoints, regulatory constraints, existing infrastructure

20. **Design a feature for Stripe to help small businesses manage cash flow.**
    - Tests: Product Sense, User Empathy, Technical Depth
    - Key considerations: Financial regulations, B2B complexity, trust requirements, integration with existing Stripe products, SMB-specific challenges

21. **How would you measure the success of an AI assistant feature (like Notion AI)?**
    - Tests: Data Literacy, AI Product Sense, Measurement Discipline
    - Key considerations: Engagement vs. value metrics, how to measure "helpfulness" for AI, leading vs. lagging indicators, avoiding Goodhart's Law

---

## Technical Questions

### System Design
22. **Design the backend architecture for a real-time AI content moderation system.**
    - Tests: Technical Depth, AI Product Sense
    - Expect discussion of: latency requirements, model serving infrastructure, human review escalation, feedback loops

23. **How would you architect a multi-model AI pipeline that routes requests to different models based on complexity?**
    - Tests: Technical Depth, AI Product Sense
    - Expect discussion of: classifier design, latency/cost trade-offs, fallback strategies, monitoring

24. **Design the evaluation infrastructure for an LLM-based product.**
    - Tests: Technical Depth, Data Literacy, AI Product Sense
    - Expect discussion of: automated evals, human preference evaluation, regression testing, A/B testing for non-deterministic outputs

### Data & Analytics
25. **Conversion dropped 15% overnight. Walk me through your investigation process.**
    - Tests: Data Literacy, Technical Depth, Execution
    - Strong answer: Structured debugging (check for bugs/deployments, segment analysis, external factors, data integrity) before jumping to conclusions

26. **How would you design an A/B test for an AI feature where outputs are non-deterministic?**
    - Tests: Data Literacy, AI Product Sense
    - Key concepts: Handling variance in AI outputs, sample size considerations, quality metrics beyond binary success/failure

### AI-Specific Technical
27. **Explain the trade-offs between fine-tuning, RAG, and prompt engineering for a specific use case.**
    - Tests: AI Product Sense, Technical Depth
    - Strong answer: Cost, latency, accuracy, data requirements, maintenance burden, and when each approach is appropriate

28. **How do you evaluate the quality of an LLM's outputs at scale?**
    - Tests: Technical Depth, Data Literacy, AI Product Sense
    - Key concepts: Automated metrics (BLEU, ROUGE, etc.), human evaluation protocols, model-based evaluation, production monitoring

29. **What are the key infrastructure considerations for serving a large language model?**
    - Tests: Technical Depth
    - Key concepts: GPU/TPU requirements, batching strategies, caching, latency optimization, cost management

---

## AI-Specific PM Strategic Questions

30. **How do you set a product roadmap when your core technology (LLM capabilities) is improving unpredictably?**
    - Tests: Strategic Thinking, Resilience, AI Product Sense
    - Strong answer: Discusses capability-based vs. timeline-based planning, option value of waiting, modular architecture

31. **How do you handle the tension between model capability and safety?**
    - Tests: AI Product Sense, Strategic Thinking, Purpose-Driven Motivation
    - Strong answer: Specific framework for evaluating capability/safety trade-offs, not just "both are important"

32. **How do you think about competitive moats for AI products when the underlying models are commoditizing?**
    - Tests: Strategic Thinking, AI Product Sense
    - Strong answer: Data moats, workflow integration, trust, network effects, product experience beyond the model

33. **How would you decide between using a larger model with higher latency vs. a smaller model with faster response?**
    - Tests: AI Product Sense, Technical Depth, Product Sense
    - Strong answer: Depends on use case (real-time vs. async), user tolerance for latency, cost implications, quality thresholds

34. **How do you think about pricing for AI products where inference costs are a significant variable expense?**
    - Tests: Strategic Thinking, Data Literacy, AI Product Sense
    - Strong answer: Usage-based vs. subscription models, cost optimization strategies, margin targets, competitive positioning
