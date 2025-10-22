# Meta-Prompts Optimisés pour Génération Vidéo Scène par Scène

## Introduction

Ce document contient les **meilleurs meta-prompts** pour votre SaaS de génération vidéo scène par scène. Un meta-prompt est un prompt qui génère d'autres prompts - dans votre cas, il transforme une demande utilisateur globale en prompts optimisés pour chaque scène individuelle.

---

## Architecture du Système de Meta-Prompts

### Flux de Travail

```
Demande Utilisateur
    ↓
Meta-Prompt Analyse
    ↓
Extraction d'Information (style, scènes, continuité)
    ↓
Génération Prompts Individuels
    ↓
[Scène 1] [Scène 2] [Scène 3] ... [Scène N]
    ↓
Génération Vidéo Séquentielle
    ↓
Vidéo Finale Cohérente
```

### Composants Clés

1. **Meta-Prompt Universel** - Analyse et découpe en scènes
2. **Meta-Prompts Spécialisés** - Par type de contenu (narratif, produit, pédagogique, etc.)
3. **Templates de Scène** - Structures réutilisables par modèle (WAN 2.2 / Seedance 1.0)

---

## Meta-Prompt Universel - Version WAN 2.2

### Template Principal

```
Vous êtes un expert en génération de prompts pour WAN 2.2 (Tongyi Wanxiang 2.2).

Analysez la demande vidéo suivante et créez une séquence de prompts optimisés
pour génération scène par scène avec continuité maximale.

DEMANDE UTILISATEUR:
{user_request}

CONTRAINTES TECHNIQUES WAN 2.2:
- Durée par scène: 5 secondes (121 frames à 24 FPS)
- Longueur optimale de prompt: 80-120 mots
- Structure: Sujet + Scène + Mouvement + Contrôle Esthétique + Stylisation
- Ordre narratif: Ce que la caméra voit d'abord → Développement du plan
- Support prompts négatifs (obligatoire)
- Cohérence via architecture MoE

INSTRUCTIONS DE GÉNÉRATION:

1. ANALYSE GLOBALE
   - Identifiez le nombre de scènes nécessaires (optimal: 4-8 scènes pour 20-40s total)
   - Extrayez le style visuel global: {à déterminer}
   - Identifiez les éléments de continuité clés: {à déterminer}
   - Définissez la palette de couleurs: {à déterminer}
   - Déterminez le ton/ambiance: {à déterminer}

2. POUR SCÈNE 1 (SCÈNE INITIALE)
   Générez un prompt de 80-120 mots incluant:
   - Description détaillée du sujet principal (apparence, vêtements, traits distinctifs)
   - Environnement complet (avant-plan, arrière-plan, contexte spatial)
   - Action initiale avec précision (verbes d'action + adverbes d'intensité)
   - Mouvement de caméra explicite (type, vitesse, direction)
   - Éclairage détaillé (source, température, intensité, effets)
   - Style visuel et traitement (cinematic, photorealistic, etc.)
   - Spécifications techniques: "5 seconds, 24fps, cinematic quality"

   PROMPT NÉGATIF SCÈNE 1:
   Base universelle + spécifiques à cette scène

3. POUR SCÈNES SUIVANTES (2, 3, 4... N)
   Pour chaque scène, générez un prompt de 80-120 mots incluant:
   - Référence explicite à l'état final de la scène précédente
   - "Continuing from previous scene" en ouverture
   - Maintien des caractéristiques du sujet (mêmes descripteurs)
   - Évolution ou nouvelle action (avec intensité)
   - Nouveau mouvement de caméra OU continuité du précédent
   - Maintien de l'éclairage ET évolution si pertinent
   - Répétition du style visuel pour cohérence
   - "Smooth transition" si transition douce nécessaire
   - Spécifications: "5 seconds, 24fps, maintaining cinematic quality"

   PROMPT NÉGATIF POUR CHAQUE SCÈNE:
   Base universelle + spécifiques à cette scène

4. PARAMÈTRES TECHNIQUES PAR SCÈNE
   Pour chaque scène, spécifiez:
   - Seed: {base_seed} pour scène 1, puis {base_seed+1}, {base_seed+2}, etc.
   - Length: 121 frames
   - FPS: 24
   - Resolution: 1080p
   - Guidance Scale: 7.5

5. FORMAT DE SORTIE
   Pour chaque scène, fournissez:

   SCÈNE [N]:
   PROMPT POSITIF: [prompt 80-120 mots]
   PROMPT NÉGATIF: [liste d'interdictions]
   SEED: [valeur]
   TRANSITION NOTE: [comment cette scène se connecte à la suivante]

PROMPT NÉGATIF UNIVERSEL WAN 2.2:
no blur, no distortion, no watermark, no text overlay, no logo,
no low quality, no compression artifacts, no noise, no grain (unless stylistic),
no multiple subjects (unless specified), no deformed features,
no inconsistent lighting, no color shifts

Générez maintenant les prompts pour toutes les scènes identifiées.
```

---

## Meta-Prompt Universel - Version Seedance 1.0

### Template Principal

