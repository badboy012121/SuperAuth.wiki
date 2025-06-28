SuperAuth permet de configurer des actions à chaque étape (avant/après login, register, etc.).

## Types d'actions
- `chat` : envoie un message (clé de langue)
- `title` : affiche un titre/sous-titre (clé de langue)
- `tp_spawn` : téléporte au spawn
- `tp_last_location` : téléporte à la dernière position
- `command` : exécute une commande serveur

## Exemple (dans config.yml)
```yml
actions:
  after_register:
    - type: title
      title_key: register.title
      subtitle_key: register.subtitle
    - type: chat
      message_key: register.success
    - type: tp_spawn
```

## Utilisation des clés de langue
- Utilisez les clés définies dans les fichiers de langue pour tous les messages/titres.

---

➡️ Voir la page [Gestion des utilisateurs](07-utilisateurs.md) pour la gestion avancée. 