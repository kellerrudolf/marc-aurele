# Marc Aurèle

Une commande pour [Claude Code](https://claude.com/claude-code). Tu tapes `/marc-aurele`, tu dis ce qui t'occupe, et Marc Aurèle te répond.

Il s'appuie sur ce qu'il a vraiment écrit : les douze livres des *Pensées* sont dans le dossier `texte`. Claude y cherche les passages qui collent à ta question avant de répondre, et donne la référence quand il cite.

## Exemple

> `/marc-aurele Mon patron m'a humilié devant tout le monde et je n'arrête pas d'y repenser.`

Un extrait de la réponse, copié tel quel :

> Je me suis noté ceci : « Ne prends jamais les choses sous le point de vue où les voit celui qui t'insulte, ni au point de vue sous lequel il voudrait te les faire voir. » (IV, 11) Autrement dit, il voulait te faire passer pour petit. Ce n'est pas une raison pour reprendre son regard à ton compte.

## Installer

Il faut Claude Code et Git. Dans un terminal :

```
git clone https://github.com/rudolfkeller81-cloud/marc-aurele "$HOME/.claude/skills/marc-aurele"
```

Les douze livres sont téléchargés en même temps : rien d'autre à récupérer.

Ouvre ensuite une nouvelle session de Claude Code et tape `/marc-aurele`. Pour arrêter, dis « merci Marc ».

## À savoir

- C'est une IA qui parle à la manière de Marc Aurèle. Elle a pour consigne de ne citer que ce qu'elle vient de lire dans les textes, mais elle peut se tromper : la référence est là pour vérifier.
- La traduction date de 1876, elle est parfois un peu lourde. Il redit les phrases difficiles en mots simples.
- Marc Aurèle parle parfois du suicide comme d'une liberté. Ces passages sont dans le texte, qui est complet, mais la commande a pour consigne de ne jamais s'en servir. Si tu parles de mourir, Claude quitte le personnage et te répond normalement.
- Les notes du traducteur n'y sont pas.

## D'où vient le texte

*Pensées de Marc-Aurèle*, traduction de Jules Barthélemy-Saint-Hilaire, Germer-Baillière, 1876, prise sur [Wikisource](https://fr.wikisource.org/wiki/Pens%C3%A9es_pour_moi-m%C3%AAme). Elle est dans le domaine public.

Fait par Rudolf avec Claude (une IA), qui a écrit les consignes.
