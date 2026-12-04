## Hi, I'm Kaung Khant Kyaw (Ko Sweet) 👋

**AI engineer: LLM systems, GenAI image pipelines, edge CV**

I've spent 5+ years shipping LLM, image-generation and edge vision systems for clients in Japan and the UAE. I owned a production image-generation backend, cut GPU cold starts from 4–5 minutes to about 2, and deployed computer vision on NVIDIA Jetson in factories and stores.

📍 Based in Bangkok · Open to roles in Singapore, Thailand, Japan, Malaysia or remote  
🌐 **Portfolio and case studies: [kosweet.vercel.app](https://kosweet.vercel.app)**

### Selected projects

- [**bg-coach**](https://github.com/KoSweet/bg-coach): a live Hearthstone Battlegrounds overlay that reads the game log, advises on picks, and simulates the plays you could have made after a lost fight.
- [**freight-rate-prediction**](https://github.com/KoSweet/freight-rate-prediction): truck-rate prediction that reruns end to end with one command, with every cleaning and modelling decision documented and tested.
- For fun: [**deep-catch**](https://github.com/KoSweet/deep-catch), a single-file HTML5 fishing game.

---

### Client work

> Client code is under NDA, so these projects have no repo links. Happy to walk through architecture and trade-offs in an interview.

#### 🧠 LLM systems · Concepts Unlimited (AI Backend Engineer, Dubai, remote · Jul 2024 – Sep 2026)

- **Chat image reuse (sole author):** a classifier spots photo requests in chat, then **pgvector** search over **gte-small** embeddings finds matching past media. Also free resends of a user's own generations, video retrieval and a colour-mismatch guard. I chose gte-small because it runs inside the Supabase edge function: no API cost and **<10 ms warm embedding inference**.
- **LLM chat (co-owner):** OpenRouter integration and model choice; prompt upgrades during the AWS → Supabase migration; merged redundant multi-call prompts into a single call; fixed weak row-level security.

Earlier: a meeting assistant for a Tokyo university (speaker diarization + LLM summaries of action items).

#### 🎨 GenAI image pipelines · Concepts Unlimited

- **Image-generation backend (sole owner):** Supabase edge function intake → 60 s duplicate guard → LLM compliance check. **Credit deduction and request creation happen in one Postgres transaction.**
- **Routing:** character has a LoRA → ComfyUI SDXL + LoRA on RunPod serverless; no LoRA → image-edit path (Seedream 4.5, anchored on the reference image) → text-to-image fallback.
- **Settlement:** **completion webhooks are idempotent** (checked against the stored job id), retry silently up to 5×, then refund. A sweep catches jobs stuck after lost webhooks.
- **Cold start:** moved always-on RunPod pods to serverless; baked ComfyUI + custom nodes into the image, models on a network volume, FlashBoot, scale-to-zero: **4–5 min → ~2 min**.
- **GPU cost:** moving GPU inference to RunPod cut compute cost **~35%**. RunPod Serverless with async webhooks then cut idle GPU cost further and removed a 150 s request timeout.

**LoRA pipeline:** admin "LoRA Studio" with 20–36 min training, a validation grid and one-click deploy.  
A pink-haired character kept rendering blonde because 24 of 30 captions said "pink hair", so the LoRA tied the colour to the words, not the character. Removed colour from the captions and retrained: **16/16 pink, validation 6/6**.

#### 👁️ Edge computer vision · Global Walkers (AI Engineer, Japan · May 2021 – Jun 2024)

**7+ production CV systems on NVIDIA Jetson** for Japanese enterprise clients. Each started with about a week of model benchmarking (accuracy, efficiency, licence).
- **Factory safety (Toyota Shatai):** person detection + body keypoints → action recognition across multiple cameras.
- **Store analytics (Zensho Group: Sukiya, Long John Silver's):** multi-CCTV foot traffic and dwell time used for store-layout decisions, plus staff idle-time and long phone-use detection.
- Also: customer-attention tracking (pachinko venue, shopping district, VR client), dashcam road-object detection and pharmaceutical image denoising. Built a swipe-style labelling tool and mentored junior engineers.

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

[Portfolio](https://kosweet.vercel.app) · [LinkedIn](https://www.linkedin.com/in/kaung-khant-kyaw-280350166) · [Kaggle](https://www.kaggle.com/kosweet) · kksweet1999@gmail.com
