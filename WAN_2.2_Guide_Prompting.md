# Guide de Prompting WAN 2.2 pour Génération Vidéo Scène par Scène

## Vue d'ensemble

WAN 2.2 (Tongyi Wanxiang 2.2) est un générateur vidéo IA développé par Alibaba Tongyi Lab, utilisant une architecture Mixture-of-Experts (MoE) pour produire des vidéos de qualité cinématographique avec un réalisme exceptionnel.

---

## Spécifications Techniques

### Durée et Frames
- **Durée optimale**: 3 à 10 secondes par scène
- **Durée maximale**: Jusqu'à 15 secondes
- **Frames recommandés**: 120 frames ou moins pour des résultats optimaux
- **Calcul**: Durée = Nombre de frames / FPS

### Frame Rate
- **24 FPS**: Qualité cinématographique (recommandé pour production)
- **16 FPS**: Prototypage rapide et tests

### Résolution
- **720p et 1080p** supportés

### Recommandation pour votre SaaS
Pour des transitions fluides entre scènes, utilisez:
- **5 secondes** (120-121 frames à 24 FPS) par scène
- Cela permet d'extraire la dernière frame proprement pour la scène suivante

---

## Structure de Prompt Optimale

### Longueur Idéale
**80 à 120 mots** - Un prompt trop court laisse le modèle remplir avec ses propres defaults "cinématiques" (parfois imprévisibles).

### Formule de Base
```
Sujet + Scène + Mouvement
```

### Formule Avancée
```
Description du Sujet (apparence détaillée)
+ Description de la Scène (environnement, avant-plan, arrière-plan)
+ Description du Mouvement (actions, amplitude, vitesse)
+ Contrôle Esthétique (lumière, type de plan, angles, objectif, mouvements caméra)
+ Stylisation (style visuel: cyberpunk, illustration, etc.)
```

### Ordre Narratif Important
**Commencez par ce que la caméra capture en premier, puis décrivez comment le plan se développe:**
```
Scène d'ouverture → Mouvement caméra → Révélation ou point culminant
```

---

## Meilleures Pratiques de Prompting

### 1. Mouvements de Caméra

**Contrôle de l'intensité:**
- Utilisez des adjectifs: "quickly", "slowly", "smoothly", "frantically"
- Exemples:
  - "camera slowly pushes forward"
  - "camera quickly pans left"
  - "camera smoothly circles around the subject"

**Garder un plan fixe:**
- Ajoutez "fixed lens" ou "static camera"
- Important pour les scènes dialogue ou contemplatives

**Mouvements supportés:**
- Push forward/Pull back
- Pan left/right
- Tilt up/down
- Orbit/Circle around
- Crane up/down
- Dolly tracking

### 2. Cohérence de Scène

**Architecture MoE:**
- Équilibre entre amélioration des détails et cohérence globale
- Maintient la cohérence temporelle tout au long de la séquence
- Excellent pour les personnages anthropomorphes et mouvements complexes

**Structure en deux modèles:**
- **High-noise model**: Se concentre sur la disposition de scène, mouvement et cohérence structurelle
- **Low-noise model**: Gère les détails fins et cohérence temporelle

### 3. Prompts Négatifs

WAN 2.2 obéit **agressivement** aux prompts négatifs:
- Commencez avec une liste universelle
- Ajoutez des interdictions spécifiques à la tâche

**Liste universelle recommandée:**
```
no blur, no distortion, no watermark, no text, no logo,
no low quality, no artifacts, no noise
```

**Exemples spécifiques par scène:**
- Scène intime: "no crowds, no background people"
- Scène nature: "no buildings, no urban elements"
- Portrait: "no multiple faces, no deformed features"

### 4. Précision et Détails

**Le principe**: Plus votre prompt est détaillé et vivant, meilleure est la qualité
- Textures plus riches
- Narration immersive
- Effets cinématographiques professionnels

**Équilibre à trouver:**
- Assez de détails pour guider (80-120 mots)
- Éviter la surcharge d'instructions contradictoires
- Suivre une progression logique de plan

---

## Stratégie pour Génération Scène par Scène

### Système de Prompt à Deux Niveaux

#### 1. Prompt Maître (Master Prompt)
Le prompt qui génère les prompts de chaque scène doit contenir:
- **Contexte narratif global**
- **Style visuel cohérent**
- **Palette de couleurs principale**
- **Ton et ambiance générale**
- **Contraintes techniques** (durée, résolution)

