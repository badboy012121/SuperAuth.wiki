## Fichier `config.yml`

### Langue
- `language: fr` (ou en, es, de, it, pt, ru, zh, ja, ko)

### Sécurité
- `min_password_length`: longueur minimale du mot de passe
- `min_password_strength`: niveau de complexité requis
- `login_timeout`: délai pour se connecter
- `max_login_attempts`: tentatives autorisées
- `hash_algorithm`: algorithme de hachage (SHA256 recommandé)

### Actions
- Système d'actions avant/après chaque étape (voir page dédiée)

### Base de données
- `type`: YAML, SQLITE ou MYSQL
- Paramètres de connexion pour MySQL

---

➡️ Consultez la page [Gestion des langues](04-langues.md) pour personnaliser les messages. 