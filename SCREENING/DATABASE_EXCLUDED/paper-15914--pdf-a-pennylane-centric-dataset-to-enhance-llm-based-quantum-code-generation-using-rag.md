---
schema: paper-monitor/paper/v1
paper_id: 15914
record_type: PAPER
bibliography:
  title: '[PDF] A PennyLane-Centric Dataset to Enhance LLM-based Quantum Code Generation using RAG'
  authors: Abdul Basit, Nouhaila Innan, Muhammad Asif, Minghao Shao, Muhammad Kashif, Alberto Marchisio, Muhammad Shafique
  abstract: 'Large Language Models (LLMs) offer powerful capabilities in code generation, natural language understanding,
    and domain-specific reasoning. Their application to quantum software development remains limited, in part because of the
    lack of high-quality datasets both for LLM training and as dependable knowledge sources. To bridge this gap, we introduce
    \textit{PennyLang}, an off-the-shelf, high-quality dataset of 3,347 PennyLane-specific quantum code samples with contextual
    descriptions, curated from textbooks, official documentation, and open-source repositories. Our contributions are threefold:
    (1) the creation and open-source release of PennyLang, a purpose-built dataset for quantum programming with PennyLane;
    (2) a framework for automated quantum code dataset construction that systematizes curation, annotation, and formatting
    to maximize downstream LLM usability; and (3) a baseline evaluation of the dataset across multiple open-source and commercial
    models, including ablation studies, all conducted within a retrieval-augmented generation (RAG) pipeline. Using PennyLang
    with RAG substantially improves performance: for example, Qwen 7B''s success rate rises from 8.7% without retrieval to
    41.7% with full-context augmentation, and LLaMa 4 improves from 78.8% to 84.8%, while also reducing hallucinations and
    enhancing quantum code correctness. Moving beyond Qiskit-focused studies, we bring LLM-based tools and reproducible methods
    to PennyLane for advancing AI-assisted quantum development.'
  publisher: Proceedings of the International Joint Conference on Neural Networks.
  published_on: '2026-06-01'
  doi: 10.1109/ijcnn69854.2026.11729647
links:
  source: https://doi.org/10.1109/ijcnn69854.2026.11729647
  open_access: https://arxiv.org/pdf/2503.02497
source:
  logical_feed_id: 29
  logical_feed_name: impact of GEnAI on OSS Projects
  feed_id: 37
  feed_name: Miage Scholar Import 2026-06-30:15:30:01 RSS
  discovered_at: '2026-11-27T01:57:54.004572Z'
workflow:
  state:
    id: SCREENING/DATABASE_EXCLUDED
    label: Database excluded at screening
    prisma_bucket: DATABASE_SCREENING_EXCLUDED
  tags:
  - arxiv
  eligibility:
    exclusion: null
    inclusion:
      criteria: [
        ]
files:
  pdf:
    available: false
    name: null
    original_name: null
---

