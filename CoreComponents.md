# Componentes Core

Os componentes do **eQuantic.UI** são a base de qualquer aplicação. Eles definem como a interface é estruturada e como o estado é gerenciado.

## 🌳 HtmlNode

O `HtmlNode` é a unidade básica do nosso **Virtual DOM**. Ele é uma representação leve de um elemento real do DOM.

### Propriedades Principais:

- **Tag**: O nome da tag HTML (ex: `div`, `button`).
- **Key**: (Opcional) Identificador único para otimização de reconciliação.
- **Attributes**: Dicionário de atributos HTML (`class`, `id`, `style`, etc.).
- **Events**: Dicionário de delegates C# que serão convertidos em event listeners.
- **Children**: Lista de outros `HtmlNode`s filhos.
- **TextContent**: Usado exclusivamente para nós de texto (`#text`).

## 🏗️ Tipos de Componentes

### 1. StatelessComponent

Componentes funcionais que dependem apenas das suas propriedades (`props`). Eles não mantêm estado interno entre re-renders.

- **Uso**: Ideal para componentes puramente visuais como `Text`, `Heading`, etc.

### 2. StatefulComponent

Componentes que possuem um estado interno persistente. Quando o estado muda (via `SetState`), apenas esse componente e seus filhos são re-avaliados.

- **Lifecycle**: Possui ganchos como `OnMount` (mapeado para `onInit` no TypeScript).

### 3. Primitive (HtmlElement)

Componentes de baixo nível que mapeiam diretamente para uma tag HTML.

- **Exemplo**: `Box`, `Flex`, `Input`.
- No C#, herdam de `HtmlElement` e no TypeScript são emitidos como classes que retornam um `HtmlNode` no método `render()`.

## 📎 Eventos e Atributos

Os eventos em C# seguem o padrão de nomenclatura `on{EventName}` (ex: `OnClick`, `OnChange`). O compilador automaticamente remove o prefixo `On` e converte para letras minúsculas no TypeScript, registrando os handlers no sistema de eventos do Runtime.

```csharp
// Exemplo de uso
new Button {
    Text = "Limpar",
    OnClick = HandleClear
}
```
