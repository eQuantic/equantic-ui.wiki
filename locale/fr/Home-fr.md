# Wiki de documentation d'eQuantic.UI

> 🌐 Cette page en : [English](Home) · [Português](Home-pt-BR) · [Español](Home-es) · **Français** · [Deutsch](Home-de)

**eQuantic.UI** construit des applications web entièrement en C#. Vous écrivez un composant une seule
fois, sous forme de classe C# : le serveur le rend en HTML, le build compile la même classe en
JavaScript pour le navigateur, et un moteur expérimental, [Photon](Photon-fr), peut le dessiner comme
une application native sur bureau et mobile. Il n'y a ni JavaScript, ni CSS, ni langage de balisage à
écrire, et rien à installer au-delà du SDK .NET.

Une page est une classe C# :

```csharp
[Page("/")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            Text($"Pressed {_count} times", TypeRole.Title),
            Button("Press me", onPressed: () => SetState(() => _count++)),
        ]);
}
```

`_count` est l'état de la page, `Build` décrit ce que la page affiche, et `SetState` change l'état et
affiche la page à nouveau. Le reste de cette documentation part de là.

## Essayez-le d'abord

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)** : écrivez un composant en C#,
appuyez sur Run et regardez-le s'afficher. Il est compilé par le même compilateur que celui de votre
build, donc ce que vous voyez est ce que fait le framework. Rien à installer.

Le site lui-même, **[ui.equantic.tech](https://ui.equantic.tech)**, est une application eQuantic.UI
construite à partir des paquets publiés sur nuget.org.

## Par où commencer

Lisez ces pages dans l'ordre la première fois. Chacune s'appuie sur la précédente :

1. [Premiers pas](GettingStarted-fr) : créer une application, la lancer, et lire le code que le modèle
   vous donne.
2. [Tutoriel](Tutorial-fr) : construire une liste de tâches avec connexion, pas à pas.
3. [Surface déclarative](DeclarativeSurface-fr) : comment s'écrit un écran, avec `Column`, `Row`,
   `Text`, `Button` et vos propres composants.
4. [Composants](Components-fr) : la bibliothèque de composants.
5. [Design System](DesignSystem-fr) et [Styles](Styling-fr) : thémer l'application et styler une boîte.
6. [Formulaires](Forms-fr) : champs, validation et soumission.
7. [Où tourne votre code](WhereCodeRuns-fr) : ce qui tourne dans le navigateur, et ce qui tourne sur
   le serveur.
8. [Routes et navigation](Routing-fr) : les pages, les liens, et passer de l'une à l'autre.
9. [Intégration serveur](ServerIntegration-fr) : données du serveur avec les Server Actions, et
   configuration.
10. [Sécurité](Security-fr) et [Connexion](SignIn-fr) : qui peut ouvrir une page et appeler une action,
   et la page où l'on se connecte.
11. [Tests de composants](Testing-fr) : tester un composant sans navigateur.
12. [Déploiement](Deploy-fr) : publier l'application et la faire tourner sur un serveur.

La barre latérale garde cet ordre, puis viennent les sections à ouvrir quand vous en avez besoin :
**Fonctionnement** (l'architecture, et ce que veut dire écrire une seule fois), **Référence** (le C#
que le navigateur exécute, chaque diagnostic de build, et les composants spécialisés), **Autres
cibles** (les applications natives avec Photon, et l'e-mail), **Détails internes** (comment le
compilateur et le runtime sont construits) et **Versions** (ce que chaque version a apporté, ce
qu'elle demande à votre code, et ce qui arrive ensuite).

## Où tourne votre code

Bon à savoir dès la première page : les champs d'une page, son `Build` et ses gestionnaires tournent
dans le **navigateur**, compilés à partir de votre C#. Le code qui doit rester sur le serveur (une base
de données, un fichier, un secret) va dans une méthode marquée `[ServerAction]`, que la page appelle
avec `await` comme si elle était locale. [Premiers pas](GettingStarted-fr#où-tourne-votre-code) en
montre une, et [Fonctionnalités C# prises en charge](SupportedFeatures-fr) et
[Diagnostics](Diagnostics-fr) disent ce que le navigateur peut exécuter et ce qui fait échouer le
build.

[Où tourne votre code](WhereCodeRuns-fr) raconte tout, avec un glossaire des mots que la documentation
emploie pour cela.

## Marques de version

Une fonctionnalité arrivée dans une version récente le dit sous son titre, sous la forme *Depuis **0.2.0-preview.7***.
Une section sans marque est antérieure aux marques, pas à la fonctionnalité.

Sur le site de documentation, le menu de version en haut fixe chaque page sur la version que vous
choisissez. Rien ne disparaît : chaque section arrivée après cette version dit quelle version
l'apporte, si bien qu'une seule lecture montre ce que votre version contient et ce qu'une mise à
niveau ajouterait. Le [Changelog](Changelog) liste chaque version, et [Mise à niveau](Upgrading) ce
que chacune vous demande de changer.

## Pour les contributeurs

Les marques de version sont dérivées de git, jamais écrites de mémoire :

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # le commit qui l'a ajouté
git tag --contains $c --sort=v:refname | head -1                        # la première version qui le contient
```

Chaque marque est écrite **deux fois**, et c'est délibéré. La ligne en italique est pour qui lit ceci
sur GitHub ; le commentaire HTML à côté est le même fait sous une forme qu'une machine peut filtrer,
et il est invisible ici :

```markdown
*Depuis **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` est ce DONT la version a été dérivée, pour que la personne suivante puisse relancer les deux
commandes ci-dessus sur la même chose plutôt que de se fier au numéro. `src` restreint la recherche
quand le nom n'est pas unique, et `note` remplace `symbol` quand aucun symbole précis ne fixe la
réponse.

L'endroit où se trouve la marque détermine ce qu'elle couvre :

- **Sous un titre**, elle couvre cette section, jusqu'au titre suivant de même niveau ou supérieur.
  C'est la première chose sous le titre, et la seule marque à cet endroit.
- **Avant tout titre**, elle couvre la page entière, et c'est ainsi qu'une page qui n'existait pas
  dans une version antérieure le dit. `Storage`, `Analytics`, `Markdown` et `Mermaid` le font
  aujourd'hui.
- **`<!-- eq:releases -->` avant tout titre** fait de chaque titre `## <version>` la marque de sa
  propre section, sans ligne en italique, puisque le titre nomme déjà la version. Seul le
  [Changelog](Changelog) l'utilise, et un test casse le build quand le Changelog n'a pas d'entrée pour
  la version à partir de laquelle le site est construit.

Ce qu'une version ultérieure ajoute à une section est une sous-section à part, avec son titre et sa
marque, et le texte plus ancien reste au-dessus tel qu'il était. Le site donne la section entière à la
dernière marque qu'elle contient, où que soit cette marque, donc une marque au milieu dit à qui lit
dans une version antérieure que le texte au-dessus n'est pas dans la sienne. Un test lit chaque page
dans chaque langue, et casse le build en nommant chaque marque qui se trouve ailleurs.

Le site les lit ; un test casse le build quand le commentaire et la ligne en italique ne concordent
pas. Les marques écrites au milieu d'une phrase ou dans une cellule de tableau sont de la prose
seule, et rien ne filtre encore dessus.

L'index [`docs/`](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md) du dépôt conserve les audits d'architecture et les plans en cours.
