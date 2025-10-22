# Guide de Prompting Seedance 1.0 pour Génération Vidéo Scène par Scène

## Vue d'ensemble

Seedance 1.0 est un modèle de génération vidéo IA développé par ByteDance, reconnu pour sa capacité exceptionnelle à maintenir la cohérence entre frames et sa rapidité de génération. Le modèle excelle particulièrement en mode Image-to-Video, idéal pour votre cas d'usage scène par scène.

---

## Spécifications Techniques

### Durée et Frames
- **Durée standard**: 5 à 10 secondes par scène
- **Durée optimale pour votre SaaS**: **5 secondes** (pour cohérence avec workflow)
- **Frame rate**: 24 FPS (aspect cinématographique)

### Vitesse de Génération
- **Seedance 1.0 Pro**: Génère une vidéo 1080p de 5 secondes en environ **41.4 secondes** (NVIDIA-L20)
- Excellent pour un SaaS nécessitant des générations multiples

### Résolution

**Seedance 1.0 Lite:**
- 480p (prévisualisation rapide)
- 720p (qualité intermédiaire)

**Seedance 1.0 Pro:**
- 480p (tests rapides)
- 1080p (qualité professionnelle)

**Recommandation**: Utiliser **Pro en 1080p** pour production finale

### Aspect Ratios Supportés
- 16:9 (standard cinéma/YouTube)
- 9:16 (vertical, réseaux sociaux)
- 1:1 (carré, Instagram)
- 4:3 (classique)
- 3:4 (portrait)
- 21:9 (ultra-wide cinéma)
- 9:21 (ultra vertical)

---

## Structure de Prompt Optimale

### Formule Text-to-Video (T2V)
```
Sujet + Mouvement + Scène + Caméra/Style
```

### Formule Image-to-Video (I2V) - RECOMMANDÉE pour votre SaaS
```
Sujet + Mouvement du sujet + Mouvement de l'arrière-plan + Mouvement de la caméra
```

**Important pour I2V:**
Puisque la scène existe déjà dans l'image de départ, **réduisez ou évitez** les descriptions de parties statiques/inchangées. Concentrez-vous sur les **mouvements et actions**.

### Principe de Base
**Gardez les prompts simples et directs** - Le modèle étend intelligemment les prompts basés sur votre expression.

---

## Meilleures Pratiques de Prompting

### 1. Simplicité et Clarté

**Utilisez des mots et structures de phrases simples:**
- ✅ "Woman walks forward slowly"
- ❌ "A female individual proceeds in a forward trajectory at a deliberately reduced velocity"

**Le modèle étend automatiquement**, pas besoin de sur-détailler.

### 2. Spécificité de l'Intensité du Mouvement

**CRITIQUE**: Le modèle **ne peut pas** obtenir le degré de mouvement de l'image de référence - il **DOIT** être spécifié dans le prompt.

**Exemples de transformation:**
- Faible: "the car drove by" → "the car drove by slowly"
- Moyen: "the car drove by" → "the car drove by"
- Fort: "the car drove by" → "the car drove by quickly"

**Technique d'exagération:**
Pour renforcer l'expressivité, exagérez légèrement:
- "man roaring" → "man roaring madly"
- "tree swaying" → "tree swaying violently in strong wind"
- "person walking" → "person running frantically"

**Modificateurs d'intensité utiles:**
- slowly, gently, subtly (faible)
- steadily, normally (moyen)
- quickly, rapidly, frantically, violently, dramatically (fort)

### 3. Contrôle de la Caméra

**Force de Seedance 1.0**: Réponse exceptionnelle au langage naturel pour mouvements caméra.

**Mouvements supportés:**
- Surround / Orbit
- Aerial / Drone shot
- Zoom in / Zoom out
- Pan left / Pan right
- Follow / Tracking
- Handheld / Shaky cam
- Camera switching / Cut to

**Exemples de prompts caméra:**
- "camera slowly orbits around the subject"
- "aerial view descending toward the scene"
- "camera zooms in on her face"
- "handheld camera following the runner"
- "smooth tracking shot alongside the car"

### 4. Séquences Multi-Plans (Multi-Shot)

**Capacité unique**: Seedance 1.0 peut générer plusieurs plans consécutifs depuis un seul prompt, tout en maintenant cohérence du sujet et style.