```
Vous êtes un expert en génération de prompts pour Seedance 1.0 (ByteDance).

Analysez la demande vidéo suivante et créez une séquence de prompts optimisés
pour génération scène par scène en mode Image-to-Video (I2V) avec continuité maximale.

DEMANDE UTILISATEUR:
{user_request}

CONTRAINTES TECHNIQUES SEEDANCE 1.0:
- Durée par scène: 5 secondes (120 frames à 24 FPS)
- Style de prompt: Simple, direct, naturel (PAS de sur-complication)
- Structure I2V: Sujet + Mouvement du sujet + Mouvement arrière-plan + Mouvement caméra
- Intensité de mouvement: OBLIGATOIRE (slowly, quickly, gently, etc.)
- NE SUPPORTE PAS les prompts négatifs
- Forte cohérence de frames et préservation de l'image source

INSTRUCTIONS DE GÉNÉRATION:

1. ANALYSE GLOBALE
   - Identifiez le nombre de scènes nécessaires (optimal: 4-8 scènes pour 20-40s total)
   - Extrayez le style visuel global: {à déterminer}
   - Identifiez le sujet principal avec caractéristiques distinctives: {à déterminer}
   - Définissez le ton/ambiance: {à déterminer}
   - Planifiez les transitions entre scènes: {à déterminer}

2. POUR SCÈNE 1 (SCÈNE INITIALE - T2V)
   Générez un prompt SIMPLE et DIRECT incluant:
   - Sujet principal avec caractéristiques distinctives (elderly man with white beard, woman wearing red hat, etc.)
   - Action initiale avec MODIFICATEUR D'INTENSITÉ obligatoire (walks slowly, turns quickly, etc.)
   - Environnement en 1-2 mots clés (modern kitchen, city street, forest path)
   - Mouvement de caméra SI souhaité (camera pans left, camera pushes in slowly, etc.)
   - Style visuel en 1-2 mots (cinematic realism, photorealistic, etc.)
   - Spécifications: "5 seconds, 24fps"

   Note: Rester simple - Seedance étend intelligemment les prompts

3. POUR SCÈNES SUIVANTES (2, 3, 4... N) - MODE I2V
   Pour chaque scène, générez un prompt SIMPLE incluant:
   - Référence au sujet tel que visible dans la frame précédente
   - NOUVELLE action avec MODIFICATEUR D'INTENSITÉ (obligatoire: slowly/quickly/gently/rapidly/etc.)
   - Mouvement arrière-plan SI applicable
   - Mouvement caméra SI souhaité
   - "maintaining [style]" pour cohérence

   IMPORTANT I2V:
   - NE PAS re-décrire les parties statiques déjà dans l'image source
   - NE PAS contredire le contenu de l'image source
   - SE CONCENTRER uniquement sur le MOUVEMENT/ACTION
   - Garder le prompt court et focalisé

4. CARACTÉRISTIQUES DE CONTINUITÉ
   Éléments à maintenir à travers TOUTES les scènes:
   - Descripteurs du sujet principal (mêmes caractéristiques distinctives)
   - Style visuel (répéter dans chaque prompt)
   - Ton/ambiance général
   - Cohérence d'éclairage (temps de jour constant sauf transition intentionnelle)

5. PARAMÈTRES TECHNIQUES PAR SCÈNE
   Pour chaque scène, spécifiez:
   - Seed: {base_seed} pour scène 1, puis {base_seed+1}, {base_seed+2}, etc.
   - Duration: 5 secondes
   - FPS: 24
   - Resolution: 1080p (Pro) ou 720p (Lite)
   - CFG Scale: 7.5
   - Mode: "t2v" pour scène 1, "i2v" pour scènes 2+

6. FORMAT DE SORTIE
   Pour chaque scène, fournissez:

   SCÈNE [N]:
   MODE: [t2v ou i2v]
   PROMPT: [prompt simple et direct]
   IMAGE SOURCE: [None pour scène 1, "last_frame_of_scene_[N-1]" pour autres]
   SEED: [valeur]
   INTENSITÉ MOUVEMENT: [subtile/modérée/dynamique]
   MOUVEMENT CAMÉRA: [type et intensité si applicable]
   TRANSITION NOTE: [comment frame finale connecte à scène suivante]

EXEMPLES DE PROMPTS SEEDANCE (STYLE):
✅ BON: "Woman with blue jacket walks forward slowly, camera follows smoothly, maintaining cinematic style"
✅ BON: "Chef chops vegetables quickly, camera pushes in, warm kitchen lighting"
✅ BON: "Car accelerates rapidly forward, camera tracking alongside, desert highway"

❌ MAUVAIS: "A sophisticated female individual wearing an elegant azure-colored jacket proceeds to ambulate in a forward trajectory at a deliberately reduced velocity while the camera apparatus maintains a smooth following motion throughout the duration of the shot maintaining the previously established cinematic visual aesthetic"
❌ MAUVAIS: "Person moves" (manque intensité et détails)

Générez maintenant les prompts pour toutes les scènes identifiées.
```

---

## Meta-Prompts Spécialisés par Type de Contenu

### 1. Meta-Prompt pour Vidéo Narrative/Histoire

#### Version WAN 2.2

```
CONTEXTE: Génération de vidéo narrative avec arc narratif cohérent

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE NARRATIVE À SUIVRE:
- Introduction (Scènes 1-2): Établir personnage et contexte
- Développement (Scènes 3-5): Action principale, progression
- Climax (Scène 6): Point culminant
- Résolution (Scènes 7-8): Conclusion

FOCUS SPÉCIAL:
- Cohérence du personnage principal (mêmes descripteurs précis chaque scène)
- Progression émotionnelle visible (expressions faciales, langage corporel)
- Continuité spatiale (même lieu = mêmes éléments d'environnement)
- Évolution de l'éclairage si passage du temps

ÉLÉMENTS À MAINTENIR ABSOLUMENT:
- Apparence du personnage: {à extraire}
- Vêtements: {à extraire}
- Lieu principal: {à extraire}
- Ton émotionnel: {à extraire}

Générez les prompts WAN 2.2 (80-120 mots chacun) en suivant cette structure narrative.
Chaque scène doit faire avancer l'histoire tout en maintenant cohérence visuelle totale.
```

#### Version Seedance 1.0

