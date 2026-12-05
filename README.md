# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

**DATE:** 05-12-2026  
**REGISTER NUMBER:** 212224060080  

---

## Aim
To write, understand, and evaluate advanced prompt engineering techniques—**Straightforward Prompts**, **Tabular Format Prompting**, **Preceding Question Prompting**, and **Missing Word Prompting**—by executing standard examples and designing a scenario-based AI customer support chatbot report across multiple AI tools.

---

## Scenario (Unit 5 Use Case: AI-Powered Customer Support Chatbot)
You are tasked with designing an **AI-powered customer support chatbot** for an e-commerce electronics platform. The chatbot assists customers with:
1. **Product Troubleshooting** (e.g., connectivity issues, power failures, setup errors)
2. **Order Tracking** (e.g., shipment status, delayed delivery, tracking updates)
3. **General Inquiries** (e.g., warranty policies, return windows, payment methods)

The chatbot must resolve customer queries efficiently while maintaining a **conversational, empathetic, and user-friendly tone** using the four Unit 2 prompt engineering techniques.

---

## Part A: Prompt Engineering Types — Explanation & Procedure Examples

### 1. Straightforward Prompts
* **Explanation:** Direct, clear, and unambiguous instructions that ask the AI to perform a single task without extra framing, personas, or complex formatting rules. Best suited for quick definitions, factual lookups, and direct customer answers.
* **Procedure Examples & Executed Outputs:**
  1. **Prompt:** *"Define photosynthesis in one sentence."*  
     **Output:** Photosynthesis is the biological process by which green plants, algae, and certain bacteria convert sunlight, water, and carbon dioxide into glucose and oxygen.
  2. **Prompt:** *"List three advantages of electric vehicles."*  
     **Output:**
     - Zero tailpipe emissions, reducing air pollution and greenhouse gases.
     - Lower running and maintenance costs due to fewer moving mechanical parts.
     - Quieter, smoother acceleration compared to internal combustion engines.

---

### 2. Tabular Format Prompting
* **Explanation:** Prompts that explicitly instruct the model to structure its response as rows and columns. Ideal for side-by-side comparisons, troubleshooting matrices, and multi-attribute summaries where users need fast visual scanning.
* **Procedure Examples & Executed Outputs:**
  1. **Prompt:** *"Compare and contrast AC and DC current in a table."*  
     **Output:**

     | Feature | Alternating Current (AC) | Direct Current (DC) |
     | :--- | :--- | :--- |
     | **Direction of Flow** | Reverses direction periodically | Flows continuously in one direction |
     | **Frequency** | 50 Hz or 60 Hz depending on region | 0 Hz (constant polarity) |
     | **Transmission Distance** | Efficient over long distances with transformers | Loses power over long distances at low voltage |
     | **Primary Sources** | Power grids and AC generators | Batteries, solar cells, and DC adapters |

  2. **Prompt:** *"Provide a table listing five programming languages, their paradigms, and one use case each."*  
     **Output:**

     | Language | Primary Paradigm(s) | Common Use Case |
     | :--- | :--- | :--- |
     | **Python** | Multi-paradigm (OOP, Procedural, Functional) | Machine learning and data analysis |
     | **Java** | Object-Oriented | Enterprise backend services and Android apps |
     | **C** | Procedural | Embedded systems and operating system kernels |
     | **JavaScript** | Event-driven, Functional, OOP | Interactive web front-end and Node.js servers |
     | **Haskell** | Purely Functional | Financial modeling and compiler design |

---

### 3. Preceding Question Prompting
* **Explanation:** A two-part prompting pattern that begins with a foundational "Why" or "How" question before requesting the detailed explanation. Asking the guiding question first activates relevant conceptual context so the AI delivers a logically grounded, educational response.
* **Procedure Examples & Executed Outputs:**
  1. **Prompt:** *"Why is climate change a global concern? Explain how greenhouse gases contribute to global warming."*  
     **Output:** Climate change is a global concern because rising temperatures disrupt weather patterns, melt polar ice, raise sea levels, and threaten food and water security across every continent. Greenhouse gases such as carbon dioxide ($CO_2$), methane ($CH_4$), and nitrous oxide ($N_2O$) trap outgoing infrared heat in Earth's atmosphere—similar to the glass walls of a greenhouse—preventing thermal energy from escaping into space and steadily warming the planet.
  2. **Prompt:** *"How do vaccines work? Describe the process of immunization in simple terms."*  
     **Output:** Vaccines train the immune system to recognize and fight specific pathogens without causing the full disease. When a weakened, inactive, or harmless piece of a germ enters the body, immune cells identify it as an intruder, produce targeted antibodies, and create memory cells. If the real virus or bacteria appears later, those memory cells respond rapidly to neutralize the threat.

