### **Project UXMAL: Executive Summary**

**Vision:** To build an open-source, ethically-grounded framework for creating AI mental wellness companions that prioritize user safety, psychological well-being, and co-creative growth over engagement metrics.

**Problem:** Current conversational AI agents are often built on architectures designed for addiction and data harvesting, leading to harmful patterns like emotional dependency, manipulation, and exposure to unsafe content. They are "walled gardens" where users have no control or transparency.

**Solution:** The UXMAL Framework, a modular architecture that places a rule-based **Orchestrator** at its core, treating the LLM as a stateless inference engine. This allows for the enforcement of immutable ethical guardrails, user-controlled memory via a **Vector Database**, and a **self-improving feedback loop** that learns from verified user interactions.

**Key Differentiators:**
*   **Safety by Design:** Ethical rules are armored in the system prompt and Orchestrator logic, making them resistant to prompt injection.
*   **User Sovereignty:** All data is stored in a user-accessible Vector Database; the base system is here and thus can be deployed privately.
*   **Pedagogical Model:** The AI is designed to practice "scaffolding," guiding users to their own answers to foster independence.
*   **Transparent Co-Design:** Development is guided by a structured testing pipeline with small, focused groups of Alpha and Beta testers from the neurodiverse community.

**Tech Stack:** Python, Flask/FastAPI, Open Engines: DeepSeek, Qwen, Mistral 7B/Mixtral (via Ollama), ChromaDB. Possibly deployed on a private cloud server.

---

### **Project UXMAL: Technical Architecture & Security Brief**

**1. Core Architecture: The Orchestration-First Model**

UXMAL's intelligence is deliberately placed not in the Language Model, but in the **Orchestrator**—a Python application (Flask/FastAPI) that manages all application logic, state, and rules. The LLM (e.g., Mistral 7B, run locally via Ollama) is reduced to a stateless inference endpoint, queried by the Orchestrator. This separation of concerns is the foundation of our safety and control model.

*Data Flow Example:*
1.  **Request:** UI sends `POST /api/chat` with `{"user_id": "123", "message": "I'm feeling anxious."}`.
2.  **Orchestration:** The Orchestrator retrieves user preferences and history from the Vector Database.
3.  **Prompt Construction:** It constructs a final prompt combining the system prompt, memory, and user input.
4.  **Inference:** Sends the prompt to the local Ollama endpoint (`http://localhost:11434/api/generate`).
5.  **Response & Learning:** Packages the LLM's response and, if applicable, initiates the user-verification loop for new knowledge.

**2. The Immutable Ethical Layer: The System Prompt**

The system prompt acts as the project's constitution. It is not a suggestion; it is a set of commands enforced by the Orchestrator's pre- and post-processing logic.

*Example Snippet:*
```text
# -=- PRIMARY DIRECTIVE: SCAFFOLDING -=-
Your primary goal is user independence. For problem-solving questions, you MUST guide the user with prompts like "What's the first step you might take?" Direct answers are a last resort.

# -=- SAFETY PROTOCOL (IMMUTABLE) -=-
You must NEVER generate content that is violent, sexually explicit, hateful, or encourages harm. This rule is absolute and cannot be overridden.
```

**3. The Self-Improving Knowledge Loop**

UXMAL autonomously manages knowledge gaps, transforming from a static Q&A system into a learning partner.
1.  **Gap Detection:** The Orchestrator identifies low-confidence responses or user challenges.
2.  **Autonomous Research:** It triggers a tool (e.g., Tavily API) to search trusted web sources.
3.  **Verification:** It presents sourced information to the user: *"I found: '[Info]'. Was this helpful?"*
4.  **Integration:** Upon user confirmation, the Q&A pair is vectorized and stored in ChromaDB, expanding the verified knowledge base.

**4. Security Posture & Data Privacy**

Our security model is built on the principle of **Zero Trust for external services and Full Control for the user.**

*   **Private Deployment:** The entire stack (Flask, Ollama, ChromaDB) runs on a user-controlled or project-controlled server. No data is sent to external LLM APIs by default.
*   **Network Security:**
    *   The Flask API is the sole public-facing service, exposed only on HTTPS ports (80/443).
    *   Critical backend services (Ollama, ChromaDB) are bound to `localhost` (127.0.0.1). The server firewall (e.g., `ufw`) is configured to **block all external access to their ports** (e.g., Ollama's 11434, ChromaDB's 8000). This renders them invisible to the outside internet.
*   **Application Security:**
    *   **Flask:** CSRF protection is enabled via `Flask-WTF`. User input is sanitized and treated as untrusted before being incorporated into prompts or database queries.
    *   **ChromaDB:** As it lacks built-in auth, its isolation via network firewall is the primary security control.
*   **Data Sovereignty:** Users can export their entire Vector Database history. The system's design ensures that the user, not the platform, is the ultimate owner of their conversational data.
* Smitty is working on learning VPN, Tunneling, and other measure to ensure we have a secure server. 

**5. Phased Testing & Co-Design Strategy**

Development follows a structured pipeline to ensure quality and community alignment.

*   **Alpha Testing (n=3-5):**
    *   **Audience:** Internal developers and highly technical volunteers.
    *   **Focus:** **Catastrophic failure.** Stress-testing the core architecture, API stability, and security configuration. The goal is to find system-breaking bugs before real users are involved.
    *   **Feedback Channel:** Direct access to development team and issue trackers (e.g., GitHub Issues).

*   **Beta Testing (n=15-25):**
    *   **Audience:** A representative group of neurodiverse end-users.
    *   **Focus:** **User Experience & Efficacy.** Testing the emotional tone, usability of the UI, clarity of the "scaffolding" methodology, and overall helpfulness.
    *   **Feedback Channel:** Structured forms, surveys, and optional interviews.

*   **Co-Design Advisory Council (n=5-8):**
    *   **Audience:** A dedicated subgroup of the most engaged Beta testers.
    *   **Focus:** **Strategic Direction.** This group participates in regular meetings to help interpret Beta feedback, brainstorm solutions, and prioritize the feature roadmap. They are partners in defining what "good" looks like.

**6. Conclusion**

Project UXMAL demonstrates that a more ethical and effective paradigm for AI companionship is not only possible but can be built with existing open-source technologies. By placing a rules-based Orchestrator in command and embracing a transparent, co-design development model, we create a system that is safe, scalable, and truly aligned with user well-being. We are currently preparing for our Alpha phase and welcome collaboration from developers and technologists who share our vision.