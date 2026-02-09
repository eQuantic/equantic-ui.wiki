# Charts Ecosystem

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
// Register chart services
builder.Services.AddChartJs();
builder.Services.AddApexCharts();

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly);
});

// ...

// Enable CDN endpoints (after app.Build())
app.UseChartJs();       // optional version: app.UseChartJs("4.4.1")
app.UseApexCharts();    // optional version: app.UseApexCharts("3.44.0")
```

## 📈 Usage Example

### ApexCharts

```csharp
new ApexChart<MyData>
{
    Options = new ApexChartOptions
    {
        Chart = new Chart { Type = ChartType.Bar },
        Series = new List<Series>
        {
            new Series { Name = "Sales", Data = dataList }
        }
    }
}
```

### Chart.js

```csharp
new ChartJs<MyData>
{
    Configuration = new ChartJsConfig
    {
        Type = "bar",
        Data = new ChartJsData { ... }
    }
}
```

## 🏗️ Architecture

The chart system is designed for **Reactive C# updates**:

- **Strongly Typed**: Configuration and data use C# classes that mirror the JS API.
- **Asset Management**: Chart libraries declare their CDN dependencies via the [Asset System](Assets).
- **Zero Configuration**: Components automatically inject required scripts/styles — no manual `<script>` tags needed.
- **Middleware Pattern**: `UseChartJs()` / `UseApexCharts()` serve initialization scripts and CDN endpoints.

## 🎨 Customization

All chart components support full Tailwind CSS styling via `ClassName` and responsive containers.
