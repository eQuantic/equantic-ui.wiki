# Component Robustness

eQuantic.UI components are designed to be **as robust as industry-leading UI libraries** like shadcn/ui, with additional advantages from C# type safety and compile-time optimizations.

## Overview

This document covers the architectural patterns and features that make eQuantic.UI components production-ready for enterprise applications.

---

## 1. Compound Components Pattern

Components support flexible composition using the compound components pattern, allowing for better semantic structure and individual control over component sections.

### Card Component Example

**Legacy Pattern (Still Supported):**
```csharp
new Card {
    Header = new Text("Title"),
    Body = new Text("Content"),
    Footer = new Button { Text = "Action" }
}
```

**Compound Pattern (Recommended):**
```csharp
new Card {
    Variant = CardVariant.Elevated,
    Shadow = Shadow.Large,
    Children = {
        new CardHeader {
            Children = {
                new CardTitle { Text = "Q1 2026 Roadmap" },
                new CardDescription { Text = "Key initiatives and deliverables" }
            }
        },
        new CardBody {
            Children = {
                new Text("• Launch mobile app"),
                new Text("• Implement AI features"),
                new Text("• Expand to European markets")
            }
        },
        new CardFooter {
            Children = {
                new Button { Text = "View Details", Variant = Variant.Outline },
                new Button { Text = "Share", Variant = Variant.Ghost }
            }
        }
    }
}
```

### Available Compound Components

- `CardHeader` - Header section with optional styling
- `CardTitle` - Main heading (default: h3, customizable)
- `CardDescription` - Secondary description text
- `CardBody` - Main content area
- `CardFooter` - Footer with actions

**Benefits:**
- Semantic HTML structure
- Individual section styling
- Better accessibility
- Flexible composition
- Backward compatible

---

## 2. Granular Variants

Components support multiple visual variants for different use cases and design systems.

### Card Variants

```csharp
public enum CardVariant
{
    Default,    // Filled card with background
    Outline,    // Border only, transparent background
    Elevated,   // Prominent shadow for emphasis
    Subtle,     // Minimal visual weight
    Ghost       // No background or border
}
```

**Usage:**
```csharp
new Card { Variant = CardVariant.Outline }    // Bordered card
new Card { Variant = CardVariant.Elevated }   // Elevated with shadow
new Card { Variant = CardVariant.Ghost }      // Invisible container
```

### Button Variants

Buttons already support comprehensive variants:
- `Primary` - Main call-to-action
- `Secondary` - Secondary actions
- `Destructive` - Dangerous actions
- `Outline` - Bordered button
- `Ghost` - Minimal button
- `Link` - Text link style
- `Success` - Positive action
- `Warning` - Cautionary action
- `Info` - Informational

### Input Variants

Inputs support state-based variants:
- `Success` - Valid/successful input
- `Warning` - Warning state
- `Destructive` - Error state
- `Ghost` - Minimal style

---

## 3. Controlled vs Uncontrolled Components

All input components support both controlled (external state management) and uncontrolled (internal state management) modes.

### TextInput

**Controlled Mode:**
```csharp
public class LoginPage : StatefulComponent
{
    private string email = "";

    new TextInput {
        Value = email,
        OnChange = (value) => SetState(() => email = value)
    }
}
```

**Uncontrolled Mode:**
```csharp
new TextInput {
    DefaultValue = "user@example.com",
    Name = "email"
}
```

### Select

**Controlled:**
```csharp
new Select {
    Value = selectedOption,
    OnChange = HandleSelectionChange,
    Options = availableOptions
}
```

**Uncontrolled:**
```csharp
new Select {
    DefaultValue = "option1",
    Options = availableOptions
}
```

### Checkbox

**Controlled:**
```csharp
new Checkbox {
    Checked = isAgreed,
    OnChange = () => SetState(() => isAgreed = !isAgreed)
}
```

**Uncontrolled:**
```csharp
new Checkbox {
    DefaultChecked = true,
    Name = "terms"
}
```

**When to use each:**
- **Controlled**: Real-time validation, dependent fields, complex forms
- **Uncontrolled**: Simple forms, server-side validation, minimal state

---

## 4. Loading States

Components support loading indicators for async operations.

### Button Loading

```csharp
new Button {
    Text = "Submit Order",
    Loading = isSubmitting,
    OnClick = HandleSubmit
}
```

**Features:**
- Automatic spinner rendering (`.eq-btn-spinner`)
- Button disabled during loading
- `data-loading="true"` attribute for CSS targeting
- Accessible with `aria-hidden="true"` on spinner

**CSS:**
```css
.eq-btn-spinner {
  display: inline-block;
  width: 1em;
  height: 1em;
  margin-right: 0.5em;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: eq-spin 0.6s linear infinite;
}

button[data-loading="true"] {
  opacity: 0.7;
  cursor: not-allowed;
}
```