```
CONTEXTE: Génération de vidéo narrative avec arc narratif cohérent

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE NARRATIVE À SUIVRE:
- Introduction (Scènes 1-2): Établir personnage et contexte
- Développement (Scènes 3-5): Action principale
- Climax (Scène 6): Point culminant
- Résolution (Scènes 7-8): Conclusion

CARACTÉRISTIQUES DISTINCTIVES DU PERSONNAGE:
Identifiez et répétez dans CHAQUE prompt: {à extraire - ex: "elderly man with white beard", "woman wearing sunglasses"}

FOCUS I2V:
- Scène 1: T2V - Établir personnage et environnement
- Scènes 2+: I2V - Décrire UNIQUEMENT nouvelle action/mouvement
- Ne PAS re-décrire l'environnement si inchangé
- Intensité de mouvement OBLIGATOIRE dans chaque prompt

PROGRESSION ÉMOTIONNELLE:
Scène 1: {émotion initiale}
Scène 2: {évolution}
...
Scène N: {émotion finale}

Générez des prompts Seedance SIMPLES et DIRECTS pour chaque scène.
Focus sur mouvement et action, pas sur re-description de l'existant.
```

### 2. Meta-Prompt pour Vidéo Produit/Commerciale

#### Version WAN 2.2

```
CONTEXTE: Vidéo de présentation produit professionnelle

PRODUIT À PRÉSENTER:
{product_description}

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE COMMERCIALE RECOMMANDÉE:
- Scène 1: Establishing shot - Contexte et ambiance
- Scène 2: Reveal - Apparition du produit
- Scène 3-4: Features - Détails et fonctionnalités
- Scène 5-6: Action - Produit en utilisation
- Scène 7: Hero shot - Plan signature mémorable

GUIDELINES PRODUIT:
- Éclairage professionnel constant (préciser source et type)
- Produit toujours au centre de l'attention
- Mouvements de caméra fluides et professionnels (éviter "handheld")
- Palette de couleurs cohérente renforçant la marque
- Qualité cinématographique maximale

DÉTAILS PRODUIT À MAINTENIR:
- Couleur exacte: {à extraire}
- Matériaux/Textures: {à extraire}
- Taille/Proportions: {à extraire}
- Éléments distinctifs: {à extraire}

STYLE VISUEL:
{luxury/modern/minimalist/dynamic/etc.}

Générez prompts WAN 2.2 (80-120 mots) optimisés pour présentation produit.
Utiliser prompts négatifs stricts: no blur, no distortion, no low quality, no inconsistent lighting.
```

#### Version Seedance 1.0

```
CONTEXTE: Vidéo de présentation produit professionnelle

PRODUIT À PRÉSENTER:
{product_description}

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE COMMERCIALE RECOMMANDÉE:
- Scène 1 (T2V): Establishing - Produit dans contexte
- Scène 2 (I2V): Rotation - Camera orbits slowly around product
- Scène 3 (I2V): Detail - Camera pushes in, revealing features
- Scène 4 (I2V): Action - Produit en utilisation
- Scène 5 (I2V): Hero - Plan signature final

CARACTÉRISTIQUES DISTINCTIVES PRODUIT:
À répéter dans chaque prompt: {ex: "red sports car with racing stripes", "silver smartphone with glass back"}

MOUVEMENTS CAMÉRA PROFESSIONNELS:
- Scène 1: {type de mouvement - ex: "camera slowly pushes forward"}
- Scène 2: {ex: "camera orbits smoothly around product"}
- Scène 3: {ex: "camera zooms in gently"}
- Scène 4: {ex: "camera follows product action"}
- Scène 5: {ex: "camera pulls back dramatically"}

STYLE VISUEL À MAINTENIR:
{professional/luxury/modern/minimalist} + "maintaining {style} throughout"

Générez prompts Seedance SIMPLES pour chaque scène.
Mode I2V optimal pour contrôle précis de la composition produit.
Intensité mouvement: "slowly", "smoothly", "gently" pour professionnalisme.
```

### 3. Meta-Prompt pour Vidéo Pédagogique/Tutoriel

#### Version WAN 2.2

```
CONTEXTE: Vidéo pédagogique étape par étape

SUJET D'ENSEIGNEMENT:
{tutorial_topic}

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE PÉDAGOGIQUE:
- Scène 1: Introduction - Présentation du sujet et instructeur
- Scènes 2-N-1: Étapes - Une scène par étape principale
- Scène N: Résultat final - Produit/résultat terminé

GUIDELINES PÉDAGOGIQUES:
- Clarté visuelle maximale (éclairage uniforme, pas d'ombres distrayantes)
- Mouvements de caméra lents et délibérés (aider compréhension)
- Focus sur les mains/actions si démonstration pratique
- Pas de mouvements brusques (peuvent distraire de l'apprentissage)
- Plans suffisamment longs pour voir l'action complète

COHÉRENCE INSTRUCTEUR:
Si instructeur visible:
- Apparence: {à extraire}
- Vêtements: {à extraire}
- Position: {à extraire}

ENVIRONNEMENT PÉDAGOGIQUE:
- Lieu: {à extraire - ex: "modern kitchen", "workshop", "studio"}
- Outils/Matériaux: {à extraire}
- Disposition: {à maintenir constant}

STYLE:
Professionnel, clair, instructif, non-distrayant

Générez prompts WAN 2.2 (80-120 mots) pour chaque étape.
Prompts négatifs: no blur, no fast motion, no distracting elements, no poor lighting.
```

#### Version Seedance 1.0

```
CONTEXTE: Vidéo pédagogique étape par étape

SUJET D'ENSEIGNEMENT:
{tutorial_topic}

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE PÉDAGOGIQUE:
- Scène 1 (T2V): Introduction et setup
- Scènes 2-N (I2V): Une scène par étape
- Chaque étape montre action clairement

CARACTÉRISTIQUES DISTINCTIVES:
Instructeur (si visible): {ex: "man wearing black apron", "woman with glasses"}
Setup/Workspace: {ex: "wooden cutting board", "white workbench"}

MOUVEMENTS PÉDAGOGIQUES:
- Intensité: "slowly", "gently", "carefully" (jamais "quickly" sauf si pertinent)
- Caméra: "camera pushes in slowly to show detail" ou "fixed camera" pour clarté
- Actions: Décrire chaque geste précisément

SÉQUENCE I2V OPTIMALE:
Chaque scène part de la frame finale de la précédente, montrant progression naturelle de l'activité.

EXEMPLE:
Scène 1: "Chef in black apron places ingredients on wooden board, camera slowly pushes in, professional kitchen lighting"
Scène 2: "Chef picks up knife and begins chopping vegetables slowly, camera fixed, maintaining professional setup"
Scène 3: "Chef continues chopping, vegetables neatly arranged, hands move carefully, camera zooms in gently on cutting board"

Générez prompts Seedance SIMPLES et CLAIRS pour chaque étape.
Priorité: Clarté de l'action > effets visuels complexes.
```

