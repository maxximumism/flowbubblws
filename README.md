# FlowBubbles - Prototype

## 🎯 Objectif
Construire une application web **FlowBubbles** qui permet de :
- Capturer une pensée en **bulle** (entrée utilisateur en langage naturel).
- Transformer la bulle en **actions reliées** (Attendre / Condition IF-ELSE / Message / Agent IA).
- **Planifier** les actions (exécution immédiate, délais, récurrence type cron).
- **Exécuter** les actions de manière automatisée.
- **Éditer visuellement** le workflow sur un canvas (drag & drop, liens entre bulles).

---

## 🛠️ Stack recommandée
- **Front-end** : Next.js + React Flow (ou équivalent) pour l’interface visuelle.  
- **Back-end** : Node.js (Express) + scheduler (BullMQ ou node-cron).  
- **Base de données** : SQLite (dev) → Postgres (prod).  

---

## 🔗 API prévue
- `POST /parse`  
  Entrée : une phrase utilisateur en langage naturel.  
  Sortie : JSON strict `{ schedule, tasks[], conditions[] }`.  

- `POST /flows`  
  Créer un nouveau flow (ensemble de bulles reliées).  

- `GET /flows/:id`  
  Récupérer un flow existant.  

- `POST /run/:id`  
  Exécuter un flow existant.  

---

## 📦 Fonctionnalités attendues
1. **Canvas visuel** (React Flow) avec bulles :  
   - Action  
   - Attendre (min, heures, dates, cron)  
   - Condition (IF/ELSE)  
   - Message (ex. webhook, log console, e-mail placeholder)  
   - Agent IA (placeholder générique pour intégrations futures)  

2. **Formulaire de bulle** : champs pour action, paramètres, déclencheur, conditions.  

3. **Moteur d’exécution** côté serveur :  
   - interprète le graphe,  
   - résout les conditions,  
   - orchestre les actions dans le temps.  

4. **Persistence** : sauvegarde/chargement des flows, export/import JSON.  

5. **Planifi**