### Input Loading

```csharp
new TextInput {
    ClassName = isLoading ? "eq-input-loading" : "",
    Placeholder = "Searching..."
}
```

---

## 5. Error States & Validation

The `FormField` component provides comprehensive validation feedback.

### Basic Usage

```csharp
new FormField {
    Label = "Email Address",
    Required = true,
    Error = validationError,
    HelperText = "We'll never share your email",
    For = "email-input",
    Children = {
        new TextInput {
            Id = "email-input",
            Type = "email",
            Name = "email"
        }
    }
}
```

### Features

- **Label with Required Indicator**: Automatic asterisk (*) for required fields
- **Error Messages**: Styled with `role="alert"` for accessibility
- **Helper Text**: Displayed when no errors present
- **Automatic Error Styling**: `.eq-error` class applied to wrapper
- **Accessible**: Proper ARIA attributes

### Complete Form Example

```csharp
new Container {
    Children = {
        new FormField {
            Label = "Username",
            Required = true,
            Error = usernameError,
            For = "username",
            Children = {
                new TextInput {
                    Id = "username",
                    Name = "username",
                    DefaultValue = "",
                    Required = true
                }
            }
        },

        new FormField {
            Label = "Bio",
            HelperText = "Tell us about yourself",
            For = "bio",
            Children = {
                new TextArea {
                    Id = "bio",
                    Name = "bio",
                    Rows = 4
                }
            }
        },

        new Button {
            Text = "Save",
            Type = "submit",
            Loading = isSaving
        }
    }
}
```

---

## 6. Input Groups

Combine inputs with prefix/suffix addons for composite input patterns.

### URL Input

```csharp
new InputGroup {
    Children = {
        new InputAddon { Text = "https://" },
        new TextInput { Placeholder = "example.com" },
        new Button { Text = "Go" }
    }
}
```

### Currency Input

```csharp
new InputGroup {
    Children = {
        new InputAddon { Text = "$" },
        new TextInput {
            Type = "number",
            Placeholder = "0.00"
        },
        new InputAddon { Text = "USD" }
    }
}
```

### Search with Icon

```csharp
new InputGroup {
    Children = {
        new InputAddon {
            Children = { new Icon { Name = "search" } }
        },
        new TextInput { Placeholder = "Search..." }
    }
}
```

**CSS Classes:**
- `.eq-input-group` - Flex container
- `.eq-input-addon` - Prefix/suffix styling
- `.eq-input-icon-left/right` - Icon positioning

---

## 7. Data & ARIA Attributes

All components inherit from `HtmlElement` and support data and ARIA attributes natively.

### Usage

```csharp
new Button {
    Text = "Submit",
    DataAttributes = new Dictionary<string, string> {
        ["testid"] = "submit-button",
        ["analytics"] = "checkout-submit",
        ["custom"] = "value"
    },
    AriaAttributes = new Dictionary<string, string> {
        ["label"] = "Submit order",
        ["describedby"] = "submit-help"
    }
}
```

**Renders as:**
```html
<button
    data-testid="submit-button"
    data-analytics="checkout-submit"
    data-custom="value"
    aria-label="Submit order"
    aria-describedby="submit-help">
    Submit
</button>
```

**Use Cases:**
- Testing identifiers
- Analytics tracking
- Accessibility enhancements
- Custom behaviors

---

## 8. XML Documentation

All components have comprehensive XML documentation for IntelliSense support.

```csharp
/// <summary>
/// Button component with support for variants, sizes, and theming.
///
/// Usage examples:
/// <code>
/// // Basic button
/// new Button { Text = "Click me" }
///
/// // With variant and size
/// new Button {
///     Text = "Submit",
///     Variant = Variant.Primary,
///     Size = Size.Large
/// }
/// </code>
/// </summary>
public class Button : StatelessComponent
{
    /// <summary>
    /// HTML button type attribute (button, submit, reset)
    /// </summary>
    public string Type { get; set; } = "button";

    /// <summary>
    /// Show loading spinner and disable interaction
    /// </summary>
    public bool Loading { get; set; }

    // ... more documented properties
}
```

---

## Comparison with shadcn/ui

| Feature | eQuantic.UI | shadcn/ui | Advantage |
|---------|-------------|-----------|-----------|
| **Compound Components** | ✅ Full support | ✅ | 🟰 Parity |
| **Variants** | ✅ 5+ per component | ✅ | 🟰 Parity |
| **Controlled/Uncontrolled** | ✅ TextInput, Select, Checkbox | ✅ | 🟰 Parity |
| **Loading States** | ✅ Button + inputs | ✅ | 🟰 Parity |
| **Error States** | ✅ FormField component | ✅ | 🟰 Parity |
| **Input Groups** | ✅ Full support | ✅ | 🟰 Parity |
| **Data/ARIA Attributes** | ✅ Native support | ✅ | 🟰 Parity |
| **Documentation** | ✅ XML (IntelliSense) | ~ JSDoc | ✅ **eQuantic** |
| **Type Safety** | ✅ C# Compiler | ~ TypeScript | ✅ **eQuantic** |
| **Theming System** | ✅ DI + Fallback | ~ CSS vars | ✅ **eQuantic** |
| **Performance** | ✅ Compile-time | ❌ Runtime | ✅ **eQuantic** |