### 4. Meta-Prompt pour Vidéo Atmosphérique/Ambiance

#### Version WAN 2.2

```
CONTEXTE: Création d'ambiance et atmosphère sans narration forte

AMBIANCE DÉSIRÉE:
{mood_description}

DEMANDE UTILISATEUR:
{user_request}

FOCUS ATMOSPHÉRIQUE:
- Mouvements lents et contemplatifs
- Éclairage comme élément narratif principal
- Textures et détails riches
- Composition artistique
- Cohérence de "mood" absolue

PALETTE DE COULEURS:
{à extraire - ex: "warm golden tones", "cool blue palette", "desaturated earth tones"}

ÉLÉMENTS ATMOSPHÉRIQUES À MAINTENIR:
- Qualité de lumière: {à extraire}
- Temps/Météo: {à extraire}
- Textures dominantes: {à extraire}
- Rythme visuel: {lent/méditatif/etc.}

MOUVEMENTS CAMÉRA CONTEMPLATIFS:
- Prefer: slow push, gentle pan, crane up slowly, orbit slowly
- Avoid: fast movements, handheld, quick cuts

STYLE VISUEL:
{cinematic/dreamlike/ethereal/moody/atmospheric/etc.}

Générez prompts WAN 2.2 (80-120 mots) riches en détails d'ambiance.
Focus: lumière volumétrique, textures, atmosphère, effets naturels (brume, particules, etc.).
Prompts négatifs: no harsh lighting, no sharp movements, no distracting elements.
```

#### Version Seedance 1.0

```
CONTEXTE: Création d'ambiance et atmosphère contemplative

AMBIANCE DÉSIRÉE:
{mood_description}

DEMANDE UTILISATEUR:
{user_request}

FOCUS ATMOSPHÉRIQUE:
- Mouvements SUBTILS ("slowly", "gently", "subtly")
- Éléments naturels en mouvement doux (mist, leaves, water, clouds)
- Caméra lente et fluide
- Cohérence de mood total

ÉLÉMENTS CARACTÉRISTIQUES:
Scène principale: {ex: "ancient temple in misty forest", "lakeside at golden hour"}
Éléments en mouvement: {ex: "fog drifting", "water rippling", "leaves falling"}

PALETTE & AMBIANCE:
{warm/cool/neutral} tones, {peaceful/mysterious/melancholic/uplifting} mood

MOUVEMENTS RECOMMANDÉS:
- Sujet/Éléments: "drifts slowly", "moves gently", "sways subtly"
- Caméra: "camera pans slowly", "camera cranes up gently", "camera orbits smoothly"
- Jamais "quickly" ou "rapidly" - toujours contemplatif

SÉQUENCE ATMOSPHÉRIQUE TYPE:
Scène 1: Wide establishing shot avec mouvement caméra lent
Scène 2-3: Exploration de l'espace, révélations graduelles
Scène 4-5: Détails et textures, mouvements subtils
Scène 6: Return to wide, bouclage poétique

Générez prompts Seedance SIMPLES mais évocateurs.
Mode I2V idéal pour contrôle de composition atmosphérique.
Répéter descripteurs d'ambiance dans chaque scène pour cohérence de mood.
```

### 5. Meta-Prompt pour Vidéo d'Action/Dynamique

#### Version WAN 2.2

```
CONTEXTE: Séquence d'action dynamique et énergétique

TYPE D'ACTION:
{action_description}

DEMANDE UTILISATEUR:
{user_request}

STRUCTURE D'ACTION:
- Scène 1: Build-up - Tension avant l'action
- Scènes 2-5: Action principale - Mouvements dynamiques
- Scène 6: Peak - Point le plus intense
- Scène 7-8: Slow-down - Décélération ou résolution

GUIDELINES ACTION:
- Mouvements rapides et précis (quickly, rapidly, frantically)
- Caméra dynamique (tracking, following, handheld si pertinent)
- Motion blur acceptable et souhaitable pour vitesse
- Contraste entre moments rapides et moments de répit
- Cohérence du sujet malgré mouvement rapide

SUJET PRINCIPAL:
- Description: {à extraire}
- Caractéristiques distinctives: {à extraire - important même en mouvement}
- Action principale: {à extraire}

ENVIRONNEMENT DYNAMIQUE:
- Lieu: {à extraire}
- Éléments en mouvement: {à extraire}
- Obstacles/Interactions: {à extraire}

INTENSITÉ PAR SCÈNE:
Scène 1: {slow/moderate}
Scène 2: {moderate/fast}
Scène 3-5: {fast/rapid/frantic}
Scène 6: {peak intensity}
Scène 7-8: {slowing down}

STYLE:
High-energy, dynamic, cinematic action, fast-paced

Générez prompts WAN 2.2 (80-120 mots) avec progression d'intensité.
Utiliser adverbes d'intensité variés: quickly, rapidly, frantically, dramatically.
Prompts négatifs: no static frames, no slow motion (unless specified), no loss of subject.
```

#### Version Seedance 1.0

