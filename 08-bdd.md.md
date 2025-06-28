## Types supportés
- **YAML** (par défaut, simple, local)
- **SQLite** (fichier local, plus robuste)
- **MySQL** (serveur distant, multi-serveur)

## Configuration
Dans `config.yml` :
```yml
database:
  type: YAML # ou SQLITE ou MYSQL
  host: localhost
  port: 3306
  name: superauth
  user: root
  password: ''
```

## Migration
- Utilisez `/sauth migrate <type>` pour migrer d'un type à l'autre
- Sauvegardez vos données avant toute migration

---

➡️ Consultez la page [Dépannage & FAQ](09-faq.md) pour l'aide et les solutions. 