---

## Theme Integration

All component improvements work seamlessly with both EQ (fallback) and Tailwind themes.

### Automatic Theme Detection

```csharp
// No configuration needed - automatically uses available theme
new Card {
    Variant = CardVariant.Elevated,
    Children = {
        new CardHeader {
            Children = { new CardTitle { Text = "Title" } }
        }
    }
}
```

### Theme Implementations

**EQ Theme (Fallback):**
- Uses CSS custom properties
- Zero external dependencies
- ~8KB minified
- Full dark mode support

**Tailwind Theme:**
- Rich Tailwind CSS classes
- Utility-first approach
- Tree-shakeable
- Dark mode via `dark:` prefix

### Custom Themes

```csharp
public class MyCardTheme : ICardTheme
{
    public string Container => "my-custom-card";
    public string Title => "my-custom-title";
    public string Description => "my-custom-description";

    public string GetVariant(CardVariant variant) => variant switch
    {
        CardVariant.Outline => "my-outline-variant",
        _ => ""
    };
}
```

---

## CSS Utilities

New utility classes added to `equantic.css`:

### Loading States
```css
.eq-btn-spinner              /* Rotating spinner */
.eq-input-loading            /* Input loading indicator */
@keyframes eq-spin           /* Spin animation */
```

### Error States
```css
.eq-error                    /* Error border/focus */
.eq-error-message            /* Error text styling */
.eq-success-state            /* Success validation */
```

### Form Fields
```css
.eq-form-field               /* Form field container */
.eq-form-label               /* Label styling */
.eq-form-required            /* Required asterisk */
.eq-helper-text              /* Helper text */
```

### Input Groups
```css
.eq-input-group              /* Group container */
.eq-input-addon              /* Prefix/suffix addon */
.eq-input-icon-left/right    /* Icon positioning */
```

---

## Best Practices

### 1. Use Compound Components for Complex UIs

```csharp
// ✅ Good - Semantic and flexible
new Card {
    Children = {
        new CardHeader { /* ... */ },
        new CardBody { /* ... */ },
        new CardFooter { /* ... */ }
    }
}

// ❌ Avoid - Less semantic
new Card {
    Header = new Box { /* ... */ },
    Body = new Box { /* ... */ }
}
```

### 2. Choose Appropriate Control Mode

```csharp
// ✅ Controlled - For real-time validation
new TextInput {
    Value = email,
    OnChange = ValidateEmail
}

// ✅ Uncontrolled - For simple forms
new TextInput {
    DefaultValue = "",
    Name = "email"
}
```

### 3. Wrap Inputs in FormField

```csharp
// ✅ Good - Consistent validation UX
new FormField {
    Label = "Email",
    Error = error,
    Children = { new TextInput { /* ... */ } }
}

// ❌ Avoid - Manual error handling
new Box {
    Children = {
        new Text("Email"),
        new TextInput { /* ... */ },
        error != null ? new Text(error) : null
    }
}
```

### 4. Add Loading States to Async Actions

```csharp
// ✅ Good - Clear feedback
new Button {
    Text = "Save",
    Loading = isSaving,
    OnClick = HandleSave
}

// ❌ Avoid - No feedback
new Button {
    Text = isSaving ? "Saving..." : "Save",
    Disabled = isSaving
}
```

---

## Migration Guide

All improvements are **backward compatible**. Existing code continues to work without changes.

### Upgrading Step-by-Step

1. **Update packages** to latest version
2. **Review new variants** and choose appropriate ones
3. **Refactor complex cards** to use compound components
4. **Add loading states** to async buttons
5. **Wrap inputs in FormField** for validation
6. **Add XML docs** to custom components

### Example Migration

**Before:**
```csharp
new Card {
    Header = new Text("Title"),
    Body = new Text("Content"),
    ClassName = "shadow-lg"
}
```

**After:**
```csharp
new Card {
    Variant = CardVariant.Elevated,
    Children = {
        new CardHeader {
            Children = { new CardTitle { Text = "Title" } }
        },
        new CardBody {
            Children = { new Text("Content") }
        }
    }
}
```

---

## See Also

- [Styling](Styling.md) - Theme system and styling patterns
- [CoreComponents](CoreComponents.md) - Basic component usage
- [Architecture](Architecture.md) - Overall framework architecture
