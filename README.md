# 🤖 Assistant Virtuel RAG - CRI Casablanca-Settat (Botpress + n8n + Qdrant)

[![Botpress](https://img.shields.io/badge/Botpress-Chatbot-blue?style=for-the-badge&logo=botpress&logoColor=white)](https://botpress.com)
[![n8n](https://img.shields.io/badge/n8n-LangChain-FF6C37?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20Store-red?style=for-the-badge&logo=qdrant&logoColor=white)](https://qdrant.tech)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-API-7EB0D5?style=for-the-badge&logo=openstreetmap&logoColor=black)](https://www.openstreetmap.org)

Un système de **Génération Augmentée par Récupération (RAG)** de niveau entreprise co-développé avec **Botpress** et **n8n** pour le **Centre Régional d'Investissement (CRI) de la région Casablanca-Settat** au Maroc. 

Ce chatbot intelligent est conçu pour guider, informer et convaincre les investisseurs, les grandes entreprises et les fondateurs de startups de s'installer et de prospérer dans la région de Casablanca-Settat.

---

## 🧭 Architecture Technique & Flux RAG

Le système combine un frontal conversationnel interactif (Botpress) avec un pipeline RAG robuste orchestré sous n8n en utilisant LangChain.

```mermaid
sequenceDiagram
    autonumber
    actor Investor as Investisseur
    participant BP as Botpress (Front-end Chat)
    participant n8n as n8n (LangChain Orchestrator)
    participant Qdrant as Qdrant Vector Store
    participant Gemini as Google Gemini LLM
    participant OSM as APIs OpenStreetMap (Nominatim/OSRM)

    Investor->>BP: Pose une question (ex: "Quels sont les avantages fiscaux CFC ?")
    BP->>n8n: Envoi de la requête via Webhook (/cri_chat)
    n8n->>Qdrant: Recherche de similarité sémantique (Embeddings e5-large)
    Qdrant-->>n8n: Retourne les extraits de documents pertinents (Contexte)
    
    alt L'utilisateur demande une distance ou logistique
        n8n->>OSM: Recherche des coordonnées GPS via Nominatim API
        OSM-->>n8n: Coordonnées de départ & arrivée
        n8n->>OSM: Calcul d'itinéraire routier via OSRM API
        OSM-->>n8n: Distance en km et temps de trajet estimé
    end

    n8n->>Gemini: Formule le prompt final (Requête + Contexte + Données logistiques éventuelles)
    Gemini-->>n8n: Rédige une réponse institutionnelle et ultra-ciblée (avec citations)
    n8n->>BP: Retourne la réponse formatée
    BP->>Investor: Affiche la réponse dans le chat
```

---

## ⚡ Fonctionnalités Clés

* **Zéro Hallucination (Strict Grounding) :** L'agent IA limite strictement ses connaissances sur les lois, taxes et données régionales aux documents officiels marocains indexés. Si l'information est absente, il bascule intelligemment sur un plan de repli institutionnel poli.
* **Citation Mandataire des Sources :** Chaque affirmation réglementaire ou fiscale est accompagnée d'une preuve de source rigoureuse sous le format : `[Source: CGI_2026.pdf, Catégorie: Fiscalité, Page: X]`.
* **Géolocalisation & Calcul Logistique en Temps Réel :** Intégration directe de deux outils géographiques :
  1. **Nominatim (OpenStreetMap) :** Traduit et géocode en temps réel les noms de zones industrielles ou de villes marocaines en coordonnées GPS précises.
  2. **OSRM (Open Source Routing Machine) :** Calcule de manière dynamique les distances routières et les temps de trajet en voiture entre deux points logistiques clés de la région.
* **Recherche Vectorielle Multilingue :** Indexation automatique des documents réglementaires dans Qdrant en s'appuyant sur les embeddings multilingues `intfloat/multilingual-e5-large` de HuggingFace.
* **Front-End Conversationnel Riche :** Chatbot Botpress interactif déployable sur n'importe quel site web institutionnel.

---

## 📁 Contenu du Dépôt

* 📂 **`CRI Casablanca-Settat`** :
  * 📄 **`CRI Casablanca-Settat (n8n).json`** : Le workflow d'orchestration n8n (RAG + Outils géographiques + IA Gemini).
  * 📦 **`CRI Casablanca-Settat.bpz`** : L'archive de sauvegarde du chatbot Botpress prête à être importée dans votre espace de travail Botpress.
  * 📕 **`README.pdf`** : Le document de spécification de l'agent CRI.
* 🎥 **`video.mp4`** : Démonstration vidéo complète montrant le comportement en direct du chatbot, le RAG sémantique, la citation des lois marocaines et les réponses de géolocalisation logistique.

---

## ⚙️ Configuration & Installation

### Étape 1 : Importer le Chatbot dans Botpress
1. Connectez-vous à votre [Botpress Cloud Studio](https://botpress.com/).
2. Créez un nouveau chatbot.
3. Allez dans les paramètres et cliquez sur **"Import chatbot"** (Importer le chatbot).
4. Sélectionnez le fichier `CRI Casablanca-Settat.bpz` fourni dans ce dépôt.

### Étape 2 : Importer le Workflow dans n8n
1. Ouvrez votre instance n8n.
2. Créez un nouveau flux.
3. Importez le fichier `CRI Casablanca-Settat (n8n).json` via le menu **"Import from File..."**.

### Étape 3 : Base de Données Vectorielle & API
Double-cliquez sur les nœuds n8n pour renseigner vos propres identifiants d'accès :
* **Google Gemini Chat Model** -> Associez vos clés Google AI (Gemini OAuth/API).
* **Qdrant Vector Store** -> Renseignez l'adresse de votre instance Qdrant.
* **HuggingFace Embeddings** -> Saisissez votre Token d'accès API Hugging Face.

---

Créé avec 💻, 🗺️ et 🧠 par **Walid Mesrour**.
