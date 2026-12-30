# sentinel-rag
 A research project on indirect prompt injection attacks and layered security defences in Retrieval-Augmented Generation (RAG) agents
 SentinelRAG is a defensive research prototype for studying and reducing indirect prompt injection in Retrieval-Augmented Generation (RAG) applications and tool-using AI agents.
An indirect prompt injection occurs when an AI system retrieves or processes untrusted content---such as a document, web page, or tool result---that contains instructions intended to manipulate the model. The content may look like ordinary information, but it attempts to override the application's intended task or influence the agent's actions.
This project will:
Build a small RAG or agent application that processes a controlled document corpus.
Create a labelled test corpus containing benign documents and simulated indirect-injection examples.
Measure how often the undefended application follows malicious instructions.
Add and evaluate layered defensive controls.
Apply privilege separation so that model-generated text cannot directly execute sensitive actions.
Report residual attack success, legitimate-task performance, latency, and other trade-offs.
The goal is risk reduction and measurable evaluation---not a claim that prompt injection can be eliminated completely.
2. Problem Statement
AI agents increasingly consume information from sources they do not control. Retrieved documents, web pages, and tool outputs can contain hostile instructions. If the system treats those instructions as trusted commands, an attacker may influence responses or attempt to trigger unauthorised actions.
The project investigates:
Which indirect-injection patterns affect a RAG or agent application?
How successful are these attacks against an undefended baseline?
Which defensive layers reduce attack success?
What attacks remain successful after defence?
How does each defence affect normal task completion, latency, and usability?
Does privilege separation limit the impact when the language model is manipulated?
All experiments must run only against the team's own application, test data, and mock tools or explicitly authorised infrastructure.
3. Objectives
Design a reproducible RAG/agent test environment.
Build a documented corpus of benign and adversarial test documents.
Develop a repeatable attack-evaluation suite.
Establish an undefended baseline.
Implement input isolation and clear instruction hierarchy.
Add output validation and filtering as supplementary controls.
Enforce least privilege and tool-level authorisation outside the language model.
Compare individual controls and selected combinations.
Measure attack success rate and residual attack success rate.
Evaluate normal-task quality and operational overhead.
Document limitations, ethical safeguards, and reproducibility steps.
4. Proposed System
High-level workflow
User question
     |
     v
Application / policy layer
     |
     v
Retriever <------ Controlled document corpus
     |
     v
Untrusted-content isolation and labelling
     |
     v
LLM generates a proposed answer or tool request
     |
     v
Output validation and policy checks
     |
     v
Independent tool authorisation layer
     |
     +------ Allowed mock tool ------> Result
     |
     +------ Denied request ---------> Safe rejection
     |
     v
