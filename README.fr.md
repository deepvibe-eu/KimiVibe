> Machine-translated from [README.md](README.md) into Français — corrections welcome.

# KimiVibe

<div align="center">
  <img src="packages/desktop/build/README-images/KimiVibe_en.png" alt="Capture d'écran de KimiVibe" width="auto" />
</div>

<p align="right">
  <a href="https://deepvibe.eu/kimivibe">kimivibe.eu</a>
</p>

KimiVibe est la **version Kimi** de la famille *Vibe* — une application indépendante, locale d'abord, construite sur le moteur open-source ZCode (Apache-2.0), centrée sur un seul fournisseur : **Kimi (Moonshot AI)**. Elle a commencé comme un fork de ZCode et est depuis devenue son propre espace de travail ciblé : un modèle, un espace de travail, un partenaire — pas un agent.

La famille *Vibe* propose une application ciblée par fournisseur — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) et TwinVibe (Gemini) — chacune avec sa propre personnalité, son répertoire de données, sa base de données de sessions et son flux de travail. Les applications vivent **aux côtés** de ZCode : ZCode pour le flux de travail multi-fournisseurs, les applications Vibe pour un modèle, un espace de travail, un partenaire.

## Points forts

- **Identité et données propres :** personnalité, répertoire de données et base de données de sessions distincts pour chaque application Vibe — aucun partage de discussions, de tâches ou d'identifiants avec les applications sœurs.
- **Déplacer sans perdre l'historique :** reliez à nouveau un dossier d'espace de travail ou déplacez une tâche unique entre projets ; les sessions, tâches, groupes, automatisations, état d'archivage et mémoire de projet restent intacts.
- **Vue Archive :** archivez des tâches et restaurez-les depuis la vue Archive.
- **Compatible avec l'automatisation :** les tâches planifiées créées sans fil cible se lient à leur premier fil et le réutilisent.
- **Interface soignée :** polices Ubuntu, JetBrains Mono, Noto CJK et Noto Color Emoji intégrées ; sélecteur d'emojis dans le composeur (`Shift+Alt+E`) ; six langues d'interface.

## Téléchargements

Les installateurs pour macOS, Windows et Linux sont publiés dans [Releases](../../releases). Le programme de mise à jour intégré vérifie ce dépôt.

## Compilation depuis les sources

Nécessite Git, Node.js **24.14.0** et pnpm **10.33.2** (voir `mise.toml`).

```bash
pnpm bootstrap
# run the KimiVibe flavor in dev
pnpm dev:desktop:kimi
# package (KimiVibe flavor)
ZCODE_KIMI_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Licence et attribution

Construit sur ZCode (Apache-2.0) ; la licence et le fichier NOTICE sont conservés. KimiVibe est un projet indépendant et n'est affilié ni à ZCode/Z.ai, ni à Kimi/Moonshot, ni à leurs propriétaires respectifs. Kimi est une marque de son propriétaire ; le logo est utilisé avec l'autorisation de l'opérateur.
