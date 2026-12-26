# C# dans l'éditeur de code

> 🌐 Cette page en : [English](CodeEditorCSharp) · [Português](CodeEditorCSharp-pt-BR) · [Español](CodeEditorCSharp-es) · **Français** · [Deutsch](CodeEditorCSharp-de)

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CSharpProject" src="src/eQuantic.UI.Code.CSharp" -->

Un [éditeur de code](CodeEditor-fr) colore le C# et complète ses mots-clés tout seul. Pour connaître les types derrière un
nom, ce qui suit un point et ce qu'une méthode prend, il lui faut le compilateur. `eQuantic.UI.Code.CSharp` met Roslyn, le
compilateur de .NET lui-même, derrière l'éditeur. C'est un paquet à part, donc une application qui n'édite pas de C# n'en
apporte rien.

## L'activer

```xml
<PackageReference Include="eQuantic.UI.Code.CSharp" />
```

```csharp
using eQuantic.UI.Code.CSharp;

public sealed class ScriptScreen : StatefulComponent
{
    private readonly CSharpProject _project = new();
    private string _code = "var total = new[] { 1, 2, 3 }.Sum();";

    public override VisualNode Build(ComponentContext context) => new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [_project.File("Script.cs")],
    };
}
```

Un `CSharpProject` est un projet C# gardé en mémoire, et `File` est un de ses fichiers, à qui l'éditeur pose ses
questions. Chaque question porte le texte de l'éditeur lui-même, donc il n'y a rien à tenir à jour pendant qu'une personne
tape.

Créez le projet une fois, avec l'écran ou dans le conteneur, et non dans `Build`. Le créer démarre les services du
compilateur, et nommer un fichier commence à lire le projet, donc un éditeur ouvert un instant plus tard n'attend ni l'un
ni l'autre.

## Les fichiers du projet

`Add` met un fichier dans le projet, et tous les autres voient ses types.

```csharp
_project.Add("Shapes.cs", File.ReadAllText(path));
_project.Remove("Old.cs");
```

Le chemin est le nom sous lequel le projet connaît le fichier. Rien n'est lu sur le disque : une application qui édite des
fichiers donne leur texte.

Deux éditeurs sur deux fichiers d'un projet le partagent. Un fichier est, pour les autres, le texte avec lequel il a été
interrogé en dernier. Affectez `Document` quand le texte d'un éditeur change, et l'autre voit le changement à sa question
suivante :

```csharp
OnChanged = code => _shapes.Document = CodeDocument.FromText(code),
```

## Les réglages du projet

`CSharpProjectSettings` dit ce que dit un csproj, avec les mêmes mots. Chacun a la valeur d'un projet neuf.

```csharp
var project = new CSharpProject(new CSharpProjectSettings
{
    References = [.. CSharpProjectSettings.FrameworkReferences, typeof(Order).Assembly.Location],
    Usings = ["Shop.Orders"],
    DefineConstants = ["TRIAL"],
});
```

| Réglage | Sans lui |
|---|---|
| `AssemblyName` | `App` |
| `References`, les chemins des assemblies | le .NET sur lequel tourne l'application |
| `ImplicitUsings` | activé : `System`, `System.Linq` et les autres d'un projet neuf |
| `Usings`, des espaces de noms que chaque fichier voit en plus | aucun |
| `LangVersion` | `latest` |
| `Nullable` | activé |
| `AllowUnsafeBlocks` | désactivé |
| `DefineConstants` | `TRACE` et `DEBUG` |

`FrameworkReferences` est ce qu'a un projet qui ne nomme aucune référence : le .NET pour lequel l'application est écrite,
dont les types ont leur documentation. Avec lui viennent les symboles qu'une compilation définit pour cette version,
`NET10_0` et `NET8_0_OR_GREATER` parmi eux, quoi que dise `DefineConstants`. Un fichier XML à côté d'une de vos assemblies, du même nom, est sa documentation.

## Ce qu'il complète

- **Membres, types, variables locales et mots-clés** de l'endroit où est le curseur, de tout le projet et de ses
  références.
- **Après un caractère qui commence quelque chose** : un point, l'espace après `new` ou `override`, `<` dans un
  commentaire de documentation, `#` d'une directive. Un argument, après un `(`, un `[` ou une virgule et son espace, n'ouvre
  une liste que là où l'on attend une valeur que la liste peut nommer, comme celle d'une énumération, donc Entrée après tout
  autre commence une ligne.
