# Architecture

## Modules
- **Vision Classifier (YOLOv8)**  
  Input: image/video  
  Output: {category, confidence, hazards}  

- **Guidance Engine (Gemini/OpenRouter)**  
  Input: classification result  
  Output: multilingual guidance text  

- **Voice UX (ElevenLabs)**  
  Input: guidance text + language code  
  Output: audio prompt  

- **Workflow Orchestration (Orkes Conductor)**  
  Flow: classify → hazard check → route bin → reward → log  

- **Auth & Rewards (Auth0 + optional Solana/Aptos)**  
  Roles: user, staff, admin  
  Actions: award points, prevent double‑claim  

- **Edge APIs (Cloudflare Workers)**  
  APIs: kiosk events, leaderboard, logs  
  Storage: KV/D1 for counters, R2 for images