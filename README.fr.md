<p align="center">
  <img src="assets/logo.png" alt="Fezola" width="96" height="96">
</p>

<h1 align="center">Fezola : serveur MCP IMAP pour Orange, Free, SFR, OVH et vos autres adresses mail</h1>

<p align="center">
  <b>Toutes vos adresses mail dans Claude, ChatGPT, Grok et Le Chat. Gratuit, sans carte bancaire.</b>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <b>Français</b>
</p>

<p align="center">
  <a href="https://fezola.com/fr?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr"><b>Commencer gratuitement</b></a> ·
  <a href="https://fezola.com/fr/guides/imap-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr">Guide</a> ·
  <a href="https://fezola.com/fr/blog/email-imap-settings-by-country?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr">Réglages IMAP par pays</a>
</p>

Fezola est un serveur MCP hébergé. Vous connectez vos adresses une fois, puis vous n'ajoutez que Fezola à votre assistant IA. Il cherche alors dans toutes vos adresses à la fois, lit vos mails et prépare les réponses en brouillon. Chaque résultat indique de quel compte il vient. Rien à installer sur votre ordinateur.

![Un assistant IA montre les messages qui attendent une réponse, chacun avec son compte](assets/demo-what-needs-reply.gif)

## En trois étapes

1. [Créez un compte](https://fezola.com/fr?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr), puis ajoutez votre adresse et son mot de passe dans « Sources ». Fezola cherche les serveurs tout seul.
2. Ajoutez Fezola à votre assistant :
   - **Claude** : [ouvrez ce formulaire](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fezola&connectorUrl=https%3A%2F%2Fapi.fezola.com%2Fmcp), ou allez dans « Plugins » (anciennement « Personnaliser »), « Ajouter », puis « Ajouter un connecteur personnalisé » : nom `Fezola`, adresse `https://api.fezola.com/mcp`.
   - **ChatGPT** : installez le [plugin Fezola](https://chatgpt.com/plugins/plugin_asdk_app_6af19a1f74e081918140622fb847490c?utm_source=github&utm_medium=readme&utm_campaign=chatgpt-plugin), connectez-vous à Fezola, puis tapez `@Fezola` dans la conversation.
   - **Claude Code** : `claude mcp add --transport http fezola https://api.fezola.com/mcp`
   - **Autres assistants compatibles MCP et OAuth** : utilisez la même adresse.
3. Demandez : « Quels mails attendent une réponse aujourd'hui ? »

## Serveurs IMAP et SMTP

Réception (IMAP) toujours sur le port 993, en SSL/TLS. Le port 465 utilise SSL/TLS, le port 587 STARTTLS.

| Fournisseur | IMAP | SMTP, port | Mot de passe |
|---|---|---|---|
| [Orange](https://fezola.com/fr/blog/orange-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.orange.fr` | `smtp.orange.fr`, 465 | mot de passe dédié ; vérifier l'accès IMAP |
| [Free](https://fezola.com/fr/blog/free-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.free.fr` | `smtp.free.fr`, 587 ou 465 | mot de passe de ce compte mail |
| [SFR](https://fezola.com/fr/blog/sfr-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.sfr.fr` | `smtp.sfr.fr`, 465 | mot de passe du compte SFR Mail |
| [Bbox (Bouygues Telecom)](https://fezola.com/fr/blog/bbox-bouygues-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.bbox.fr` | `smtp.bbox.fr`, 465 | celui de l'espace client (adresse principale) |
| [laposte.net](https://fezola.com/fr/blog/laposte-net-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.laposte.net` | `smtp.laposte.net`, 465 | mot de passe de la messagerie |
| [OVHcloud MX Plan](https://fezola.com/fr/blog/ovh-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `ssl0.ovh.net` | `ssl0.ovh.net`, 465 | mot de passe de l'adresse |
| [Gandi](https://fezola.com/fr/blog/gandi-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `mail.gandi.net` | `mail.gandi.net`, 465 | mot de passe de l'adresse |
| [IONOS (France)](https://fezola.com/fr/blog/ionos-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `imap.ionos.fr` | `smtp.ionos.fr`, 465 | mot de passe de l'adresse |
| [Infomaniak](https://fezola.com/fr/blog/infomaniak-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr) | `mail.infomaniak.com` | `mail.infomaniak.com`, 587 ou 465 | mot de passe d'appareil |

Votre fournisseur n'y est pas ? [Plus de 75 fournisseurs, par pays](https://fezola.com/fr/blog/email-imap-settings-by-country?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr).

## Si ça ne marche pas

- [Mot de passe IMAP refusé alors qu'il est bon](https://fezola.com/fr/blog/imap-authentication-failed-correct-password?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr)
- [Vous recevez vos mails mais ils ne partent pas](https://fezola.com/fr/blog/emails-not-sending-smtp?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr)
- [Qu'est-ce qu'un mot de passe d'application ?](https://fezola.com/fr/guides/what-is-an-app-password?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr)
- [Comparatif des serveurs MCP e-mail](https://fezola.com/fr/blog/best-email-mcp-servers?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr)

## Sécurité

- Fezola crée des brouillons par défaut. L'envoi direct de mails ne marche que si vous l'autorisez pour une adresse.
- Les mails sont lus en direct, sans copie de votre messagerie. La Mémoire peut garder des informations utiles tirées de ce qui est lu : vous pouvez couper cet ajout automatique.
- Les mots de passe sont chiffrés avant d'être enregistrés. Votre assistant ne les voit jamais.

Au-delà du mail : [tous les connecteurs](https://fezola.com/fr/connectors?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-fr). Outils, autorisations et formules en détail : [README en anglais](README.md). Aide : [support@fezola.com](mailto:support@fezola.com).