**Technique de transition:**
Connectez les changements de caméra avec des mots de prompt clairs:
- "Cut to"
- "Camera cut to"
- "Camera switching to"

**Structure de prompt multi-plans:**
```
[Plan 1 description], Cut to [Plan 2 description avec nouveau contexte si nécessaire]
```

**Exemple:**
```
Close-up of chef chopping vegetables in busy kitchen,
Cut to wide shot revealing entire restaurant interior,
customers dining in background, warm ambient lighting
```

**Important**: Si la scène change après le cut, décrivez la nouvelle scène.

---

## Cohérence entre Frames et Scènes

### Points Forts de Seedance 1.0

**Meilleur de sa classe pour:**
- Motion smoothness (fluidité du mouvement)
- Frame consistency (cohérence entre frames)
- Visual fidelity (fidélité visuelle)

### Dimensions de Préservation (I2V)

Le modèle maintient la cohérence sur plusieurs dimensions:
1. **Subject consistency**: Le sujet principal reste identique
2. **Stylistic coherence**: Style visuel constant
3. **Material fidelity**: Textures et matériaux cohérents
4. **Visual content alignment**: Alignement avec l'image source
5. **Color and lighting consistency**: Couleurs et éclairage stables

### Techniques pour Maximiser la Cohérence

**1. Utiliser le même seed:**
Pour maintenir cohérence visuelle à travers scènes multiples, utilisez le même seed ou seeds très proches.

**2. Prompts détaillés et structurés:**
Plus le prompt est détaillé, meilleure est la stabilité des frames.

**3. Écrire les connexions entre plans:**
Pour multi-shots, expliciter les relations inhérentes entre les plans.

**4. Ajustement des paramètres:**
Combinez descriptions de scène claires avec ajustement de paramètres pour maximiser:
- Stabilité des frames
- Adhérence au prompt
- Qualité cinématographique

---

## Mode Image-to-Video (I2V) - Optimisé pour votre SaaS

### Workflow Recommandé

**Votre cas d'usage: Scène par Scène avec Continuité**

1. **Scène 1**: Génération T2V ou I2V depuis image initiale
2. **Extraction**: Frame finale de Scène 1
3. **Scène 2**: I2V depuis frame finale de Scène 1
4. **Répéter**: Pour toutes les scènes suivantes

### Prompting pour I2V

**Principe clé**: Écrivez basé sur le **contenu de l'image d'entrée**.

**Ce qu'il faut faire:**
- Identifier clairement le sujet
- Spécifier l'action ou mouvement de caméra désiré
- Indiquer l'intensité du mouvement
- Mentionner changements d'arrière-plan si pertinent

**Ce qu'il faut éviter:**
- Décrire des parties statiques déjà visibles dans l'image
- Contredire le contenu de l'image
- Sur-décrire l'environnement existant

**Template I2V:**
```
[Identification du sujet dans l'image] + [action/mouvement désiré avec intensité] + [mouvement caméra si applicable]
```

### Exemples I2V

**Exemple 1: Portrait→Action**
- **Image**: Femme debout dans un café
- **Prompt**: "Woman with blue jacket walks forward slowly, camera follows smoothly"

**Exemple 2: Paysage→Mouvement Caméra**
- **Image**: Montagne au lever du soleil
- **Prompt**: "Camera slowly pans right revealing valley below, gentle morning mist moving"

**Exemple 3: Objet→Interaction**
- **Image**: Voiture garée dans rue
- **Prompt**: "Red sports car accelerates quickly forward, camera tracking alongside"

### Gestion des Contradictions

**IMPORTANT**: Les prompts **ne doivent PAS** contredire le contenu de l'image ou les paramètres de base.

**Exemples de contradictions à éviter:**
- Image diurne + Prompt "night scene"
- Image personnage blond + Prompt "dark-haired person"
- Image intérieur + Prompt "outdoor landscape"

**Le modèle ne répond PAS aux prompts négatifs** - Ne les utilisez pas.

---

## Stratégie pour Génération Scène par Scène

### Système à Deux Niveaux pour votre SaaS

#### Niveau 1: Meta-Prompt (Prompt Maître)

Le meta-prompt analyse la demande utilisateur et génère les prompts individuels pour chaque scène.

**Éléments à extraire:**
- Narration complète
- Style visuel global
- Ton et ambiance
- Nombre de scènes requises
- Éléments de continuité clés