#### 2. Prompts de Scène Individuelle
Chaque prompt de scène doit:
- **Référencer la scène précédente** pour assurer la continuité
- **Décrire l'image de départ** (la dernière frame de la scène précédente)
- **Spécifier le mouvement/action de cette scène**
- **Maintenir le style et l'ambiance du Master Prompt**

### Template de Prompt pour Continuité

#### Scène 1 (Initiale)
```
[Style visuel cohérent], [description du sujet principal],
[environnement détaillé], [action initiale],
[mouvement caméra], [éclairage et ambiance],
fixed at 5 seconds, cinematic 24fps
```

#### Scènes Suivantes (2, 3, 4...)
```
Continuing from previous scene, [référence à l'état final de la scène précédente],
[style visuel maintenu], [sujet dans nouvelle position/action],
[évolution de l'environnement], [nouvelle action],
[mouvement caméra cohérent], [maintien de l'éclairage],
smooth transition, fixed at 5 seconds, cinematic 24fps
```

### Éléments de Continuité Critiques

**À maintenir entre scènes:**
1. **Sujet principal**: Apparence, vêtements, caractéristiques
2. **Style visuel**: Traitement colorimétrique, grain, contraste
3. **Éclairage**: Direction, intensité, température de couleur
4. **Environnement**: Cohérence spatiale si même lieu
5. **Timing**: Temps de jour cohérent sauf transition intentionnelle

**Paramètres techniques:**
- Utilisez le **même seed** pour maintenir la cohérence visuelle
- Ajustez progressivement les seeds entre scènes si nécessaire
- Testez avec variations minimales (±1-5 pour seed)

---

## Exemples de Prompts Optimisés

### Exemple 1: Scène de Personnage
```
A young woman with long brown hair wearing a blue jacket,
standing in a modern glass office with city skyline visible behind,
she slowly turns her head to look out the window,
camera gently pushes forward while maintaining focus on her profile,
soft natural lighting from window creates rim light effect,
cinematic depth of field, professional color grading,
photorealistic style, fixed lens, 5 seconds, 24fps
```

### Exemple 2: Scène d'Action
```
Sports car with glossy red paint on empty desert highway,
surrounded by rocky canyon walls under golden hour sunlight,
car accelerates quickly forward leaving dust trail,
camera follows alongside the vehicle tracking smoothly,
dynamic motion blur on background, vibrant warm tones,
cinematic anamorphic lens flare, high-octane action style,
5 seconds, 24fps
```

### Exemple 3: Scène Atmosphérique
```
Ancient stone temple covered in moss and vines,
deep in misty rainforest with shafts of light breaking through canopy,
gentle fog drifts slowly across the ruins,
camera slowly cranes up revealing the temple structure,
ethereal volumetric lighting, mysterious ambiance,
fantasy cinematography, rich textures and details,
static architecture with atmospheric movement, 5 seconds, 24fps
```

### Exemple 4: Transition de Scène
```
Continuing from café interior, same woman with blue jacket now visible through café window,
outside street view with autumn leaves, pedestrians walking past,
camera smoothly transitions from inside to outside perspective,
she exits through door into frame, natural outdoor lighting,
maintaining photorealistic style and color continuity,
smooth environmental transition, 5 seconds, 24fps
```

---

## Checklist de Qualité par Scène

Avant de générer chaque scène, vérifiez:

- [ ] Prompt entre 80-120 mots
- [ ] Description claire du sujet principal
- [ ] Environnement/scène spécifié
- [ ] Mouvement ou action défini
- [ ] Mouvement caméra précisé (ou "fixed lens")
- [ ] Éclairage décrit
- [ ] Style visuel cohérent avec scènes précédentes
- [ ] Référence à la scène précédente (si applicable)
- [ ] Prompts négatifs appropriés
- [ ] Durée fixée à 5 secondes
- [ ] Frame rate spécifié (24fps)
- [ ] Pas d'instructions contradictoires

---

## Workflow Recommandé pour votre SaaS

### Étape 1: Analyse du Prompt Global
Le système analyse le prompt utilisateur pour extraire:
- Narration complète
- Nombre de scènes nécessaires
- Style visuel global
- Éléments de continuité clés

### Étape 2: Génération des Prompts de Scène
Pour chaque scène:
```python
# Pseudo-code conceptuel
scene_prompt = f"""
{global_style},
{reference_to_previous_frame if scene_number > 1},
{scene_specific_subject},
{scene_specific_action},
{scene_specific_camera_movement},
{maintain_lighting_and_mood},
5 seconds, 24fps
"""
```

