# System Workflow

Event: item_detected  
→ classify (YOLO)  
→ hazard_check (battery/sharp/liquid)  
→ route_bin (guided placement)  
→ award_reward (idempotent, JWT)  
→ persist_log (edge cache + durable store)  
→ notify_admin (hazard/anomaly)