**Structure du meta-prompt:**
```
Analyse cette demande vidéo et génère des prompts Seedance 1.0 I2V pour chaque scène:
- Maintenir cohérence de [style visuel]
- Assurer continuité de [éléments clés]
- Chaque scène dure 5 secondes
- Chaque prompt doit décrire le mouvement depuis la frame précédente
- Format: Simple, direct, mouvement spécifique avec intensité
```

#### Niveau 2: Prompts de Scène Individuelle

**Scène 1 (T2V ou I2V initiale):**
```
[Sujet principal détaillé], [action initiale avec intensité],
[mouvement caméra si applicable], [style visuel],
5 seconds, 24fps
```

**Scènes Suivantes (I2V depuis frame précédente):**
```
[Référence au sujet dans frame précédente], [nouvelle action avec intensité],
[mouvement arrière-plan si applicable], [mouvement caméra],
maintaining [style visuel]
```

### Template de Continuité

**Pour chaque scène N (N > 1):**
```python
# Pseudo-structure
prompt = f"""
{subject_from_previous_frame} {new_action} {intensity_modifier},
{background_movement if any}, {camera_movement},
maintaining {visual_style}
"""
```

**Exemple concret - Séquence 3 scènes:**

**Scène 1 (T2V):**
```
Young chef in white uniform chopping vegetables in modern kitchen,
focused expression, quick precise movements,
camera slowly pushes in, warm professional lighting,
cinematic realism, 5 seconds
```

**Scène 2 (I2V depuis frame finale Scène 1):**
```
Chef in white uniform looks up from cutting board and smiles,
camera pans right revealing sous-chef entering,
maintaining warm kitchen lighting and cinematic style
```

**Scène 3 (I2V depuis frame finale Scène 2):**
```
Two chefs interact, main chef gestures toward ingredients,
sous-chef nods and moves to stove quickly,
camera pulls back revealing full kitchen workspace,
maintaining warm professional atmosphere
```

---

## Éléments de Continuité Critiques

### À Maintenir Absolument

1. **Sujet principal**
   - Apparence physique
   - Vêtements
   - Caractéristiques distinctives
   - Position approximative dans le frame

2. **Style visuel**
   - Traitement colorimétrique
   - Grain et texture
   - Niveau de réalisme (photorealistic, stylized, etc.)

3. **Éclairage**
   - Direction de la lumière
   - Intensité globale
   - Température de couleur
   - Temps de jour (si extérieur)

4. **Ambiance et ton**
   - Mood général (joyeux, sombre, mystérieux, etc.)
   - Rythme (lent et contemplatif vs rapide et dynamique)

5. **Environnement**
   - Cohérence spatiale si même lieu
   - Cohérence temporelle (jour/nuit)

### Paramètres Techniques pour Cohérence

**Seed:**
- Même seed pour toutes les scènes: Cohérence maximale
- Seeds proches (+1 à +10): Cohérence forte avec variations subtiles
- Seeds aléatoires: Pour diversité intentionnelle (déconseillé pour continuité)

**Autres paramètres:**
- **Guidance/CFG Scale**: Maintenir constant (typiquement 7-9)
- **Resolution**: Toujours identique
- **FPS**: Toujours 24 fps
- **Duration**: Toujours 5 secondes

---

## Gestion des Caractéristiques Prominentes

### Technique de Localisation du Sujet

**Quand le sujet a des caractéristiques distinctives**, les ajouter aide à mieux localiser le sujet:

**Exemples:**
- "elderly man with white beard"
- "woman wearing sunglasses and red hat"
- "dog with spotted fur"
- "car with racing stripes"
- "building with clock tower"

**Pourquoi c'est important:**
Le modèle peut mieux "suivre" le sujet entre frames successives quand il a des marqueurs visuels clairs.

**Application pour continuité:**
Répétez ces caractéristiques dans chaque prompt de scène pour renforcer la cohérence.

---

## Gestion des Problèmes ("Collapse")

### Qu'est-ce que le "Collapse"?

Résultats inattendus ou de mauvaise qualité, tels que:
- Mouvements erratiques
- Perte de cohérence du sujet
- Artefacts visuels
- Incohérence avec le prompt

### Solutions

**1. Régénération multiple:**
Si collapse survient, essayez de générer la vidéo plusieurs fois et sélectionnez le meilleur résultat.