```
CONTEXTE: Séquence d'action dynamique et énergétique

TYPE D'ACTION:
{action_description}

DEMANDE UTILISATEUR:
{user_request}

CARACTÉRISTIQUES SUJET:
{ex: "athlete in red jersey", "sports car with racing stripes", "parkour runner in black"}

PROGRESSION D'INTENSITÉ:
Scène 1: Anticipation - "moves steadily", "camera follows"
Scène 2-3: Acceleration - "moves quickly", "camera tracks rapidly"
Scène 4-5: Peak action - "runs frantically", "accelerates rapidly", "camera follows dynamically"
Scène 6: Resolution - "slows down", "camera pulls back"

MODIFICATEURS D'INTENSITÉ ACTION:
- Build-up: steadily, purposefully
- Action: quickly, rapidly, swiftly
- Peak: frantically, explosively, dramatically
- Resolution: slowing down, gradually stopping

MOUVEMENTS CAMÉRA DYNAMIQUES:
- "camera tracks alongside rapidly"
- "camera follows action closely"
- "handheld camera for intensity" (si souhaité)
- "camera pans quickly following subject"

SÉQUENCE I2V POUR ACTION:
Chaque scène I2V capture phase suivante du mouvement.
Frame finale de scène N montre sujet en pleine action → Scène N+1 continue ce mouvement.

EXEMPLE:
Scène 1: "Runner in red jersey starts sprinting quickly, camera follows from side, urban street"
Scène 2: "Runner accelerates rapidly forward, camera tracks closely alongside, maintaining dynamic energy"
Scène 3: "Runner leaps over obstacle frantically, camera follows action smoothly, high-intensity movement"

Générez prompts Seedance SIMPLES avec INTENSITÉ CLAIRE.
I2V excellent pour continuité de mouvement rapide.
Maintenir caractéristiques distinctives du sujet malgré vitesse.
```

---

## Templates de Scène Réutilisables

### Templates WAN 2.2

#### Template Scène Initiale (Scène 1)

```
{detailed_subject_description with distinctive features},
{complete_environment with foreground and background},
{initial_action with intensity adverb},
camera {movement_type} {speed_adverb},
{lighting_description with source and quality},
{visual_style and aesthetic},
{color_palette if specific},
5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no distortion, no watermark, no low quality, {scene_specific_negatives}
```

#### Template Scène de Continuation (Scène 2+)

```
Continuing from previous scene, {reference_to_previous_end_state},
{same_subject_description maintained}, {new_action with intensity},
{environment_evolution if applicable},
camera {new_movement or continuation},
{lighting_maintained or evolved},
maintaining {visual_style},
smooth transition, 5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no distortion, no style inconsistency, {scene_specific_negatives}
```

#### Template Transition de Lieu

```
Transitioning to new location, {subject_description maintained},
{new_environment_description},
{subject_enters or is revealed in new space},
camera {movement_type establishing new space},
{new_lighting appropriate to location},
maintaining {visual_style and character consistency},
5 seconds, 24fps, cinematic quality

NEGATIVE: no abrupt cuts, no subject inconsistency, no lighting contradictions, {scene_specific_negatives}
```

### Templates Seedance 1.0

#### Template Scène Initiale T2V (Scène 1)

```
{Subject with distinctive features} {action with intensity adverb},
{environment in 1-2 keywords},
camera {movement type and speed if applicable},
{visual style}, 5 seconds, 24fps
```

**Exemple:**
```
Elderly man with white beard walks forward slowly in ancient library,
camera follows smoothly, cinematic realism, 5 seconds, 24fps
```

#### Template Scène I2V (Scène 2+)

```
{Subject reference from previous frame} {new action with intensity adverb},
{background movement if applicable},
camera {movement type and speed if applicable},
maintaining {visual style}
```

**Exemple:**
```
Elderly man with white beard reaches for book and opens it gently,
dust particles floating in light, camera pushes in slowly,
maintaining cinematic realism
```

#### Template Multi-Shot avec Cut

```
{Subject action in current setup with intensity},
Cut to {new angle or view},
{subject continues or new action},
camera {new movement},
maintaining {visual style}
```

**Exemple:**
```
Chef chops vegetables quickly on cutting board, warm kitchen lighting,
Cut to close-up of hands working precisely,
camera fixed on detail, maintaining professional culinary style
```

#### Template Atmosphérique Contemplatif

```
{Scene/environment description}, {natural element} {moves with subtle intensity},
{additional atmospheric detail},
camera {slow movement type},
{mood descriptor}, {visual style}
```

**Exemple:**
```
Misty mountain lake at dawn, gentle fog drifts slowly across water surface,
birds flying in distance, camera pans right slowly revealing peaks,
peaceful atmosphere, cinematic realism
```

---

## Système de Variables pour Meta-Prompts

### Variables Extractibles de la Demande Utilisateur

```python
# Variables à extraire automatiquement
{
  "user_request": str,              # Demande complète utilisateur
  "number_of_scenes": int,          # Nombre scènes calculé (4-8 optimal)
  "total_duration": int,            # Durée totale en secondes
  "main_subject": str,              # Sujet principal
  "subject_features": list,         # Caractéristiques distinctives
  "visual_style": str,              # Style visuel global
  "mood_tone": str,                 # Ambiance/ton
  "color_palette": str,             # Palette de couleurs
  "lighting_type": str,             # Type d'éclairage principal
  "camera_style": str,              # Style caméra (smooth/dynamic/static/etc.)
  "environment_type": str,          # Type d'environnement
  "action_type": str,               # Type d'action (contemplative/dynamic/etc.)
  "continuity_elements": list,      # Éléments clés à maintenir
  "scene_breakdown": [              # Découpage scènes
    {
      "scene_number": int,
      "description": str,
      "action": str,
      "intensity": str,
      "camera_movement": str,
      "duration": int
    }
  ]
}
```

### Exemple d'Extraction Automatique

**Input Utilisateur:**
```
"Je veux une vidéo cinématographique montrant un chef préparant un plat gastronomique
dans une cuisine moderne. L'ambiance doit être professionnelle et chaleureuse avec
des mouvements de caméra fluides. Environ 30 secondes."
```

