## Hi, I'm Kaung Khant Kyaw (Ko Sweet) 👋

**AI engineer: LLM systems, GenAI image pipelines, edge CV**  
📍 Bangkok, Thailand · open to Singapore, Bangkok, Japan, Malaysia or remote · 5+ years shipping AI to production for clients in Japan and the UAE

I build AI systems that hold up in production: LLM chat and retrieval on Postgres + pgvector, image-generation backends with billing that can't double-charge, and multi-camera vision on NVIDIA Jetson in factories and stores.

> Client code is under NDA, so it isn't public. Happy to walk through architecture and trade-offs in an interview.

---

### 🧠 LLM systems

**Concepts Unlimited** (AI Backend Engineer, Dubai, remote · Jul 2024 – Sep 2026)
- **Chat image reuse (sole author):** classifier that detects photo requests in chat, then **gte-small embeddings + pgvector** search over past media. Cosine cutoff 0.5, tightened to 0.25 / 0.20 for specific asks. Also free resends of a user's own generations, video retrieval and a colour-mismatch guard. gte-small runs inside the Supabase edge function: no API cost, **<10 ms warm**.
- **LLM chat (co-owner):** OpenRouter integration and model choice; prompt upgrades during the AWS → Supabase migration; merged redundant multi-call prompts into a single call; fixed weak row-level security.
- **LLM compliance check** on every image request before any GPU work starts.

**Meeting assistant** for a Tokyo university: speaker diarization + LLM summaries of action items.

### 🎨 GenAI image pipelines

**Image generation system (sole owner), Concepts Unlimited**
- **Intake:** Supabase edge function → 60 s duplicate guard → LLM compliance check → credits deducted **in the same DB transaction** that creates the request.
- **Routing:** character has a LoRA → ComfyUI SDXL + LoRA on RunPod serverless; no LoRA → image-edit path (Seedream 4.5, anchored on the reference image) → text-to-image fallback.
- **Settlement:** webhook checks the stored job id, is idempotent, retries silently up to 5×, then refunds. A sweep catches jobs stuck after lost webhooks.
- **Cold start:** moved always-on RunPod pods to serverless; baked ComfyUI + custom nodes into the image, models on a network volume, FlashBoot, scale-to-zero: **4–5 min → ~2 min**.
- **Infra:** redesigned the AWS architecture (EC2, S3, Lambda, CloudFront) for **~35% lower infrastructure cost** with higher throughput.

**LoRA pipeline:** admin "LoRA Studio" with 20–36 min training, a validation grid and one-click deploy.  
A pink-haired character kept rendering blonde because 24 of 30 captions said "pink hair", so the LoRA tied the colour to the words, not the character. Removed colour from the captions and retrained: **16/16 pink, validation 6/6**.

### 👁️ Edge computer vision

**Global Walkers Co., Ltd.** (AI Engineer, Japan · May 2021 – Jun 2024): 7+ production CV systems for Japanese enterprise clients, deployed on **NVIDIA Jetson**. Each project started with about a week of model benchmarking (accuracy, efficiency, licence).
- **Factory safety (Toyota Shatai):** person detection + body keypoints → action recognition across multiple cameras
- **Zensho Group (Sukiya, Long John Silver's):** staff idle-time and long phone-use detection; multi-CCTV customer analytics (foot traffic, dwell time) used for store-layout decisions
- **Customer-attention analytics:** cross-camera tracking at a pachinko venue (dwell time per machine), a shopping district and a VR client
- **Driver-view road object detection:** vehicles, pedestrians, signs and lanes from dashcam footage
- Deep-learning image denoising for a pharmaceutical client
- Built a swipe-style labelling tool; mentored junior engineers

---

### 🛠️ Projects

| Project | What it is |
|---|---|
| [**bg-coach**](https://github.com/KoSweet/bg-coach) | Hearthstone Battlegrounds coach: reads the game log, records every decision, live overlay with pick advice, simulated counter-lines for lost fights. Python, CI, Windows + macOS. |
| [**freight-rate-prediction**](https://github.com/KoSweet/freight-rate-prediction) | Predicts truck-load rates for 12,000 loads from 48,000 labelled ones; documented cleaning log, model notes and a one-command pipeline with tests. |
| [**deep-catch**](https://github.com/KoSweet/deep-catch) | A cozy single-file HTML5 fishing game: 7 waters, 45 species. |
| **"Ask about me" RAG chatbot** *(coming soon)* | Cited answers about my work, with retrieval scores, latency and cost per query on show, and evals (recall@k, faithfulness) in CI. |

---

### 🧰 Stack

**LLM:** OpenRouter · Supabase (Postgres, pgvector, edge functions) · gte-small · RAG · prompt engineering  
**GenAI:** ComfyUI · SDXL · kohya-ss · LoRA · ControlNet · IP-Adapter · RunPod serverless  
**CV:** PyTorch · YOLO · OpenCV · multi-object tracking · NVIDIA Jetson · ROS  
**Cloud:** AWS (EC2, S3, Lambda, SageMaker, CloudFront) · Docker · GitHub Actions  
**Languages:** Python · TypeScript · SQL · C++ · C#

🏅 AWS Certified Machine Learning – Specialty · AWS Certified Cloud Practitioner  
🎓 BSc Computing, First Class Honours, Edinburgh Napier University

---

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/kaung-khant-kyaw-280350166) · [Kaggle](https://www.kaggle.com/kosweet) · kksweet1999@gmail.com