**2. Ajustement du prompt:**
- Simplifiez le prompt si trop complexe
- Clarifiez l'intensité du mouvement
- Vérifiez absence de contradictions avec l'image source (I2V)

**3. Modification des paramètres:**
- Testez différents seeds
- Ajustez le CFG/Guidance scale
- Essayez résolution différente temporairement

**4. Paramètre caméra:**
Si mouvement de caméra est mentionné dans le prompt, assurez-vous que le paramètre de base indique **"not fixed camera"**.

---

## Exemples de Prompts Optimisés

### Exemple 1: Portrait Émotionnel (I2V)

**Image de départ**: Gros plan femme regardant au loin
**Prompt**:
```
Woman slowly turns her head toward camera with gentle smile appearing,
soft natural lighting, subtle hair movement in breeze,
maintaining photorealistic style
```

### Exemple 2: Paysage Dynamique (I2V)

**Image de départ**: Lac de montagne calme
**Prompt**:
```
Camera slowly pans right revealing mountain peaks,
gentle ripples move across water surface,
morning mist drifting subtly, serene atmosphere
```

### Exemple 3: Action Urbaine (I2V)

**Image de départ**: Rue de ville avec piétons
**Prompt**:
```
People walk forward quickly through crosswalk,
cars pass by in background, camera tracking smoothly alongside,
dynamic urban energy, maintaining vibrant city atmosphere
```

### Exemple 4: Transition Narrative (I2V)

**Image de départ**: Personne ouvrant une porte
**Prompt**:
```
Person pushes door open and steps through into bright room,
camera follows entering smoothly,
Cut to interior view revealing modern office space,
colleagues working in background
```

### Exemple 5: Moment Contemplatif (I2V)

**Image de départ**: Vieil homme assis sur banc
**Prompt**:
```
Elderly man with white beard looks down at book slowly,
pages turning gently in breeze, camera pushes in subtly,
peaceful park ambiance, warm afternoon light
```

---

## Paramètres Techniques Recommandés

### Configuration API Seedance 1.0 Pro

```json
{
  "duration": 5,                    // secondes
  "fps": 24,                        // frames par seconde
  "resolution": "1080p",            // ou "720p" pour Lite
  "aspect_ratio": "16:9",           // ajuster selon besoin
  "seed": 42,                       // même seed ou +1-10 pour continuité
  "cfg_scale": 7.5,                 // guidance (7-9 recommandé)
  "motion_bucket_id": 127,          // intensité mouvement (optionnel)
  "image": "base64_encoded_image"   // pour I2V
}
```

### Ajustements entre Scènes

**Pour cohérence maximale:**
- `seed`: Identique ou +1
- `cfg_scale`: Constant
- `resolution`: Constant
- `fps`: Constant (24)
- `aspect_ratio`: Constant

**Pour variations contrôlées:**
- `seed`: +5 à +10
- `motion_bucket_id`: Ajuster pour intensité mouvement différente

---

## Workflow Complet pour votre SaaS

### Étape 1: Réception et Analyse

**Input utilisateur**: Prompt global décrivant la vidéo souhaitée

**Traitement**:
```python
# Pseudo-code
user_request = "Create a video showing a chef preparing a meal..."

# Meta-prompt analyse
scenes = analyze_and_split_into_scenes(user_request)
global_style = extract_visual_style(user_request)
key_subjects = extract_main_subjects(user_request)
```

### Étape 2: Génération des Prompts de Scène

**Pour chaque scène identifiée:**
```python
for scene_num in range(len(scenes)):
    if scene_num == 0:
        # Première scène - T2V ou I2V si image fournie
        prompt = generate_initial_scene_prompt(
            scene_description=scenes[scene_num],
            style=global_style,
            subjects=key_subjects
        )
    else:
        # Scènes suivantes - I2V depuis frame précédente
        prompt = generate_continuation_prompt(
            previous_scene=scenes[scene_num - 1],
            current_scene=scenes[scene_num],
            style=global_style,
            subjects=key_subjects,
            maintain_consistency=True
        )
```

### Étape 3: Génération Vidéo Séquentielle

