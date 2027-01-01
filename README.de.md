<p align="center">
  <img src="assets/logo.png" alt="Fezola" width="96" height="96">
</p>

<h1 align="center">Fezola: IMAP-MCP-Server für GMX, WEB.DE, T-Online und weitere Postfächer</h1>

<p align="center">
  <b>Alle Ihre Postfächer in Claude, ChatGPT, Grok und Le Chat. Kostenlos, ohne Kreditkarte.</b>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Deutsch</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://fezola.com/de?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de"><b>Kostenlos starten</b></a> ·
  <a href="https://fezola.com/de/guides/imap-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de">Anleitung</a> ·
  <a href="https://fezola.com/de/blog/email-imap-settings-by-country?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de">IMAP-Einstellungen nach Land</a>
</p>

Fezola ist ein gehosteter MCP-Server. Sie verbinden Ihre Postfächer einmal und fügen Ihrem KI-Assistenten nur Fezola hinzu. Danach sucht er in allen Postfächern zugleich, liest E-Mails und legt Antworten als Entwurf ab. Jedes Ergebnis nennt sein Konto. Auf Ihrem Computer müssen Sie nichts installieren.

![Ein KI-Assistent zeigt, welche Nachrichten eine Antwort brauchen, jede mit ihrem Konto](assets/demo-what-needs-reply.gif)

## In drei Schritten

1. [Konto erstellen](https://fezola.com/de?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de), dann unter „Quellen“ das Postfach mit Adresse und Passwort hinzufügen. Fezola sucht die Server selbst.
2. Fezola zum Assistenten hinzufügen:
   - **Claude**: [dieses Formular öffnen](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fezola&connectorUrl=https%3A%2F%2Fapi.fezola.com%2Fmcp) oder unter „Plugins“ (früher „Anpassen“) auf „Hinzufügen“, dann „Benutzerdefinierten Connector hinzufügen“ klicken: Name `Fezola`, Adresse `https://api.fezola.com/mcp`.
   - **ChatGPT**: das [Fezola-Plugin](https://chatgpt.com/plugins/plugin_asdk_app_6af19a1f74e081918140622fb847490c?utm_source=github&utm_medium=readme&utm_campaign=chatgpt-plugin) installieren, bei Fezola anmelden und `@Fezola` in den Chat schreiben.
   - **Claude Code**: `claude mcp add --transport http fezola https://api.fezola.com/mcp`
   - **Andere Assistenten mit MCP und OAuth**: dieselbe Adresse verwenden.
3. Fragen stellen: „Welche E-Mails brauchen heute eine Antwort?“

## IMAP- und SMTP-Server

Posteingang (IMAP) immer über Port 993 mit SSL/TLS. Port 465 nutzt SSL/TLS, Port 587 STARTTLS.

| Anbieter | IMAP | SMTP, Port | Passwort |
|---|---|---|---|
| [GMX](https://fezola.com/de/blog/gmx-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.gmx.net` | `mail.gmx.net`, 465 | App-Passwort; POP3/IMAP zuerst erlauben |
| [WEB.DE](https://fezola.com/de/blog/web-de-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.web.de` | `smtp.web.de`, 465 | App-Passwort; POP3/IMAP zuerst erlauben |
| [T-Online](https://fezola.com/de/blog/t-online-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `secureimap.t-online.de` | `securesmtp.t-online.de`, 465 | „Passwort für E-Mail-Programme“ |
| [freenet](https://fezola.com/de/blog/freenet-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `mx.freenet.de` | `mx.freenet.de`, 465 | Passwort des Postfachs; IMAP zuerst erlauben |
| [IONOS (Deutschland)](https://fezola.com/de/blog/ionos-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.ionos.de` | `smtp.ionos.de`, 465 | Passwort des Postfachs |
| [STRATO](https://fezola.com/de/blog/strato-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.strato.de` | `smtp.strato.de`, 465 | Passwort des Postfachs |
| [Posteo](https://fezola.com/de/blog/posteo-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `posteo.de` | `posteo.de`, 465 | Anwendungs-Passwort |
| [mailbox.org](https://fezola.com/de/blog/mailbox-org-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.mailbox.org` | `smtp.mailbox.org`, 465 | Passwort des Postfachs; mit Zwei-Faktor-Authentifizierung App-Passwort |
| [A1 (Österreich)](https://fezola.com/de/blog/a1-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `securemail.a1.net` | `securemail.a1.net`, 587 | A1-E-Mail-Passwort |
| [World4You (Österreich)](https://fezola.com/de/blog/world4you-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imap.world4you.com` | `smtp.world4you.com`, 587 | E-Mail-Passwort aus dem Kundenbereich |
| [Bluewin (Schweiz)](https://fezola.com/de/blog/bluewin-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de) | `imaps.bluewin.ch` | `smtpauths.bluewin.ch`, 465 | E-Mail-Passwort, nicht das Swisscom Login |

Ihr Anbieter fehlt? [Über 75 Anbieter nach Land](https://fezola.com/de/blog/email-imap-settings-by-country?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de).

## Wenn es nicht klappt

- [IMAP-Anmeldung fehlgeschlagen, obwohl das Passwort stimmt](https://fezola.com/de/blog/imap-authentication-failed-correct-password?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de)
- [E-Mails kommen an, aber der Versand klappt nicht](https://fezola.com/de/blog/emails-not-sending-smtp?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de)
- [Was ist ein App-Passwort?](https://fezola.com/de/guides/what-is-an-app-password?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de)
- [E-Mail-MCP-Server im Vergleich](https://fezola.com/de/blog/best-email-mcp-servers?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de)

## Sicherheit

- Fezola legt standardmäßig Entwürfe an. E-Mails sendet Fezola nur, wenn Sie das direkte Senden für ein Postfach erlauben.
- E-Mails werden live gelesen, Fezola behält keine Kopie Ihres Postfachs. Das Gedächtnis kann nützliche Informationen aus gelesenen Inhalten speichern. Das können Sie abschalten.
- Passwörter werden verschlüsselt gespeichert. Ihr Assistent sieht sie nie.

Mehr als E-Mail: [alle Konnektoren](https://fezola.com/de/connectors?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-de). Tools, Berechtigungen und Tarife im Einzelnen: [README auf Englisch](README.md). Hilfe: [support@fezola.com](mailto:support@fezola.com).
