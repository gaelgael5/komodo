# Agents IA — serveur MCP pour Komodo

Déploiement de [`MP-Tool/komodo-mcp-server`](https://github.com/MP-Tool/komodo-mcp-server)
(v1.x) : un serveur [MCP](https://modelcontextprotocol.io) HTTP persistant qui
expose l'API Komodo aux assistants IA (Claude Code, Claude Desktop, VS Code…).

## Modèle de sécurité (3 couches)

1. **Permissions Komodo** (garde-fou principal) : l'auth MCP est activée —
   chaque client se connecte avec un **compte Komodo** et chaque appel d'outil
   est vérifié par Komodo avec les permissions de ce compte. Un agent avec le
   compte `svc-agents` ne peut rien faire de plus que `svc-agents`.
2. **Surface d'outils réduite** : les outils de niveau `komodo:admin`
   (create/update/delete/prune), le terminal distant (`komodo_exec`) et la
   gestion des clés d'API sont retirés de la liste des outils, côté serveur
   (`MCP_TOOLS_EXCLUDED_*` dans `mcp.env`). Il ne reste que
   `komodo:read` (list/info/logs/stats) et `komodo:operate`
   (deploy/start/stop/restart).
3. **Confirmations destructives** : détruire une stack ou un déploiement, et
   lancer une procédure, une action ou un Resource Sync demandent une
   confirmation humaine dans le client MCP (`MCP_CONFIRM_DESTRUCTIVE=true`).
   Si le client ne sait pas demander, l'action est refusée
   (`MCP_CONFIRM_FALLBACK=deny`) : la lancer alors dans l'UI Komodo.

S'y ajoute la redaction automatique des secrets dans toutes les sorties
d'outils (activée par défaut en amont).

## 1. Créer le compte Komodo dédié aux agents

Dans l'UI Komodo :

1. **Settings → Users → New User** : créer un *service user* `svc-agents`
   (pas de rôle admin). Activer le compte (`Enabled`).
2. Lui donner des droits **minimaux et ciblés**, de préférence via un
   *User Group* versionné dans [`../syncs/users.toml`](../syncs/users.toml)
   (modèle commenté) : `Read` sur les Servers, `Execute` sur les seules
   Stacks/Deployments que les agents doivent pouvoir manœuvrer.
   `Execute` permet d'agir (deploy/start/stop) **sans** modifier la config.
3. Ne jamais donner : rôle admin, `Write`, ni de permissions sur les
   ressources sensibles (Resource Syncs, Builders…).

   `Read` ne suffit pas pour lire les journaux : ajouter `Logs` dans la
   colonne **Specific** des Servers et Stacks concernés. Laisser **Action** et
   **Procedure** à `None` : une Action s'exécute avec des droits
   d'administrateur, quel que soit le compte qui la lance.
4. Pour un client qui se connecte par clé d'API : page de l'utilisateur →
   **API Keys** → créer une clé avec une date d'expiration. Garder la clé et le
   secret dans un gestionnaire de mots de passe : le secret n'est affiché
   qu'une fois.

## 2. Déployer le serveur MCP

Le serveur est la stack `komodo-mcp`, déclarée dans
[`../syncs/stacks.toml`](../syncs/stacks.toml) : Komodo clone ce dépôt sur
l'hôte, écrit `mcp/mcp.env` et lance `mcp/compose.yaml`.

1. **Settings → Variables** : créer les quatre variables, qui restent ainsi hors
   de ce dépôt public :
   - `KOMODO_MCP_KOMODO_URL` : URL du Core vue depuis le conteneur MCP
     (ex. `http://192.168.1.10:9120`) ;
   - `KOMODO_MCP_BASE_URL` : URL publique du serveur MCP ;
   - `KOMODO_MCP_TRUST_PROXY` : IP du reverse proxy ;
   - `KOMODO_MCP_ALLOWED_HOSTS` : hôtes acceptés dans l'en-tête `Host`.
2. Exécuter le Resource Sync, après relecture des changements proposés
   (voir [`../syncs/README.md`](../syncs/README.md)).
3. Ouvrir la stack `komodo-mcp` et cliquer sur **Deploy**.

Secours, si Komodo est indisponible (sur l'hôte) :

```bash
./dev-deploy.sh mcp          # questions : URL du Core, port
scripts/deploy-mcp.sh
```

L'endpoint MCP est alors : `http://<ip-de-l-hote>:8000/mcp`
(healthcheck : `http://<ip>:8000/ready`).

## 3. Connecter un client

### Claude (claude.ai) : clé d'API, sans page de login

La connexion ne dure pas une heure mais jusqu'à l'expiration de la clé, et elle
survit aux redémarrages du serveur (`MCP_AUTH_API_KEY_BEARER=true`, version
1.5.2 ou plus).

Ajouter un connecteur personnalisé :

- **URL** : `https://<url-publique>/mcp` (HTTPS obligatoire : la clé voyage à
  chaque requête) ;
- **Méthode de connexion** : *Clé API* ;
- **Envoyer en tant que** : `Authorization: Bearer` ;
- **Clé API** : la clé et le secret, séparés par deux-points et sans espace :
  `K_xxxx_K:S_xxxx_S`.

L'avertissement « Ce serveur utilise OAuth » est normal : la page de login
reste disponible pour les autres clients. Pour changer de clé, supprimer le
connecteur et le recréer.

### Claude Code

```bash
claude mcp add --transport http komodo http://<ip-de-l-hote>:8000/mcp
```

Puis `/mcp` dans Claude Code → `komodo` → *Authenticate* : une page de
connexion s'ouvre, s'identifier avec `svc-agents` (ou son propre compte —
chacun garde ses propres permissions).

### Autres clients

Claude Desktop, VS Code / GitHub Copilot : exemples prêts à l'emploi dans
[`examples/` du dépôt amont](https://github.com/MP-Tool/komodo-mcp-server/tree/main/examples).

### Alternative stdio (sans serveur déployé)

Un client local peut lancer le serveur en stdio avec une clé d'API de
`svc-agents` (profil de l'utilisateur → API Keys) :

```json
{
  "mcpServers": {
    "komodo": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-e", "MCP_TRANSPORT=stdio",
               "-e", "KOMODO_URL", "-e", "KOMODO_API_KEY", "-e", "KOMODO_API_SECRET",
               "ghcr.io/gaelgael5/komodo-mcp-server:1.5.3"],
      "env": {
        "KOMODO_URL": "http://<ip-du-core>:9120",
        "KOMODO_API_KEY": "<clé>",
        "KOMODO_API_SECRET": "<secret>"
      }
    }
  }
}
```

⚠️ En stdio, les exclusions d'outils de `mcp.env` ne s'appliquent pas
(c'est le client qui lance le serveur) : les permissions du compte
`svc-agents` restent alors le seul garde-fou — raison de plus pour les
garder minimales.

## Mise à jour

Automatique : la stack suit le tag `1`, et le workflow de release de
[`gaelgael5/komodo-mcp-server`](https://github.com/gaelgael5/komodo-mcp-server)
la redéploie après chaque nouvelle image, par le webhook de la stack. Le
secret du webhook se règle dans l'UI et dans les secrets GitHub, jamais ici.

Si la version ne change pas après une release, vérifier dans la stack :
**Webhook Force Deploy** activé, et `KOMODO_MCP_IMAGE_TAG = 1` dans
l'Environment. Ces réglages viennent de `syncs/stacks.toml`, mais ne
s'appliquent qu'après exécution du Resource Sync ou saisie dans l'UI.

Pour revenir en arrière : mettre une version exacte (ex. `1.5.2`) dans
`KOMODO_MCP_IMAGE_TAG`, puis **Deploy** sur la stack. `scripts/update.sh` ne
touche pas au serveur MCP.

## Révocation

- Couper tous les agents : désactiver le compte `svc-agents` dans l'UI
  (ou **Stop** sur la stack `komodo-mcp`).
- Révoquer un seul agent connecté par clé (connecteur ou stdio) : supprimer sa
  clé d'API dans Komodo.