```python
videos = []
last_frame = None

for scene_num, prompt in enumerate(scene_prompts):
    # Configuration
    params = {
        "prompt": prompt,
        "duration": 5,
        "fps": 24,
        "resolution": "1080p",
        "seed": base_seed + scene_num,  # +1 par scène
        "cfg_scale": 7.5
    }

    # Mode I2V si pas première scène
    if scene_num > 0 and last_frame:
        params["image"] = last_frame
        params["mode"] = "i2v"
    else:
        params["mode"] = "t2v"

    # Génération
    video = generate_video(params)
    videos.append(video)

    # Extraction dernière frame
    last_frame = extract_last_frame(video)

    # Validation cohérence (optionnel)
    if scene_num > 0:
        consistency_score = check_consistency(
            videos[scene_num - 1],
            video
        )
        if consistency_score < threshold:
            # Régénération avec ajustements
            video = regenerate_with_adjustments(params)
```

### Étape 4: Post-Processing et Assembly

```python
# Assembler toutes les scènes
final_video = concatenate_videos(videos)

# Color grading pour uniformité (optionnel)
final_video = apply_color_grading(final_video, global_style)

# Export
export_video(final_video, output_path)
```

---

## Checklist de Qualité par Scène

Avant de générer chaque scène:

**Prompt:**
- [ ] Simple et direct (pas de sur-complication)
- [ ] Sujet clairement identifié
- [ ] Intensité de mouvement spécifiée (slowly, quickly, etc.)
- [ ] Mouvement caméra précisé si souhaité
- [ ] Pas de contradiction avec image source (I2V)
- [ ] Style visuel mentionné pour cohérence
- [ ] Caractéristiques distinctives du sujet incluses

**Paramètres:**
- [ ] Durée: 5 secondes
- [ ] FPS: 24
- [ ] Résolution: 1080p (Pro) ou 720p (Lite)
- [ ] Seed: Défini pour cohérence
- [ ] CFG Scale: 7-9
- [ ] Mode caméra: "not fixed" si mouvement caméra mentionné

**Continuité (si scène > 1):**
- [ ] Image source = dernière frame de scène précédente
- [ ] Référence au sujet de la scène précédente
- [ ] Style visuel cohérent
- [ ] Seed proche ou identique à scène précédente
- [ ] Tous paramètres constants (sauf seed)

---

## Comparaison: Quand Utiliser T2V vs I2V

### Text-to-Video (T2V)

**Utiliser pour:**
- Première scène d'une séquence
- Création de scènes complètement nouvelles
- Quand aucune image de référence n'est disponible

**Avantages:**
- Liberté créative totale
- Pas besoin d'image source

**Inconvénients:**
- Moins de contrôle sur composition exacte
- Peut nécessiter plusieurs générations pour obtenir résultat souhaité

### Image-to-Video (I2V)

**Utiliser pour:**
- Toutes les scènes après la première (workflow continuité)
- Quand composition précise est requise
- Animation d'images existantes

**Avantages:**
- Contrôle précis de la composition
- Garantie de continuité visuelle
- Résultats plus prévisibles

**Inconvénients:**
- Nécessite image source de qualité
- Limité par le contenu de l'image

**Recommandation pour votre SaaS:**
**Scène 1**: T2V (ou I2V si utilisateur fournit image)
**Scènes 2+**: I2V (depuis frame finale précédente)

---

## Résolution de Problèmes Courants

### Problème: Perte de cohérence du sujet entre scènes

**Diagnostic:**
- Sujet change d'apparence
- Vêtements différents
- Caractéristiques modifiées

**Solutions:**
1. Répéter caractéristiques distinctives dans chaque prompt
2. Utiliser le même seed ou seeds très proches
3. Simplifier le prompt - trop de détails peut causer confusion
4. S'assurer que l'image source (dernière frame) montre clairement le sujet

### Problème: Mouvements trop faibles ou inexistants

**Diagnostic:**
- Vidéo semble statique
- Mouvement barely perceptible

**Solutions:**
1. Ajouter modificateurs d'intensité: "quickly", "rapidly", "dramatically"
2. Exagérer le mouvement: "walks" → "runs frantically"
3. Vérifier paramètre `motion_bucket_id` (augmenter si disponible)
4. Combiner mouvement sujet + mouvement caméra

### Problème: Mouvements trop intenses ou chaotiques

**Diagnostic:**
- Mouvement excessif
- Perte de mise au point
- Vidéo instable

