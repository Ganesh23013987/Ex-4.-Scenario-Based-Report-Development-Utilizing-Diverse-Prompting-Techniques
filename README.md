# Ex-4: Scenario-Based Report Development Utilizing Diverse Prompting Techniques

## Objective

The objective of this experiment is to design and develop an AI-powered chatbot capable of handling customer inquiries, providing customer support, and enhancing customer experience in a retail environment. Various AI prompting techniques are used to improve the chatbot's response quality, accuracy, and contextual understanding.



# Aim

To develop prompts using different AI prompting techniques (Zero-shot, Few-shot, Chain-of-Thought, Role-based, and Contextual Prompting) for a retail customer support chatbot and evaluate their effectiveness.



# Algorithm

1. Define a retail customer support scenario.
2. Identify common customer service queries.
3. Select appropriate prompting techniques.
4. Design prompts for each prompting technique.
5. Provide the prompts to an AI language model.
6. Record the chatbot's responses.
7. Compare the outputs based on accuracy, clarity, and relevance.
8. Analyze the effectiveness of each prompting method.
9. Summarize the observations and prepare the final report.



# Prompt

## 1. Zero-Shot Prompt

```text
You are a customer support chatbot for an online retail store.

Customer:
I received the wrong product. What should I do?
```

### Output

> "I'm sorry you received the wrong product. Please contact customer support with your order ID and upload a photo of the received item. We will arrange a replacement or process a refund."

---

## 2. Few-Shot Prompt

```text
Example 1

Customer: Where is my order?

Bot: Please provide your order ID so I can check your shipping status.

Example 2

Customer: Can I return my item?

Bot: Yes. Returns are accepted within 30 days if the item is unused.

Now answer the following:

Customer: My package arrived damaged.
```

### Output

> "We're sorry your package arrived damaged. Please upload photos of the damaged product and packaging through your account or contact customer support. We will arrange a replacement or refund as soon as possible."

---

## 3. Chain-of-Thought Prompt

```text
You are a retail customer support assistant.

Think step-by-step before answering.

Customer:
I ordered a laptop but received a different model. Explain the steps the customer should follow.
```

### Output

1. Verify the order details.
2. Confirm the received product differs from the ordered one.
3. Contact customer support with the order ID.
4. Attach photographs of the received product.
5. Request a replacement or refund.
6. Follow the return instructions provided by the retailer.

---

## 4. Role-Based Prompt

```text
You are an experienced customer support executive working for an online retail company.

Be polite, professional, and helpful.

Customer:
I want to cancel my order before it ships.
```

### Output

> "I apologize for the inconvenience. If your order has not yet been shipped, we can cancel it immediately. Please provide your order ID so I can verify the order status and assist you further."



## 5. Contextual Prompt

```text
Context:

- The store offers free returns within 30 days.
- Refunds are processed within 5 business days.
- Order cancellation is allowed before shipping.

Customer:
I accidentally ordered the wrong size of shoes. Can I exchange them?
```

### Output

> "Yes. Since the store allows free returns within 30 days, you can exchange your shoes for the correct size. Please initiate the exchange request through your account. Once the original item is received, the replacement will be processed."


# Analysis

| Prompting Technique | Observation |
|---------------------|-------------|
| Zero-shot | Generates relevant responses without examples. |
| Few-shot | Produces more consistent responses by learning from examples. |
| Chain-of-Thought | Provides logical, step-by-step solutions. |
| Role-Based | Generates professional and customer-friendly responses. |
| Contextual | Produces the most accurate responses using provided company policies. |

---

# Result

The AI-powered retail chatbot successfully responded to customer queries using multiple prompting techniques. Each technique demonstrated unique advantages:

- Zero-shot prompting generated quick and relevant responses.
- Few-shot prompting improved consistency through examples.
- Chain-of-Thought prompting produced clear and structured reasoning.
- Role-based prompting delivered professional customer service interactions.
- Contextual prompting produced the most accurate and policy-aware responses.

Overall, the experiment demonstrates that selecting the appropriate prompting technique significantly improves the chatbot's ability to provide accurate, helpful, and context-aware customer support in a retail environment.
