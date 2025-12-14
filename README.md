# LogiAI

## Présentation
LogiAI est un agent IA autonome local conçu pour automatiser des tâches complexes sur des systèmes Windows.

Le projet explore une approche *local-first* de l’automatisation par IA, avec un fort accent mis sur le contrôle de l’exécution, la traçabilité et la fiabilité, plutôt que sur des orchestrations cloud opaques.

LogiAI a connu plusieurs itérations internes (V1 → V3), incluant une refonte majeure de l’architecture et un changement d’approche sur la logique d’exécution.

## Problématique adressée
La majorité des outils d’automatisation basés sur l’IA :
- reposent fortement sur le cloud,
- offrent peu de visibilité sur ce qui est réellement exécuté,
- rendent le debug et la maîtrise du système difficiles.

LogiAI a été conçu pour expérimenter une **autonomie contrôlée en local**, où chaque action est explicite, loggée et reproductible.

## Concepts clés
- Exécution locale sous Windows
- Boucle Planner → Executor → Feedback
- Mémoire structurée (JSON)
- Exécution déterministe des tâches
- Logs complets et traçabilité des erreurs
- Raisonnement assisté par LLM (via API)

## Architecture (haut niveau)
- Core Engine  
- Task Planner  
- Execution Layer  
- Memory Manager  
- Logging & Monitoring  
- Couche Sécurité / Isolation  

L’architecture a été pensée pour permettre un durcissement progressif, du sandboxing et un futur packaging.

## Orientation produit (SuperLogi Pro)
Au cours du développement, LogiAI a évolué vers une vision plus orientée produit, désignée en interne sous le nom **SuperLogi Pro**.

Cette orientation visait notamment :
- une meilleure utilisabilité pour des utilisateurs non techniques,
- l’ajout de garde-fous d’exécution,
- des contrôles administrateurs,
- un packaging sous forme d’exécutable Windows.

SuperLogi Pro ne constitue pas un projet distinct, mais une **couche produit au-dessus de LogiAI**.

## État actuel du projet
- Version interne : v3
- Avancement estimé : ~60 %
- Statut : **développement en pause**

### Implémenté
- Architecture cœur
- Moteur d’exécution
- Gestion de la mémoire
- Logging et monitoring
- Intégration LLM locale / API

### Partiellement implémenté
- Sécurisation de l’exécution
- Isolation / sandboxing
- Simplification UX

### Prévu (non démarré)
- Packaging en exécutable autonome
- Documentation utilisateur
- Logique de licence et distribution

Le développement est actuellement mis en pause afin de prioriser d’autres projets actifs.
Ce dépôt sert de documentation technique et de trace du travail effectué.

## Cas d’usage explorés
- Automatisation locale de tâches
- Traitement de données
- Productivité développeur
- Scénarios RPA contrôlés

## Notes
⚠️ Le code source n’est volontairement pas public.  
Ce dépôt documente l’architecture, les concepts et l’état d’avancement du projet.