**Solutions:**
1. Ajouter "slowly", "gently", "subtly"
2. Simplifier le prompt - retirer actions multiples
3. Éviter combinaisons complexes de mouvements
4. Considérer "fixed camera" si mouvement caméra non essentiel

### Problème: Transitions abruptes entre scènes

**Diagnostic:**
- Saut visuel entre scènes
- Changement brusque de style ou éclairage

**Solutions:**
1. Vérifier que dernière frame de scène N est bien utilisée pour scène N+1
2. Maintenir descriptions d'éclairage cohérentes
3. Utiliser même seed ou seeds proches (+1 à +3)
4. Ajouter "smooth transition" au prompt si applicable
5. Vérifier cohérence de style visuel entre prompts

### Problème: Collapse / Résultats incohérents

**Diagnostic:**
- Artefacts visuels
- Incohérence avec prompt
- Qualité dégradée

**Solutions:**
1. Régénérer 2-3 fois et sélectionner meilleur résultat
2. Vérifier absence de contradiction entre prompt et image (I2V)
3. Simplifier le prompt
4. Changer légèrement le seed
5. Vérifier paramètre caméra si mouvement mentionné

### Problème: Style visuel change entre scènes

**Diagnostic:**
- Colorimétrie différente
- Niveau de réalisme varie
- Grain/texture change

**Solutions:**
1. Répéter description de style dans chaque prompt: "maintaining photorealistic style", "keeping cinematic look"
2. Utiliser même seed pour toutes scènes
3. Appliquer color grading en post-processing si nécessaire
4. Standardiser les prompts de style à travers toutes scènes

---

## Glossaire de Termes Utiles

### Intensité de Mouvement
- **Subtly** - Subtilement
- **Gently** - Doucement
- **Slowly** - Lentement
- **Steadily** - Régulièrement
- **Quickly** - Rapidement
- **Rapidly** - Vite
- **Frantically** - Frénétiquement
- **Violently** - Violemment
- **Dramatically** - Dramatiquement

### Mouvements de Caméra
- **Pan** - Panoramique horizontal
- **Tilt** - Panoramique vertical
- **Zoom in/out** - Zoom avant/arrière
- **Dolly/Track** - Travelling
- **Orbit/Surround** - Rotation autour
- **Aerial** - Vue aérienne
- **Follow** - Suivi
- **Handheld** - Caméra portée
- **Push in** - Avancer vers
- **Pull back** - Reculer de

### Types de Plans
- **Close-up** - Gros plan
- **Wide shot** - Plan large
- **Medium shot** - Plan moyen
- **Extreme close-up** - Très gros plan
- **Over-the-shoulder** - Par-dessus l'épaule

### Actions Courantes
- **Walk/Run** - Marcher/Courir
- **Turn** - Tourner
- **Look** - Regarder
- **Reach** - Atteindre
- **Gesture** - Gesticuler
- **Approach** - S'approcher
- **Move away** - S'éloigner
- **Interact** - Interagir

---

## Exemples de Meta-Prompts

### Meta-Prompt pour Analyse Narrative

```
Analysez la demande vidéo suivante et générez des prompts Seedance 1.0
optimisés pour génération scène par scène en mode I2V:

Demande utilisateur: {user_request}

Pour chaque scène:
1. Identifiez le sujet principal avec caractéristiques distinctives
2. Décrivez l'action/mouvement avec modificateur d'intensité approprié
3. Spécifiez le mouvement de caméra si pertinent
4. Maintenez cohérence de style: {extracted_style}
5. Format simple et direct (Seedance préfère simplicité)
6. Assurez continuité avec scène précédente

Générez {number_of_scenes} prompts I2V de 5 secondes chacun.
Style global: {global_style}
Durée totale visée: {total_duration} secondes
```

### Meta-Prompt pour Cohérence de Personnage

```
Créez une séquence vidéo mettant en scène: {character_description}

Contraintes de cohérence:
- Caractéristiques fixes: {fixed_features}
- Vêtements: {clothing}
- Style visuel: {visual_style}
- Éclairage: {lighting_conditions}

Pour chaque scène:
1. Répétez les caractéristiques fixes du personnage
2. Décrivez UNIQUEMENT le nouveau mouvement/action
3. Ne re-décrivez PAS l'environnement si inchangé (mode I2V)
4. Intensité de mouvement: {movement_intensity}
5. Seeds séquentiels: {base_seed}, {base_seed+1}, {base_seed+2}...

Générez prompts I2V en maintenant absolue cohérence du personnage.
```

