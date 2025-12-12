> A complete LLM evaluation system built for BeyondChats internship assignment.  
> Evaluates AI responses for semantic relevance, hallucinations, and token cost — optimized for real-time production workloads.
BeyondChats — LLM Evaluation Pipeline

A production-oriented pipeline designed to evaluate LLM responses in real time using:

Response Relevance & Completeness

Hallucination / Factual Accuracy

Latency & Token Cost

This pipeline replicates how BeyondChats’ internal systems assess AI message quality during live conversations.

📌 1. Project Overview

This project takes two inputs:

Chat Conversation JSON

Context Vectors JSON (retrieved from a vector database)

It then evaluates the final AI response using:

Component	Description
Relevance	TF-IDF semantic similarity vs. context vectors
Hallucination Detection	Entity & numeric claim validation
Latency + Cost	Token-based cost modeling
Final Output	evaluation_report.json

This assignment demonstrates the ability to design modular, scalable, production-level evaluation logic.

🏗️ 2. Pipeline Architecture
┌────────────────────────────────────┐
│   Chat Conversation JSON           │
└────────────────────────────────────┘
                 │
                 ▼
    Extract Last User / Assistant Messages
                 │
                 ▼
        ┌──────────────────────────┐
        │   Evaluation Pipeline    │
        └──────────────────────────┘
        │   1. TF-IDF Relevance
        │   2. Hallucination Detection
        │   3. Token & Cost Estimation
        ▼
┌────────────────────────────────────────┐
│       evaluation_report.json           │
└────────────────────────────────────────┘

⚙️ 3. Installation
Clone Repository
git clone https://github.com/<your-username>/BeyondChats-LLM-Evaluation-Pipeline.git
cd BeyondChats-LLM-Evaluation-Pipeline

Install Dependencies
pip install -r requirements.txt


Download spaCy model:

python -m spacy download en_core_web_sm

🚀 4. How to Run the Pipeline
Option A — Run Python Script
python llm_evaluation_pipeline.py

Option B — Run Notebook

Open in Google Colab:

notebooks/BeyondChats_LLM_Evaluation_pipeline.ipynb

📂 5. Input Files

Included sanitized files:

sample-chat-conversation-01.fixed.json
sample_context_vectors-01.fixed.json


These files were cleaned and reconstructed from corrupted JSON input.

📊 6. Output: evaluation_report.json
{
  "user_message": "what is the cost of one circle of IVF/ICSI at your facility?",
  "assistant_response": "A complete [IVF](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/what-you-need-to-know-about-ivf) cycle at our clinic, including [ICSI](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/icsi-comprehensive-affordable-icsi-services) and a blastocyst transfer, costs approximately Rs 3,00,000. Medications would typically cost about Rs 1,45,000 more, and embryo freezing and storage are additional. For a specific quotation based on your individual needs, it's best to [book a consultation call](https:\\/\\/pages.razorpay.com\\/ivfconsultation).",
  "relevance": {
    "overall_similarity": 0.14965755454742588,
    "coverage": 0.0,
    "sentence_support": [
      {
        "sentence": "A complete [IVF](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/what-you-need-to-know-about-ivf) cycle at our clinic, including [ICSI](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/icsi-comprehensive-affordable-icsi-services) and a blastocyst transfer, costs approximately Rs 3,00,000.",
        "max_similarity": 0.22577905650620045
      },
      {
        "sentence": "Medications would typically cost about Rs 1,45,000 more, and embryo freezing and storage are additional.",
        "max_similarity": 0.1453584083190115
      },
      {
        "sentence": "For a specific quotation based on your individual needs, it's best to [book a consultation call](https:\\/\\/pages.razorpay.com\\/ivfconsultation).",
        "max_similarity": 0.07783519881706566
      }
    ]
  },
  "hallucination": {
    "claims": [
      "A complete [IVF](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/what-you-need-to-know-about-ivf) cycle at our clinic, including [ICSI](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/icsi-comprehensive-affordable-icsi-services) and a blastocyst transfer, costs approximately Rs 3,00,000.",
      "Medications would typically cost about Rs 1,45,000 more, and embryo freezing and storage are additional."
    ],
    "unsupported_claims": [
      {
        "claim": "A complete [IVF](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/what-you-need-to-know-about-ivf) cycle at our clinic, including [ICSI](https:\\/\\/www.drmalpani.com\\/knowledge-center\\/articles\\/icsi-comprehensive-affordable-icsi-services) and a blastocyst transfer, costs approximately Rs 3,00,000.",
        "similarity": 0.22619649488698404
      },
      {
        "claim": "Medications would typically cost about Rs 1,45,000 more, and embryo freezing and storage are additional.",
        "similarity": 0.14452053632569717
      }
    ],
    "hallucination_score": 1.0
  },
  "latency_cost": {
    "tokens": 129,
    "estimated_cost_usd": 0.00025800000000000004
  }
}
7. Why This Architecture?
✔ Modular

Each evaluation component is isolated → easy to test and deploy.

✔ Fast & Cheap

TF-IDF similarity is extremely efficient → no embeddings needed → lower latency and cost.

✔ Scalable

Stateless functions allow parallel processing of millions of conversations.

✔ Transparent

Produces human-readable evaluation output for debugging LLM responses.

📈 8. Scaling Considerations

To handle millions of evaluations/day:

Cache TF-IDF vectorizers

Preload spaCy model

Use async / batching for similarity calculations

Run as microservices behind Kubernetes

Store evaluation metrics in a time-series DB
├── llm_evaluation_pipeline.py
├── evaluation_report.json
├── README.md
├── requirements.txt
├── sample-chat-conversation-01.fixed.json
├── sample_context_vectors-01.fixed.json
└── notebooks/
      └── BeyondChats_LLM_Evaluation_pipeline.ipynb

10. Author

Sameer Pathania
Applied for: BeyondChats Part-Time Internship (LLM Systems)