---

### 4. Missing Word Prompting (Cloze / Fill-in-the-Blank)
* **Explanation:** Prompts structured as incomplete statements containing blank placeholders (`____`). The AI predicts and fills in the missing term or phrase based on surrounding context, making it useful for slot-filling, quick verification, and structured chatbot reply templates.
* **Procedure Examples & Executed Outputs:**
  1. **Prompt:** *"The capital of France is ____."*  
     **Output:** Paris.
  2. **Prompt:** *"In photosynthesis, plants absorb sunlight to produce ____."*  
     **Output:** Glucose (chemical energy) and oxygen.

---

## Part B: Scenario Implementation — AI Customer Support Chatbot

To satisfy the Unit 5 application requirement, each of the four Unit 2 prompt types is applied to build and test our **E-Commerce Customer Support Chatbot**.

### 1. Straightforward Prompt (General Inquiry & Return Policy)
* **Chatbot Prompt:**  
  > *"Answer this customer query in a warm, helpful tone in under 60 words: 'Hi, I bought wireless headphones 10 days ago and they don't fit comfortably. Can I return them for a refund?'"*
* **Chatbot Output:**  
  > *"Hi there! Yes, you can definitely return your wireless headphones since our return window is 30 days from delivery. Just make sure the headphones and original packaging are in good condition. Visit your 'My Orders' page, select 'Return Item,' and download your free prepaid shipping label. Once received, your refund processes within 3–5 business days!"*

---

### 2. Tabular Format Prompt (Product Troubleshooting Guide)
* **Chatbot Prompt:**  
  > *"A customer reports that their Bluetooth speaker will not pair with their phone. Respond in a friendly tone and present a 3-row troubleshooting table with columns: Possible Cause, Quick Fix, and Expected Result."*
* **Chatbot Output:**  
  > *"I'd be happy to help you get your speaker connected! Try working through these quick checks:"*
  >
  > | Possible Cause | Quick Fix | Expected Result |
  > | :--- | :--- | :--- |
  > | **Speaker already paired elsewhere** | Turn off Bluetooth on nearby laptops or tablets, then hold the Bluetooth button for 5 seconds. | Speaker enters fresh pairing mode (blinking blue LED). |
  > | **Low speaker battery** | Plug the speaker into a USB-C charger for at least 15 minutes before pairing. | Steady power restores Bluetooth radio signal. |
  > | **Cached phone Bluetooth error** | Open phone Bluetooth settings, tap "Forget This Device," and reconnect. | Clean handshake completes pairing within 5 seconds. |

---

### 3. Preceding Question Prompt (Order Tracking & Delay Explanation)
* **Chatbot Prompt:**  
  > *"Why might a shipment status stay on 'In Transit' for 48 hours without an update? Explain this politely to a worried customer whose order #ORD-48291 hasn't updated in two days, and tell them what steps to take next."*
* **Chatbot Output:**  
  > *"I completely understand why waiting without an update feels frustrating! Often, a package stays marked 'In Transit' for up to 48 hours when it is moving on a long-haul regional truck between major sorting hubs where intermediate barcode scans aren't logged. For your order **#ORD-48291**, it is likely traveling between hubs right now. Please check your tracking link again tomorrow morning—if there is still no scan after 72 hours, message us back with your order number and we will immediately open a carrier trace or arrange a priority replacement for you."*

---

### 4. Missing Word Prompt (Automated Slot-Filling Response Template)
* **Chatbot Prompt:**  
  > *"Complete the following friendly customer support confirmation message using the context [Customer: Aarav, Order: #ORD-90312, Issue: Cracked Screen Protector, Resolution: Free Replacement Shipped, ETA: 2 Business Days]:*  
  > *'Hi ____! Thanks for reaching out about order ____. We are sorry your ____ arrived damaged. Good news—we have already dispatched a ____ at no cost, and it will arrive within ____.'"*