---

## Conseils Finaux pour votre SaaS

### 1. Interface Utilisateur

**Permettre à l'utilisateur de:**
- Prévisualiser la dernière frame avant génération de scène suivante
- Ajuster manuellement les prompts générés si souhaité
- Choisir des presets de style (cinématique, documentaire, artistique, etc.)
- Définir l'intensité de mouvement globale (subtile, modérée, dynamique)

### 2. Système de Validation

**Implémenter des vérifications automatiques:**
- Cohérence de style entre prompts successifs
- Présence de modificateurs d'intensité de mouvement
- Absence de contradictions avec images source (I2V)
- Longueur de prompt appropriée (ni trop court, ni trop long)

### 3. Bibliothèque de Templates

**Créer des templates réutilisables pour:**
- Différents types de scènes (action, dialogue, transition, contemplative)
- Différents mouvements de caméra standardisés
- Différents styles visuels (photorealistic, animated, artistic, etc.)
- Différentes intensités de mouvement

### 4. Gestion des Seeds

**Stratégies de seed:**
- **Mode cohérence maximale**: Même seed toutes scènes
- **Mode cohérence équilibrée**: Seed +1 par scène (recommandé)
- **Mode variation contrôlée**: Seed +5 à +10 par scène
- **Permettre override manuel** pour scènes spécifiques

### 5. Post-Processing Automatique

**Optimisations suggérées:**
- Color grading pour uniformiser les scènes
- Détection et correction de transitions abruptes
- Lissage audio si génération de son ajoutée ultérieurement

### 6. Système de Retry Intelligent

**En cas de collapse:**
1. Première tentative: Seed +1000
2. Deuxième tentative: Simplification automatique du prompt
3. Troisième tentative: Seed aléatoire + CFG scale ajusté
4. Si échec: Alert utilisateur avec options manuelles

### 7. Analytics et Apprentissage

**Logger pour amélioration continue:**
- Prompts les plus performants
- Combinaisons de paramètres optimales
- Taux de réussite par type de scène
- Préférences utilisateurs (seeds, styles, etc.)

### 8. Mode Preview Rapide

**Offrir option preview:**
- Génération en 720p pour tests rapides (Seedance Lite)
- Validation de continuité avant génération finale 1080p
- Économie de temps et ressources

---

## Différences Clés avec WAN 2.2

### Quand Choisir Seedance 1.0

**Avantages:**
- ✅ Plus rapide (41.4s pour 5s en 1080p)
- ✅ Excellent en I2V (force pour votre workflow)
- ✅ Meilleure cohérence de frames
- ✅ Multi-shot natif avec transitions
- ✅ Prompts plus simples et naturels

**Limitations:**
- ❌ Pas de support pour prompts négatifs
- ❌ Durée max 10 secondes vs 15s pour WAN 2.2
- ❌ Moins de contrôle granulaire sur détails

### Quand Choisir WAN 2.2

**Avantages:**
- ✅ Support prompts négatifs
- ✅ Contrôle très fin avec prompts longs (80-120 mots)
- ✅ Architecture MoE pour qualité cinématique maximale
- ✅ Meilleur pour mouvements de caméra complexes

**Limitations:**
- ❌ Plus lent à générer
- ❌ Prompts plus complexes requis
- ❌ Peut être "trop" créatif si sous-spécifié

**Recommandation pour votre SaaS:**
Offrir les **deux modèles** comme options, avec Seedance 1.0 comme **défaut recommandé** pour le workflow I2V scène par scène.

---

## Conclusion

Seedance 1.0 est exceptionnellement bien adapté pour votre cas d'usage de génération vidéo scène par scène grâce à:

1. **Rapidité** de génération
2. **Excellence en I2V** pour continuité
3. **Cohérence de frames** best-in-class
4. **Simplicité** de prompting
5. **Multi-shot** natif

**Formule de succès:**
```
Prompts simples + I2V mode + Seeds cohérents + Intensité de mouvement claire
= Vidéos cohérentes et fluides scène par scène
```

---

**Version du document**: 1.0
**Date**: Octobre 2025
**Modèle**: Seedance 1.0 (ByteDance)
**Recommandation**: Seedance 1.0 Pro pour production, Lite pour preview