- **Dans une chaîne qui est un motif** : les parties d'une expression régulière et du format d'une date, écrites comme la
  chaîne les demande, échappements compris.
- **L'entrée sélectionnée dit ce qu'elle est** : sa signature à côté d'elle, sa documentation sous la liste.
- **Une entrée qui est plus qu'un nom écrit tout.** `override ToS` propose `ToString()`, et l'accepter écrit la méthode
  entière à la place du mot-clé, avec l'indentation du fichier et le curseur dans son corps, en une seule
  étape d'annulation. Un `await` tapé après un appel va devant lui.
- **Un caractère tapé à la suite accepte l'entrée que le mot abrège**, comme dans Visual Studio : `Cons.` accepte
  `Console` et continue. Tout autre mot reste comme il est tapé, et de même `items[start..]`, `new { Name = "a" }`, un
  rejet et un nom pas encore déclaré. Sans aucune lettre tapée, l'entrée attendue est acceptée, et celle où une touche
  ou le pointeur est allé. Là où le mot peut être un nom nouveau, le paramètre d'une lambda, aucun caractère n'accepte.

Un type dont le fichier n'importe pas l'espace de noms n'est pas proposé. Son `using` irait en haut du fichier, et une
entrée écrit sur sa propre ligne. Son nom, tapé en entier, reste comme il est tapé. Une méthode à redéfinir est proposée quels que soient ses types, et s'écrit sans le
`using`.

## Ce qu'il dit du code

Le même fichier répond aux autres questions de l'éditeur. Donnez-le à chaque paramètre dont vous voulez la réponse :

```csharp
public override VisualNode Build(ComponentContext context)
{
    var file = _project.File("Script.cs");
    return new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [file],
        HoverProviders = [file],
        SignatureProviders = [file],
        DefinitionProviders = [file],
        ReferenceProviders = [file],
        SymbolProviders = [file],
        FoldProviders = [file],
        OnOpenRequested = place => Open(place.Document, place.Range),
    };
}
```

- **La carte sur un nom** dit sa signature, celle de la surcharge que l'appel utilise, et sa documentation.
- **Le panneau sur un appel** liste ce qui peut y être appelé et marque l'argument en cours d'écriture. Un argument
  donné par son nom marque ce paramètre, où qu'il soit.
- **Aller à la définition, au type et aux implémentations** traverse les fichiers du projet. Un endroit dans un autre
  fichier arrive à `OnOpenRequested` avec le nom sous lequel le projet le connaît. Le type d'un `List<Circle>` est
  `Circle`, et un type partiel a autant d'endroits que de parties. Un membre d'un assembly n'a pas de texte où aller.
- **Les références** sont celles de tout le projet, la déclaration parmi elles.
- **Aller au symbole** liste les types, leurs membres et les fonctions locales, chacun avec son type et ses paramètres.
- **Un corps se replie sur la ligne qui le nomme**, la ligne de son accolade fermante comprise. Les lignes `using`, les
  commentaires, les régions et les cas d'un `switch` se replient aussi.

Les symboles et les replis viennent du texte seul : un fichier qui ne compile pas a les deux.

## Où il tourne

Dans une application de bureau sur [Photon](Photon-fr), dans le processus de l'application. Aucune requête n'en sort, et
aucun autre processus n'est démarré. Une question travaille sur un autre thread que celui qui dessine.

Sur un téléphone, il n'est pas pris en charge : le .NET que le paquet publie à côté d'une application de bureau reste hors de
celle d'un téléphone.

Une page ne peut pas l'exécuter : le navigateur n'a pas .NET. Un composant qui nomme un de ses types sur le web fait
échouer la compilation avec [EQ2010](Diagnostics-fr).

## Publier l'application

Il n'y a rien à déclarer. L'application complète de la même façon publiée que depuis sa compilation, documentation comprise :
avec trimming, en un seul fichier, ou sur une machine sans .NET installé. Compilée à l'avance (`PublishAot`), elle n'est pas
prise en charge.

`dotnet publish` écrit le .NET à partir duquel votre code est complété, 37 Mo, dans le dossier `csharp-references` à
côté de l'application. Il va où va l'application. Une application qui emporte son .NET (`SelfContained`) a aussi ce
dossier à côté de son build. Roslyn est gardé entier : une application avec trimming pèse donc environ 40 Mo de plus
avec le paquet que sans lui, et sa compilation nomme les assemblies de Roslyn dans l'avertissement IL2104. Il est
attendu.
