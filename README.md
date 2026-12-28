# intercom-fin-optimization
Real-world case study on AI agent optimization, customer intent disambiguation and support efficiency.


# Intercom Fin Optimization: Resolving Customer Intent Ambiguity

**Real-world case study | AI Agent Optimization | Support Operations**

## Background

While working as a Support Manager at Cisco Webex Events (formerly Socio), I was directly involved in configuring, testing and optimizing Intercom Fin in a live customer support environment.

Our platform consisted of five different sub-products, each with its own functionality, terminology and workflows.

## The Challenge

Customers frequently asked questions without specifying which product they were using.

A seemingly simple question could have several different answers depending on the product context. Although the relevant help articles already existed, Fin sometimes struggled to identify the customer's intent and provided answers related to the wrong product.

The challenge was not a lack of knowledge content, but the AI agent's ability to identify the correct context before responding.

## What I Changed

- Reviewed real customer conversations to identify recurring patterns in incorrect AI responses.
- Configured Fin to ask clarifying questions when the product context was ambiguous.
- Defined product-specific terminology and keywords to improve contextual understanding.
- Refined Fin's behavioral guidance to reduce assumptions and improve response relevance.
- Conducted controlled tests using different variations of similar customer questions.
- Iteratively refined the configuration based on observed AI behavior.

The existing Help Center content was primarily maintained by our Enablement team. My focus was on improving how Fin interpreted customer intent and used the available knowledge.

## Before and After

| Before Optimization | After Optimization |
|---|---|
| Ambiguous customer questions | Clarification when product context is unclear |
| Incorrect product assumptions | Improved product identification |
| Irrelevant answers | More contextually relevant responses |
| Avoidable human intervention | Improved AI resolution |

## Optimized Decision Flow

```mermaid
flowchart TD
    A[Customer Question] --> B{Product Context Clear?}
    B -->|Yes| C[Identify Relevant Product]
    B -->|No| D[Ask a Clarifying Question]
    D --> C
    C --> E[Retrieve Relevant Knowledge]
    E --> F[Generate Contextual Response]
```

## Illustrative Test Scenarios

The following examples are synthetic and illustrate the types of ambiguity addressed by the optimization.

| Customer Question | Expected Behavior |
|---|---|
| How do I customize the homepage? | Clarify which product the customer is using |
| How can I add participants? | Establish the relevant product context |
| How do I change my settings? | Request clarification before providing instructions |
| How do I edit the event app navigation? | Use the identifiable product context |

## Outcomes

Following these improvements, I observed a significant increase in Fin's resolution rate.

The optimization helped improve response relevance and reduce unnecessary human intervention by addressing customer intent ambiguity before generating an answer.

Exact historical performance figures are not available.

## Key Takeaways

- AI response quality depends on context as well as knowledge quality.
- Clarifying questions can be more effective than immediately generating an answer.
- Reviewing unsuccessful AI conversations is essential for continuous improvement.
- AI agent optimization requires ongoing testing, monitoring and human judgment.

## Skills Demonstrated

- Production AI Agent Optimization
- Intercom Fin Configuration
- Customer Intent Disambiguation
- AI Behavioral Guidance
- Conversation Quality Analysis
- Controlled Testing
- Knowledge-Based Support Automation
- Continuous Improvement

## Confidentiality

This case study describes my professional experience without disclosing proprietary configurations, confidential company information or actual customer conversations. The examples and decision flow are illustrative reconstructions.

## About Me

[Simay Saguner Yilmaz on LinkedIn](https://www.linkedin.com/in/simay-saguner/)
