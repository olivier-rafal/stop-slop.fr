# stop-slop.fr

Un skill pour enlever les tics d'écriture LLM de la prose française.

Inspiré de [stop-slop](https://github.com/hardikpandya/stop-slop) de Hardik Pandya, calibré sur le français et la voix éditoriale [WEnvision](https://wenvision.com).

## Ce que ça fait

L'écriture LLM a des patterns. Openers génériques, contrastes binaires, fausse agentivité, aphorismes creux, jargon conseil empilé. Ce skill apprend à Claude à les détecter et les supprimer.

## Structure

```
stop-slop.fr/
├── .claude-plugin/
│   └── plugin.json             # Manifeste du plugin
└── skills/
    └── stop-slop-fr/
        ├── SKILL.md            # Instructions core
        └── references/
            ├── phrases-fr.md       # Phrases à supprimer
            ├── structures-fr.md    # Patterns structurels à éviter
            └── examples-fr.md      # Paires avant/après
```

## Installation

**Depuis la bibliothèque de votre organisation** (Team / Enterprise) : activer `stop-slop-fr` dans Customize > Plugins. Le skill est alors disponible dans le chat, dans le mode agentique et dans Claude Code.

**Depuis GitHub, dans Claude Code** :

```
/plugin marketplace add olivier-rafal/stop-slop.fr
/plugin install stop-slop-fr@stop-slop-fr
```

**En skill seul**, sans passer par le système de plugins :

```bash
git clone https://github.com/olivier-rafal/stop-slop.fr.git /tmp/stop-slop && \
  cp -R /tmp/stop-slop/skills/stop-slop-fr ~/.claude/skills/
```

> **Version 0.1 → 0.2 :** le repo est devenu un plugin et `SKILL.md` a changé de place. Si vous aviez cloné directement dans `~/.claude/skills/stop-slop-fr`, un `git pull` fait disparaître le skill. Réinstaller par une des méthodes ci-dessus.

## Utilisation

**Claude Code et Claude :** installer le plugin, ou poser le dossier `skills/stop-slop-fr/` dans vos skills.

**Claude Projects :** uploader `SKILL.md` et les fichiers `references/` dans la base de connaissance du projet.

**API / system prompt :** inclure `SKILL.md` dans votre system prompt. Les fichiers `references/` se chargent à la demande.

## Ce que ça détecte

**Phrases bannies** — openers génériques, throat-clearing, jargon conseil, adverbes vides, qualificatifs sans preuve, meta-commentary sur l'entreprise. Voir `references/phrases-fr.md`.

**Patterns structurels** — contrastes binaires, structure en N piliers annoncée à voix haute, passif et nominalisations, tours impersonnels, fausse agentivité, conclusions-aphorismes. Voir `references/structures-fr.md`.

**Règles phrase à phrase** — Sentence Case, pas de majuscules non justifiées, pas de CTA dans le corps de l'article, acteurs nommés, ouverture sur un fait précis.

**Ce qu'il préserve** — les doutes réels de l'auteur, ses images, son humour, ses phrases rugueuses mais vraies. Nettoyer n'est pas lisser.

## Scoring

| Dimension | Question |
|-----------|----------|
| Ancrage | Faits précis ou abstractions ? |
| Clarté | Acteurs nommés ou fausse agentivité ? |
| Voix | Active ou passive/nominalisée ? |
| Confiance | Respecte l'intelligence du lecteur ? |
| Authenticité | Sonne humain ou généré ? |
| Singularité | Contient-il quelque chose que seul l'auteur pouvait écrire ? |

En dessous de 42/60 : réviser avant publication.

## Licence

MIT