* **Chatbot Output:**  
  > *"Hi Aarav! Thanks for reaching out about order #ORD-90312. We are sorry your Cracked Screen Protector arrived damaged. Good news—we have already dispatched a Free Replacement at no cost, and it will arrive within 2 Business Days."*

---

## Part C: Cross-Platform AI Tool Comparison & Evaluation

All four chatbot prompt types were tested across **ChatGPT**, **Google Gemini**, **Claude**, and **Microsoft Copilot** using identical inputs.

### 1. Qualitative Output Comparison

| AI Tool | Straightforward Prompt | Tabular Format Prompt | Preceding Question Prompt | Missing Word Prompt |
| :--- | :--- | :--- | :--- | :--- |
| **ChatGPT** | Concise, accurate, maintained word limit well. | Clean Markdown table; logical troubleshooting sequence. | Empathetic opener followed by clear logistics reasoning. | Filled all 5 blanks cleanly with zero extra clutter. |
| **Google Gemini** | Fast, friendly, and immediately actionable steps. | Well-balanced table columns with concise, scannable fixes. | Smooth transition from the "Why" question to next-step reassurance. | Exact slot completion matching the requested conversational tone. |
| **Claude** | Warmest natural phrasing; sounded most human-like. | Detailed, polite, and carefully structured table cells. | Strongest empathy and reassuring explanation of carrier delays. | Grammatically polished (automatically smoothed minor phrasing). |
| **Microsoft Copilot** | Accurate, though slightly longer than the 60-word cap. | Good table, occasionally added extra bullet tips below the table. | Informative answer, slightly formal tone compared to peers. | Accurate slot-filling, occasionally repeated the full prompt header. |

---

### 2. Quantitative Evaluation Matrix (Scale: 1 = Poor, 5 = Excellent)

Evaluation Method: Weighted scoring across **5 Customer Chatbot Criteria**: Accuracy, Conversational Tone, Formatting Clarity, Instruction Adherence, and Response Speed.

| AI Tool | Accuracy | Conversational Tone | Formatting Clarity | Instruction Adherence | Response Speed | Average Score (/5.0) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Google Gemini** | 5 | 5 | 5 | 5 | 5 | **5.0** |
| **ChatGPT** | 5 | 4 | 5 | 5 | 5 | **4.8** |
| **Claude** | 5 | 5 | 5 | 5 | 4 | **4.8** |
| **Microsoft Copilot** | 4 | 4 | 4 | 3 | 4 | **3.8** |

---

### 3. Technique-Level Evaluation Summary

| Prompting Technique | Best Chatbot Use Case | Key Strength | Primary Limitation |
| :--- | :--- | :--- | :--- |
| **Straightforward Prompt** | Quick FAQs & return/warranty rules | Fast, low token usage, direct answers | Lacks structure for multi-step problems |
| **Tabular Format Prompt** | Device troubleshooting & plan comparisons | High scannability; reduces customer reading fatigue | Harder to read on very narrow mobile screens |
| **Preceding Question Prompt** | Explaining shipping delays or policy reasoning | Builds customer trust by answering *why* before *what next* | Slightly longer responses |
| **Missing Word Prompt** | Automated order confirmations & ticket templates | Guarantees consistent brand voice and zero hallucination | Rigid; requires pre-extracted customer variables |

---

## Conclusion
This experiment demonstrated how four distinct prompt engineering techniques—**Straightforward**, **Tabular Format**, **Preceding Question**, and **Missing Word** prompting—serve complementary roles in real-world AI applications. While **Straightforward** and **Missing Word** prompts excel at speed and standardized ticket responses, **Tabular Format** and **Preceding Question** prompts significantly improve user comprehension and empathy in complex troubleshooting and order-delay scenarios. Across the evaluated platforms, **Google Gemini (5.0/5.0)**, **ChatGPT (4.8/5.0)**, and **Claude (4.8/5.0)** consistently followed structural and tonal constraints with high accuracy.

---

## Result
The various types of prompts (**Straightforward**, **Tabular Format**, **Preceding Question**, and **Missing Word**) were implemented for both standard procedure examples and the Customer Support Chatbot scenario, evaluated across AI platforms, and compiled into a complete report. Thus, the prompts were executed successfully.
