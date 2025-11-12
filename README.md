# Savta OTP Demo

Projet Vite + React + Tailwind avec onglets et rubrique Compte (connexion mock) + vérification SMS (OTP mock).

## Lancer en local

```bash
npm i
npm run dev
```

Ouvre l'URL affichée (généralement http://localhost:5173).

## Remarques

- Les boutons Apple/Google/Facebook utilisent un **mock**. Remplace `simulateOAuth()` par de vrais SDK si besoin.
- Le flux **OTP SMS** est simulé (aucun SMS réel). Le code est généré côté client.
- Tailwind est déjà configuré.
