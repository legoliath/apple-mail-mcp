# Notes d'installation et d'usage — Charles

Ce fichier n'est pas de la documentation du projet upstream (`imdinu/apple-mail-mcp`) —
ce sont mes notes personnelles sur comment ce serveur est installé et utilisé ici.

## Pourquoi ce projet plutôt qu'un serveur qui pilote Mail.app

Ce dépôt était auparavant un fork de `patrickfreyer/apple-mail-mcp` (jamais utilisé,
0 commit ajouté). Ce fork-là pilote Mail.app via AppleScript pour la recherche
(`search.py` → `run_applescript`), avec un ticket connu (issue #58) sur des processus
`osascript` orphelins — exactement le mécanisme qui a déjà gelé Mail.app sur cette
machine par le passé (balayage `whose` non filtré sur une grosse boîte).

`imdinu/apple-mail-mcp` lit les `.emlx` et l'Envelope Index d'Apple **directement**,
sans jamais piloter Mail.app — donc aucun risque de geler l'application. Testé sur
63 459 messages (iCloud + Exchange) en ~0,5 s.

## Installation réelle

Installé le 2026-08-31 via `pipx install` **depuis une copie locale auditée** de ce
dépôt (commit `919b610`), pas depuis PyPI directement — pour être sûr que ce qui
tourne est exactement ce qui a été lu. Audit fait : aucun appel réseau dans le code,
aucune écriture hors de son propre cache d'index/pièces jointes (permissions serrées,
0700/0600), `sqlite3.connect(..., mode=ro)` sur la base d'Apple.

- Config : `~/.apple-mail-mcp/config.toml` (`read_only = true`)
- Index : `~/.apple-mail-mcp/index.db` (615 Mo)
- Déclaré dans `/Users/legoliath/claude/.mcp.json` sous `"apple-mail"`, avec
  `--read-only` en argument ET `APPLE_MAIL_READ_ONLY=true` en env — trois couches
  de sécurité redondantes (CLI, env, config) pour un serveur qui de toute façon n'a
  aucun outil d'écriture dans le code actuel (9 outils, tous lecture).
- `get_email(message_id)` renvoie le vrai en-tête RFC Message-ID dans son champ
  `message_id` — c'est la clé pour répondre à un message (voir plus bas).

## Répondre à un courriel — jamais via un outil MCP, AppleScript natif à la main

Ce serveur est volontairement lecture seule. Pour répondre à un vrai message reçu
(pas juste envoyer une notification), la technique retenue est un appel AppleScript
natif direct, jamais `make new outgoing message` (ça crée un nouveau courriel au lieu
d'une vraie réponse en fil) :

```applescript
tell application "Mail"
  set foundMsg to first message of mailbox "<nom localisé>" of account "<compte>" ¬
    whose message id is "<message_id SANS < >, obtenu via get_email>"
  set theReply to reply foundMsg with opening window
  -- injecter le contenu, laisser visible, JAMAIS envoyer automatiquement
end tell
```

Testé en conditions réelles le 2026-08-31 : sujet devient `Re: ...`, destinataire
hérité de l'original, fil correctement lié.

**Deux pièges AppleScript découverts pendant ce test :**

1. **Les noms de boîtes sont localisés.** Pas de `inbox of account X` — utiliser
   `mailboxes of account "X"` pour lire les vrais noms (ex. « Boîte de réception »,
   pas « inbox », sur un compte Exchange en français).
2. **`whose` sur `outgoing messages` lève une erreur -1728**, y compris pour supprimer
   un brouillon fantôme. Parcourir par index numérique (`outgoing message i`, boucle
   décroissante) fonctionne.

Un `whose message id is "..."` ciblé sur **un** message précis reste sûr et rapide —
c'est le balayage non filtré d'une grosse boîte qui est risqué, pas un filtre `whose`
à prédicat unique sur un seul message.
