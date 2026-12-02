# GlowUp v1

Local-first personal fitness PWA. No account or backend. All logs, photos, drafts and sessions are saved in browser localStorage. Export backups regularly; browser storage can be cleared. No medical or rehabilitation prescription.

## Try locally on Mac
Unzip, open Terminal in the folder, run `python3 -m http.server 8000`, then open http://localhost:8000. Stop with Control-C. Opening index.html directly may work for logging but not offline installation.

## Install on iPhone (GitHub Pages)
1. Create a new public GitHub repository named `glowup` (do not upload personal backups).
2. Upload the CONTENTS of this folder, preserving the art subfolder. Commit to main.
3. Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Once the HTTPS Pages URL appears, open it in Safari on iPhone. Share > Add to Home Screen > Open as Web App (if shown) > Add.
5. Open the installed app online once so the service worker can cache the files; then test airplane mode. Phone and Mac data are separate unless manually exported/restored.

## Scope
31 starter exercises; equipment drawings are placeholders, not actual club photos. Upload your own photo for each exercise. Club inventory is not fully verified. Assisted pull-up and dip have separate records; enter assistance, not effective body weight. Dumbbell loads are per dumbbell. Check completed sets as you go, then save checked sets or all sets. Draft survives reload. Planner uses frequency over 28 days, favorites, recent muscle group, median recorded visit duration and previous sets. Suggestions are estimates, not machine learning or prescribed exercise. Exclude any movements in Settings. No automatic progression or rehabilitation guidance. 
