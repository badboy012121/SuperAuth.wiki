## Commandes principales pour les joueurs

| Commande                        | Description                                 |
|---------------------------------|---------------------------------------------|
| `/register <mdp> <confirmation>`| S'inscrire avec un mot de passe              |
| `/login <mdp>`                  | Se connecter                                |
| `/changepassword <ancien> <nouveau> <confirmation>` | Changer son mot de passe      |

## Commandes administrateur

| Commande                        | Description                                 |
|---------------------------------|---------------------------------------------|
| `/sauth reload`                 | Recharger la configuration et les langues    |
| `/sauth setspawn`               | Définir le spawn SuperAuth                  |
| `/sauth migrate <type>`         | Migrer la base de données                   |
| `/sauth unregister <joueur>`    | Supprimer un compte                         |

## Permissions

- `superauth.admin` : accès aux commandes admin

---

➡️ Consultez la page [Actions configurables](06-actions.md) pour personnaliser les actions du plugin. 