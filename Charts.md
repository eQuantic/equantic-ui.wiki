# Charts Ecosystem

> 🌐 This page in: English · **[Português](Charts-pt-BR)**

eQuantic.UI offers high-performance, reactive chart components wrapping the most popular JavaScript visualization libraries.

## 📊 Available Chart Libraries

We provide wrappers for the two most dominant chart libraries in the web ecosystem:

### 1. Chart.js (`eQuantic.UI.Charts.ChartJs`)

- **Type**: HTML5 Canvas-based.
- **Best for**: Simple, clean, and lightweight charts.
- **Support**: Bar, Line, Pie, Doughnut, Radar, etc.

### 2. ApexCharts (`eQuantic.UI.Charts.ApexCharts`)

- **Type**: SVG-based.
- **Best for**: Highly interactive, modern, and complex visualizations.
- **Support**: Area, Bar, Line, Heatmap, Candlestick, etc.

## 🚀 Installation & Registration

```bash
dotnet add package eQuantic.UI.Charts.ChartJs
dotnet add package eQuantic.UI.Charts.ApexCharts
```

In your `Program.cs`:

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts()
           .ScanAssembly(typeof(Program).Assembly);
});

// ...

// Note: MapUI() automatically handles the necessary endpoint registrations.
app.MapUI();
```

## 📈 Usage Example

### ApexCharts

```csharp
new ApexChart<MyData>
{
    Options = new ApexOptions
    {
        Chart = new ChartConfig { Type = "bar" }
    },
    Series = new List<ApexSeries<MyData>>
    {
        new ApexSeries<MyData> { Name = "Sales", Data = dataList }
    }
}
```

### Chart.js

```csharp
new ChartJs<MyData>
{
    Type = "bar",
    Data = new ChartData<MyData> { ... },
    Options = new ChartJsOptions { ... }
}
```

## 🏗️ Architecture

The chart system is designed for **Reactive C# updates**:

- **Strongly Typed**: Configuration and data use C# classes that mirror the JS API.
- **Asset Management**: Chart libraries declare their CDN dependencies via the [Asset System](Assets).
- **Zero Configuration**: Components automatically inject required scripts/styles, with no manual `<script>` tags needed.
- **Middleware Pattern**: `UseChartJs()` / `UseApexCharts()` serve initialization scripts and CDN endpoints.

## 🎨 Customization

All chart components accept extra classes via `ClassName` and live in responsive containers.