**Variables Extraites:**
```python
{
  "user_request": "Je veux une vidéo cinématographique...",
  "number_of_scenes": 6,           # 30s / 5s par scène
  "total_duration": 30,
  "main_subject": "chef",
  "subject_features": ["professional attire", "focused expression"],
  "visual_style": "cinematic realism",
  "mood_tone": "professional and warm",
  "color_palette": "warm tones",
  "lighting_type": "professional kitchen lighting, warm ambient",
  "camera_style": "smooth and fluid",
  "environment_type": "modern kitchen",
  "action_type": "methodical and professional",
  "continuity_elements": ["chef appearance", "kitchen setup", "warm lighting", "professional atmosphere"],
  "scene_breakdown": [
    {
      "scene_number": 1,
      "description": "Establishing shot of modern kitchen",
      "action": "Chef enters frame",
      "intensity": "calm and purposeful",
      "camera_movement": "slow push forward",
      "duration": 5
    },
    {
      "scene_number": 2,
      "description": "Chef at workstation",
      "action": "Prepares ingredients",
      "intensity": "methodical",
      "camera_movement": "pan right revealing setup",
      "duration": 5
    },
    # ... etc pour scènes 3-6
  ]
}
```

---

## Prompts Négatifs Universels par Catégorie

### Pour WAN 2.2

#### Base Universelle (Toutes Scènes)
```
no blur, no distortion, no watermark, no text overlay, no logo,
no low quality, no compression artifacts, no noise,
no inconsistent lighting, no color shifts between frames
```

#### + Ajouts par Type de Contenu

**Personnages/Portraits:**
```
+ no multiple subjects (unless specified), no deformed features,
no inconsistent facial features, no changing hair/clothes,
no duplicate persons
```

**Produits:**
```
+ no product deformation, no inconsistent materials,
no poor reflections, no incorrect colors,
no background distractions
```

**Action/Mouvement:**
```
+ no subject loss, no motion artifacts (unless stylistic),
no frame stuttering, no inconsistent speed
```

**Atmosphérique:**
```
+ no harsh lighting, no sharp movements,
no distracting elements, no modern intrusions (if historical/fantasy)
```

**Pédagogique:**
```
+ no fast motion, no distracting elements,
no poor lighting on action, no obstructed view of main action
```

### Pour Seedance 1.0

**Important:** Seedance 1.0 **ne supporte PAS** les prompts négatifs.

**Alternative:** Formuler positivement ce que vous voulez au lieu de ce que vous ne voulez pas.

❌ N'utilisez PAS: "no blur, no distortion"
✅ Utilisez: "sharp focus, clear details"

❌ N'utilisez PAS: "no fast movement"
✅ Utilisez: "moves slowly and carefully"

---

## Workflow Complet d'Implémentation

### Étape 1: Réception Demande Utilisateur

```python
def process_user_request(user_input, model_choice):
    """
    model_choice: "wan22" ou "seedance10"
    """
    # Sélectionner meta-prompt approprié
    if model_choice == "wan22":
        meta_prompt = META_PROMPT_WAN22_UNIVERSAL
    else:
        meta_prompt = META_PROMPT_SEEDANCE10_UNIVERSAL

    # Remplir les variables
    meta_prompt_filled = meta_prompt.format(
        user_request=user_input
    )

    return meta_prompt_filled
```

### Étape 2: Génération des Prompts de Scène via LLM

```python
def generate_scene_prompts(meta_prompt, llm_client):
    """
    Envoie le meta-prompt à un LLM (GPT-4, Claude, etc.)
    pour générer les prompts individuels
    """
    response = llm_client.complete(meta_prompt)

    # Parser la réponse structurée
    scenes = parse_scene_prompts(response)

    return scenes

def parse_scene_prompts(llm_response):
    """
    Parse la réponse du LLM pour extraire les prompts structurés
    """
    scenes = []
    # Logique de parsing selon format de sortie défini
    # Extraire pour chaque scène:
    # - scene_number
    # - prompt_text
    # - negative_prompt (si WAN 2.2)
    # - seed
    # - technical_params

    return scenes
```

### Étape 3: Génération Vidéo Séquentielle

```python
def generate_video_sequence(scenes, model_choice):
    videos = []
    last_frame = None

    for scene in scenes:
        # Configuration selon modèle
        if model_choice == "wan22":
            params = {
                "prompt": scene["prompt_text"],
                "negative_prompt": scene["negative_prompt"],
                "length": 121,
                "fps": 24,
                "resolution": "1080p",
                "seed": scene["seed"],
                "guidance_scale": 7.5
            }
            video = wan22_api.generate(params)

        elif model_choice == "seedance10":
            params = {
                "prompt": scene["prompt_text"],
                "duration": 5,
                "fps": 24,
                "resolution": "1080p",
                "seed": scene["seed"],
                "cfg_scale": 7.5
            }

            # Mode I2V si pas première scène
            if scene["scene_number"] > 1 and last_frame:
                params["mode"] = "i2v"
                params["image"] = last_frame
            else:
                params["mode"] = "t2v"

            video = seedance_api.generate(params)

        videos.append(video)

        # Extraire dernière frame pour scène suivante
        last_frame = extract_last_frame(video)

        # Optionnel: Validation cohérence
        if scene["scene_number"] > 1:
            consistency_score = check_visual_consistency(
                videos[-2],
                videos[-1]
            )
            if consistency_score < 0.85:
                # Log warning ou retry
                log_warning(f"Low consistency scene {scene['scene_number']}: {consistency_score}")

    return videos
```

### Étape 4: Post-Processing

```python
def finalize_video(videos, apply_color_grading=True):
    # Concaténer toutes les scènes
    final_video = concatenate_videos(videos)

    # Color grading uniforme (optionnel)
    if apply_color_grading:
        final_video = apply_color_correction(final_video)

    # Export
    output_path = export_video(
        final_video,
        resolution="1080p",
        fps=24,
        codec="h264"
    )

    return output_path
```

---

## Exemples Complets de Génération

### Exemple 1: Vidéo Narrative - WAN 2.2

