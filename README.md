📌 Résumé (FR)

Nom : log-service
But : centraliser, stocker et rechercher les événements et logs produits par plusieurs applications. Le service est conçu comme un vrai microservice — indépendant, réutilisable et déployable pour différents projets (Django, Flask, Node.js, etc.).
Statut : Conception initiale / WIP

Objectifs principaux

Recevoir des logs via une API (batch ou single).

Valider et normaliser les entrées.

Stocker de manière efficace (court terme + long terme).

Filtrer et rechercher (par application, niveau, période, trace id, tags).

Gérer la rétention et l'archivage.

Exposer des métriques et des endpoints pour l'observabilité.

Public cible / Cas d'usage

Backend e-commerce (Django) envoyant événements métiers.

Microservices distribués souhaitant centraliser les logs.

Applications mobiles/web envoyant erreurs et traces.

📌 Summary (EN)

Name: log-service
Goal: centralize, store and query events/logs produced by multiple applications. Designed as a standalone microservice — reusable and deployable across different projects.
Status: Initial design / WIP

Main goals

Receive logs through an API (single or batch).

Validate and normalize input.

Store efficiently (short-term + long-term).

Filter and search (by app, level, time range, trace id, tags).

Manage retention and archiving.

Expose metrics and observability endpoints.