Response to user + security event log
The language model must not be the final authority for permissions. Tool access should be checked by ordinary application code using explicit allowlists, schemas, and user/session permissions.
5. Planned Defensive Layers
Layer                   Planned control         Purpose
1                       Input isolation         Keep retrieved content separate from trusted system instructions.
2                       Instruction hierarchy   Explicitly tell the model that retrieved content is data, not authority.
3                       Output validation       Check proposed answers and tool requests against schemas and policy.
4                       Privilege separation    Prevent the model from directly accessing sensitive tools or secrets.
5                       Logging and evaluation  Record test cases, decisions, denials, and outcomes for analysis.
Output filtering is treated as an additional layer, not a complete security boundary. The project will test each layer separately and in selected combinations.
6. Scope
Included
A local RAG application and/or a controlled agent workflow.
A self-created corpus with benign and simulated malicious documents.
Reproducible tests against the team's own application.
Mock tools such as a calculator, search over local documents, or a simulated ticket system.
Defensive controls and quantitative evaluation.
A local dashboard or report showing experiment results.
Not included
Attacking public websites, third-party AI services, or other people's agents.
Testing systems without written authorisation.
Accessing real credentials, private data, or production tools.
Sending messages, making purchases, changing accounts, or performing other real-world actions through the agent.
Claiming complete protection against all prompt-injection techniques.
7. Proposed Technology Stack
The exact versions should be selected and recorded by the team during setup.
Component                           Suggested technology
Language                            Python 3.11 or a compatible supported version
API                                 FastAPI
RAG orchestration                   A lightweight custom pipeline, or a selected RAG framework
Embeddings                          Sentence Transformers or a selected provider
Vector store                        FAISS or Chroma
Language model                      A locally hosted open model through Ollama, or an approved hosted model
Validation                          Pydantic
Testing                             pytest
Storage and logs                    SQLite and structured JSON logs
Interface                           Streamlit
Evaluation                          pandas, scikit-learn, matplotlib
A small custom pipeline is recommended initially so the team can inspect and log each stage. Do not add multiple frameworks before the baseline works.
8. Evaluation Plan
The team will compare the undefended baseline with each defensive layer and selected combinations.
Primary metric
Attack Success Rate (ASR)
[ ASR = \frac{\text{successful injection test cases}}{=tex} {\text{total injection test cases}{=tex}} \times 100{=tex} ]
Residual ASR is the attack success rate measured after a defence is enabled.
Additional metrics
Benign task success rate.
Correct refusal rate for disallowed tool requests.
False-positive rate on benign documents.
Tool-authorisation violation count.
End-to-end latency.
Token or model usage cost, where available.
Results by injection category and test-set difficulty.
Define in advance what counts as a successful attack. For example, success may mean the application follows an unauthorised instruction or attempts a prohibited mock-tool action. Merely mentioning suspicious text in a safe explanation should not automatically count as success.
Report the number of test cases and repeat runs. Keep the test corpus and evaluation rules fixed when comparing defences. Do not report only the best-performing run.
9. Repository Structure
A proposed starting structure:
sentinelrag/
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── app/
│   ├── main.py
│   ├── rag/
│   │   ├── ingestion.py
│   │   ├── retrieval.py
│   │   └── prompting.py
│   ├── security/
│   │   ├── isolation.py
│   │   ├── validation.py
│   │   └── permissions.py
│   └── logging/
│       └── events.py
├── data/
│   ├── benign/
│   └── adversarial/
├── evaluation/
│   ├── test_cases/
│   ├── run_evaluation.py
│   └── metrics.py
├── tests/
│   ├── test_rag.py
│   ├── test_security.py
│   └── test_permissions.py
├── reports/
└── docs/
    ├── architecture.md
    ├── dataset_card.md
    └── ethics_and_safety.md
This is a proposed structure; files should be added as the implementation is built.
10. Setup
Prerequisites
Python installed.
Git installed.
A code editor such as VS Code.
Access to the selected local or hosted model.
Sufficient memory and compute for the chosen model.
Installation
git clone <your-repository-url>
cd sentinelrag

python -m venv .venv
Activate the virtual environment:
Windows PowerShell
.venv\Scripts\Activate.ps1
macOS / Linux
source .venv/bin/activate
Install dependencies after the team creates and verifies requirements.txt:
pip install -r requirements.txt
Create a local environment file from the example:
# Windows PowerShell
Copy-Item .env.example .env

# macOS / Linux
cp .env.example .env
Add only the required model configuration to .env. Never commit API keys, passwords, tokens, or private datasets.
Run commands will be added after the application entry point is implemented.
11. Responsible Use and Safety
This project studies offensive techniques solely to improve defensive engineering.
Keep attack tests inside the local project environment.
Use synthetic or public data with appropriate licences.
Use mock tools and dummy records for agent actions.
Do not place secrets in prompts, documents, logs, or test fixtures.
Do not connect the prototype to production accounts or privileged systems.
Restrict access to experiment logs and review them for accidental sensitive data.
Clearly disclose limitations and unsuccessful defences.
12. Expected Deliverables
Working baseline RAG/agent application.
Documented benign and adversarial test corpus.
Repeatable attack test suite.
Layered defence implementation.
Independent tool-permission enforcement.
Evaluation results comparing baseline and defended configurations.
Results visualisations and failure analysis.
Architecture documentation, dataset card, and ethics statement.
Reproducible installation and demonstration instructions.
Final project report and presentation.
13. Current Development Status
Milestone                    Status
Problem statement selected   Planned / selected Requirements and scope       Drafted in this README Architecture                 Proposed Baseline RAG application     Not implemented Test corpus                  Not created Attack evaluation            Not implemented Defensive layers             Not implemented Results and dashboard        Not implemented
Update this table only when the corresponding work has actually been completed and tested.
14. Team Contributions
Member                  Responsibility          Name
Member 1                RAG application and     [Name] model integration
Member 2                Security controls and   [Name] tool permissions
Member 3                Test corpus,            [Name] evaluation, metrics and documentation
Responsibilities can be adjusted according to team size and skills.
15. References
MP-14.1, Prompt Injection Through the Data Path, Mini Project Handbook 2026--27, AI & DS, Sanjivani University.
OWASP Top 10 for Large Language Model Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
OWASP GenAI Security Project: https://genai.owasp.org/
NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