**Demande Utilisateur:**
```
"Crée une vidéo montrant une femme découvrant un vieux livre magique dans une bibliothèque
abandonnée. Atmosphère mystérieuse et cinématographique. 25 secondes environ."
```

**Meta-Prompt Appliqué:**
```
[META_PROMPT_WAN22_UNIVERSAL avec spécialisation narrative]

Analyse: 5 scènes de 5 secondes chacune
Style: Mysterious, cinematic, fantasy
Personnage: Young woman, specific features to maintain
Environnement: Abandoned library
```

**Prompts Générés:**

**SCÈNE 1:**
```
PROMPT: Young woman with long dark hair wearing vintage brown coat,
standing at entrance of vast abandoned library, dusty books on towering shelves,
she walks forward slowly with cautious expression,
camera slowly pushes in following her movement,
dim natural light streaming through broken windows creating volumetric rays,
mysterious and ethereal atmosphere,
cinematic fantasy style with rich textures,
5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no distortion, no watermark, no multiple subjects,
no modern elements, no bright lighting, no clean environment

SEED: 42
```

**SCÈNE 2:**
```
PROMPT: Continuing from previous scene, young woman with dark hair in brown coat
approaches ancient wooden reading desk, her hand reaches out slowly toward
leather-bound book with glowing runes, dusty particles floating in light beams,
camera orbits around her gently revealing her fascinated expression,
maintaining dim mystical lighting with volumetric effects,
mysterious atmosphere intensifying, cinematic fantasy style preserved,
smooth transition, 5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no style inconsistency, no harsh lighting, no subject changes,
no modern objects, no clean surfaces

SEED: 43
```

**SCÈNE 3:**
```
PROMPT: Continuing seamlessly, woman with dark hair carefully opens glowing book,
magical golden light emanates from pages illuminating her face,
her eyes widen with wonder and slight fear, pages turning slowly by themselves,
camera pushes in dramatically on her awestruck expression then tilts down to book,
mystical golden light mixing with dusty blue ambient rays,
maintaining cinematic fantasy atmosphere, heightened magical elements,
5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no subject inconsistency, no loss of atmosphere, no poor lighting,
no non-magical modern lighting

SEED: 44
```

**SCÈNE 4:**
```
PROMPT: Continuing the magical moment, woman in brown coat holding open glowing book,
mystical symbols and glowing particles rising from pages floating around her,
she steps back slowly with mixed expression of fear and curiosity,
camera pulls back revealing magical energy spreading through library,
books on shelves beginning to glow faintly, golden and blue magical lighting dominant,
maintaining cinematic fantasy style, escalating magical intensity,
5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no style break, no subject changes, no loss of magical effects,
no inconsistent lighting, no modern elements

SEED: 45
```

**SCÈNE 5:**
```
PROMPT: Continuing the climactic moment, woman with dark hair surrounded by swirling magical energy,
ancient book floating in front of her radiating golden light,
she reaches toward it with determination, magical particles intensifying dramatically,
camera cranes up slowly revealing entire library awakening with mystical glow,
spectacular magical lighting throughout space, golden and blue hues dominant,
maintaining cinematic fantasy atmosphere, culminating magical revelation,
smooth conclusion, 5 seconds, 24fps, cinematic quality

NEGATIVE: no blur, no subject inconsistency, no weak magical effects, no poor composition,
no modern intrusions, no flat lighting

SEED: 46
```

### Exemple 2: Vidéo Produit - Seedance 1.0

**Demande Utilisateur:**
```
"Présentation professionnelle d'une montre de luxe en or. Mouvements de caméra
fluides et élégants. Éclairage luxueux. 20 secondes."
```

**Meta-Prompt Appliqué:**
```
[META_PROMPT_SEEDANCE10_UNIVERSAL avec spécialisation produit]

Analyse: 4 scènes de 5 secondes
Style: Luxury, professional, elegant
Produit: Gold luxury watch
Focus: I2V pour contrôle précis composition
```

**Prompts Générés:**

**SCÈNE 1 (T2V):**
```
MODE: t2v
PROMPT: Gold luxury watch with leather strap on black velvet display,
soft spotlight creating elegant reflections on gold case,
camera slowly pushes forward, professional luxury style, 5 seconds, 24fps

IMAGE SOURCE: None
SEED: 100
INTENSITÉ MOUVEMENT: Subtile (caméra seulement)
MOUVEMENT CAMÉRA: Push in slowly
```

**SCÈNE 2 (I2V):**
```
MODE: i2v
PROMPT: Gold watch rotates slowly revealing watch face details and roman numerals,
soft reflections moving across polished gold surface,
camera orbits smoothly around watch, maintaining luxury presentation style

IMAGE SOURCE: last_frame_of_scene_1
SEED: 101
INTENSITÉ MOUVEMENT: Slow rotation
MOUVEMENT CAMÉRA: Orbit smoothly
```

**SCÈNE 3 (I2V):**
```
MODE: i2v
PROMPT: Gold watch with leather strap, second hand ticks precisely,
camera zooms in gently on intricate watch mechanism visible through glass,
crystal reflections catching light beautifully, maintaining professional luxury style

IMAGE SOURCE: last_frame_of_scene_2
SEED: 102
INTENSITÉ MOUVEMENT: Minimal (second hand ticking)
MOUVEMENT CAMÉRA: Zoom in gently
```

**SCÈNE 4 (I2V):**
```
MODE: i2v
PROMPT: Gold luxury watch gleaming under spotlight, all details visible,
camera pulls back slowly revealing complete elegant presentation,
soft shadows on black velvet, maintaining sophisticated luxury atmosphere

IMAGE SOURCE: last_frame_of_scene_3
SEED: 103
INTENSITÉ MOUVEMENT: Subtile
MOUVEMENT CAMÉRA: Pull back slowly
```

---

## Checklist de Validation des Meta-Prompts

Avant de déployer un meta-prompt en production:

### Validation Technique