### Étape 3: Génération Séquentielle
1. Générer Scène 1
2. Extraire frame finale de Scène 1
3. Utiliser cette frame comme référence pour prompt Scène 2
4. Générer Scène 2
5. Répéter pour toutes les scènes

### Étape 4: Post-Processing
- Vérifier cohérence visuelle entre transitions
- Ajuster color grading si nécessaire pour uniformité
- Compiler les scènes en vidéo finale

---

## Paramètres Techniques Recommandés

### Pour l'API WAN 2.2
```json
{
  "length": 121,          // 5 secondes à 24 FPS
  "fps": 24,              // Qualité cinématique
  "resolution": "1080p",  // Haute qualité
  "seed": 12345,          // Même seed pour cohérence ou variation +1-5
  "guidance_scale": 7.5,  // Ajuster selon besoins (5-10 typique)
  "negative_prompt": "blur, distortion, watermark, low quality"
}
```

### Ajustements entre Scènes
- **Seed**: Même valeur ou +1 à +5 pour variations subtiles
- **Guidance Scale**: Maintenir constant pour cohérence stylistique
- **Negative Prompts**: Adapter selon le contenu spécifique de chaque scène

---

## Résolution de Problèmes Courants

### Problème: Manque de cohérence entre scènes
**Solutions:**
- Utiliser des seeds plus proches
- Renforcer les éléments de style dans chaque prompt
- Ajouter "maintaining consistent visual style" au prompt
- Référencer explicitement les caractéristiques de la scène précédente

### Problème: Transitions abruptes
**Solutions:**
- Décrire l'état final de scène N dans le prompt de scène N+1
- Utiliser "continuing smoothly" ou "smooth transition"
- Maintenir direction d'éclairage cohérente
- Garder des mouvements caméra complémentaires

### Problème: Perte de détails du sujet principal
**Solutions:**
- Répéter les caractéristiques clés dans chaque prompt
- Augmenter le poids des descriptions du sujet (le placer en début de prompt)
- Utiliser des descripteurs très spécifiques et constants
- Considérer l'usage de prompts négatifs pour éviter variations indésirables

### Problème: Mouvements trop rapides ou imprévisibles
**Solutions:**
- Ajouter "slowly" ou "gently" aux descriptions de mouvement
- Utiliser "fixed lens" si mouvement non désiré
- Spécifier "subtle" ou "minimal" pour mouvements contenus
- Réduire le nombre d'actions simultanées dans le prompt

---

## Glossaire de Termes Cinématographiques Utiles

**Plans (Shot Types):**
- Extreme close-up (ECU)
- Close-up (CU)
- Medium shot (MS)
- Wide shot / Establishing shot
- Over-the-shoulder (OTS)

**Mouvements Caméra:**
- Push in / Pull out
- Pan (horizontal)
- Tilt (vertical)
- Dolly / Tracking
- Crane / Boom
- Orbit / Arc shot
- Handheld (shaky, dynamic)

**Éclairage:**
- Rim light (contour)
- Backlight
- Golden hour
- Blue hour
- Volumetric lighting
- Hard light / Soft light
- Practical lights

**Style et Ambiance:**
- Cinematic
- Atmospheric
- Moody
- Ethereal
- Gritty
- Dreamlike
- Photorealistic

---

## Ressources et Références

### Longueur Optimale des Prompts
- Cible: 80-120 mots
- Trop court: Le modèle remplit avec ses propres defaults
- Trop long: Risque d'instructions contradictoires

### Architecture MoE
Le système utilise deux modèles complémentaires:
- Expert haute fréquence: Structure et mouvement
- Expert basse fréquence: Détails et cohérence temporelle

### Limites Actuelles
- Meilleur résultat sous 5 secondes
- 120 frames maximum recommandé
- Cohérence de personnage excellente mais nécessite prompting précis
- Mouvements complexes multiples peuvent nécessiter plusieurs générations

---

## Conseils Finaux pour votre SaaS

1. **Construire une bibliothèque de prompts templates** pour différents types de scènes
2. **Implémenter un système de validation** vérifiant la cohérence entre prompts successifs
3. **Permettre des ajustements manuels** des prompts générés avant génération
4. **Sauvegarder les seeds** pour régénération ou ajustements ultérieurs
5. **Offrir des presets de style** (cinématique, documentaire, fantaisie, etc.)
6. **Intégrer une prévisualisation** de la dernière frame avant génération de scène suivante
7. **Logger les paramètres** de chaque génération pour apprentissage et amélioration

---

**Version du document**: 1.0
**Date**: Octobre 2025
**Modèle**: WAN 2.2 (Tongyi Wanxiang 2.2)