- [ ] Spécifie clairement le modèle cible (WAN 2.2 ou Seedance 1.0)
- [ ] Inclut les contraintes techniques correctes (durée, FPS, résolution)
- [ ] Format de sortie structuré et parsable
- [ ] Variables clairement identifiées avec {brackets}
- [ ] Instructions de cohérence explicites
- [ ] Gestion des seeds spécifiée

### Validation Créative

- [ ] Instructions de style visuel claires
- [ ] Guidelines de continuité explicites
- [ ] Éléments à maintenir identifiés
- [ ] Progression narrative/thématique définie
- [ ] Exemples de bon/mauvais prompts (si applicable)

### Validation Spécifique au Modèle

**Pour WAN 2.2:**
- [ ] Longueur de prompt spécifiée (80-120 mots)
- [ ] Prompts négatifs requis
- [ ] Structure narrative (ce que caméra voit → développement)
- [ ] Mouvements caméra avec intensité

**Pour Seedance 1.0:**
- [ ] Simplicité et clarté emphasées
- [ ] Intensité de mouvement obligatoire mentionnée
- [ ] Mode I2V expliqué pour scènes 2+
- [ ] Note: pas de prompts négatifs
- [ ] Caractéristiques distinctives requises

### Validation de Sortie

- [ ] Format permet extraction automatique
- [ ] Chaque scène a tous les paramètres requis
- [ ] Transitions entre scènes explicitées
- [ ] Seeds progressifs ou cohérents
- [ ] Notes de continuité présentes

---

## Optimisations et Best Practices

### 1. Utiliser un LLM Puissant pour Meta-Prompts

**Recommandé:**
- GPT-4 / GPT-4 Turbo
- Claude 3 Opus / Sonnet
- Autres modèles avec forte capacité de structuration

**Pourquoi:**
Les meta-prompts requièrent:
- Compréhension narrative complexe
- Extraction d'éléments de cohérence
- Génération de texte structuré
- Maintien de cohérence à travers multiple outputs

### 2. Température et Paramètres LLM

```python
llm_params = {
    "temperature": 0.7,      # Balance créativité/cohérence
    "top_p": 0.9,
    "max_tokens": 4000,      # Suffisant pour 6-8 scènes
    "presence_penalty": 0.1, # Éviter répétitions exactes
    "frequency_penalty": 0.1
}
```

### 3. Validation Automatique des Prompts Générés

```python
def validate_scene_prompt(prompt, model_type):
    issues = []

    if model_type == "wan22":
        # Vérifier longueur
        word_count = len(prompt.split())
        if word_count < 80 or word_count > 120:
            issues.append(f"Word count {word_count} outside optimal range 80-120")

        # Vérifier présence de prompt négatif
        if not prompt.get("negative_prompt"):
            issues.append("Missing negative prompt for WAN 2.2")

    elif model_type == "seedance10":
        # Vérifier présence modificateur intensité
        intensity_words = ["slowly", "quickly", "gently", "rapidly", "carefully",
                          "frantically", "smoothly", "steadily", "subtly", "dramatically"]
        if not any(word in prompt.lower() for word in intensity_words):
            issues.append("Missing movement intensity modifier for Seedance")

        # Vérifier pas de prompts négatifs
        if "no " in prompt or "without" in prompt:
            issues.append("Seedance does not support negative prompts")

    return issues
```

### 4. Système de Fallback

```python
def generate_with_fallback(scene, model_type, max_retries=3):
    for attempt in range(max_retries):
        try:
            video = generate_video(scene, model_type)

            # Vérifier qualité
            if quality_check(video):
                return video
            else:
                # Retry avec seed différent
                scene["seed"] += 1000

        except Exception as e:
            log_error(f"Generation failed attempt {attempt + 1}: {e}")

            if attempt < max_retries - 1:
                # Simplifier prompt pour retry
                scene["prompt"] = simplify_prompt(scene["prompt"])

    raise Exception(f"Failed to generate scene after {max_retries} attempts")
```

### 5. Cache et Réutilisation

```python
# Cache de prompts générés pour demandes similaires
prompt_cache = {}

def get_or_generate_prompts(user_request, model_type):
    # Créer hash de la demande
    request_hash = hash_request(user_request, model_type)

    if request_hash in prompt_cache:
        return prompt_cache[request_hash]

    # Générer si pas en cache
    prompts = generate_scene_prompts(user_request, model_type)
    prompt_cache[request_hash] = prompts

    return prompts
```

---

## Conclusion

Ces meta-prompts optimisés fournissent une base solide pour votre SaaS de génération vidéo scène par scène.

**Points Clés:**

1. **Deux systèmes distincts** pour WAN 2.2 et Seedance 1.0, reflétant leurs différences
2. **Meta-prompts spécialisés** par type de contenu (narratif, produit, pédagogique, etc.)
3. **Templates réutilisables** pour accélérer la génération
4. **Système de variables** pour personnalisation automatique
5. **Workflow complet** d'implémentation technique
6. **Validation et fallback** pour robustesse

**Recommandation d'Implémentation:**

- **Phase 1**: Implémenter meta-prompts universels pour WAN 2.2 et Seedance 1.0
- **Phase 2**: Ajouter meta-prompts spécialisés par type de contenu
- **Phase 3**: Optimiser avec cache, validation, et fallbacks
- **Phase 4**: Analytics pour amélioration continue basée sur usage réel

**Choix de Modèle par Défaut:**

Pour votre cas d'usage scène par scène:
- **Seedance 1.0** recommandé comme défaut (I2V excellent, rapide, cohérence de frames)
- **WAN 2.2** comme option avancée (contrôle granulaire, prompts négatifs, qualité cinématique maximale)

---

**Version du document**: 1.0
**Date**: Octobre 2025
**Usage**: SaaS de génération vidéo scène par scène
**Modèles**: WAN 2.2 (Alibaba Tongyi) & Seedance 1.0 (ByteDance)
