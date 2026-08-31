# Opgave 1.2 – Blazor WebAssembly Billedgalleri

## Formål

Implementer en Standalone WebAssembly Blazor app, der viser et galleri med 3 billeder. Ved klik på hvert billede sker forskellige handlinger:

1. **Billede 1** – vises på samme side, med "back"-link tilbage til galleriet.
2. **Billede 2** – brugeren vælger størrelse (lille/mellem/stor) i en separat komponent, som sender valget tilbage via callback.
3. **Billede 3** – billedet downloades, og brugeren navigeres til en bekræftelsesside.

## Projektstruktur

```
wwwroot/
  img/
    IMG_7253.jpg
    Skærmbillede 2025-03-30 215950.png
    Skærmbillede 2025-06-09 215258.png
  index.html

Pages/
  Home.razor          <- galleri + al visningslogik
  SizeSelector.razor   <- child-komponent til størrelsesvalg (callback)
```

Hele opgaven er løst i **to filer** for at holde det simpelt: `Home.razor` styrer selve galleriet og skifter "visning" internt (uden routing til separate sider), mens `SizeSelector.razor` er en selvstændig child-komponent, da opgaven kræver dette for callback-delen.

## Kode

### Pages/Home.razor

```razor
@page "/"
@inject IJSRuntime JS
@* @inject: Dependency Injection - IJSRuntime bliver leveret af Blazors DI-container,
   så vi kan kalde JavaScript-funktioner fra C#-koden (punkt 4.1) *@

<PageTitle>Billedgalleri</PageTitle>

<h1>Billedgalleri</h1>

@* "visning" styrer hvilken del af siden der vises - vi bruger IKKE separat routing
   til hver "side", men skifter internt i samme komponent *@
@if (visning == "galleri")
{
    @* Punkt 4.7: Hvis listen er tom (fx fordi billedfilerne mangler), vises denne besked *@
    @if (billeder is null || !billeder.Any())
    {
        <p><em>Ingen billeder fundet</em></p>
    }
    else
    {
        <div style="display:flex; gap:20px;">
            @foreach (var billede in billeder)
            {
                <div>
                    @* src="@billede": data-binding af C#-variabel ind i HTML-attribut (punkt 4.4)
                       @onclick: event-binding der kalder C#-metoden KlikPaaBillede MED parameter (punkt 4.4 + 4.6) *@
                    <img src="@billede" width="150" style="cursor:pointer"
                         @onclick="() => KlikPaaBillede(billede)" />
                </div>
            }
        </div>
    }
}
else if (visning == "detalje1")
{
    @* Billede 1: vises på samme side + back-link tilbage til galleriet *@
    <img src="@valgtBillede" width="400" />
    <p><a href="#" @onclick="GaaTilbage" @onclick:preventDefault>← Tilbage</a></p>
}
else if (visning == "vaelgStoerrelse")
{
    @* Billede 2: Her bruges child-komponenten SizeSelector.
       OnSizeSelected="HaandterStoerrelseValgt" kobler parent-metoden til child'ens callback (punkt 4.5) *@
    <SizeSelector OnSizeSelected="HaandterStoerrelseValgt" />
}
else if (visning == "visStoerrelse")
{
    @* Viser billedet i den størrelse brugeren valgte i SizeSelector *@
    <img src="@valgtBillede" width="@Bredde" />
    <p><a href="#" @onclick="GaaTilbage" @onclick:preventDefault>← Tilbage til galleri</a></p>
}
else if (visning == "downloadKlar")
{
    @* Billede 3: konfirmationsvisning efter download er gennemført *@
    <h2>Download gennemført ✅</h2>
    <p>Billedet er downloadet til din download-mappe.</p>
    <p><a href="#" @onclick="GaaTilbage" @onclick:preventDefault>← Tilbage til galleri</a></p>
}

@code {
    // Listen af billedstier der vises i galleriet
    private List<string>? billeder;

    // Styrer hvilken "side"/visning der er aktiv lige nu
    private string visning = "galleri";

    // Det billede brugeren senest har klikket på
    private string? valgtBillede;

    // Den størrelse brugeren har valgt i SizeSelector ("small"/"medium"/"large")
    private string? valgtStoerrelse;

    // Punkt 4.7: OnInitializedAsync er en livscyklus-metode, der køres automatisk,
    // når komponenten loades første gang (svarer til "page load")
    protected override Task OnInitializedAsync()
    {
        var alle = new List<string>
        {
            "img/IMG_7253.jpg",
            "img/Skærmbillede 2025-03-30 215950.png",
            "img/Skærmbillede 2025-06-09 215258.png",
        };

        // Her kunne man i stedet lave et rigtigt tjek (fx HttpClient) for om filerne
        // faktisk findes i wwwroot/img, og kun tilføje dem der findes til listen.
        billeder = alle;

        return Task.CompletedTask;
    }

    // Kaldes når brugeren klikker på et billede i galleriet.
    // "sti" er parameteren der sendes med fra viewet (punkt 4.6)
    private void KlikPaaBillede(string sti)
    {
        valgtBillede = sti;

        // Afgør hvilken handling der skal ske, ud fra hvilket billede der blev klikket
        if (sti.Contains("IMG_7253"))
            visning = "detalje1";           // Billede 1: vis på samme side
        else if (sti.Contains("215950"))
            visning = "vaelgStoerrelse";    // Billede 2: gå til størrelsesvalg
        else if (sti.Contains("215258"))
            _ = StartDownload(sti);         // Billede 3: start download
    }

    // Punkt 4.5 + 4.6: Denne metode er callback-modtageren.
    // Den bliver kaldt af child-komponenten SizeSelector via EventCallback,
    // og modtager den valgte størrelse som parameter ("stoerrelse")
    private void HaandterStoerrelseValgt(string stoerrelse)
    {
        valgtStoerrelse = stoerrelse;
        visning = "visStoerrelse";
    }

    // Beregnet property (computed property) der oversætter størrelsesvalg til pixel-bredde
    private int Bredde => valgtStoerrelse switch
    {
        "small" => 150,
        "medium" => 350,
        "large" => 600,
        _ => 300
    };

    // Starter download af billedet via JS interop, og skifter derefter visning
    // til konfirmationssiden
    private async Task StartDownload(string sti)
    {
        // Kalder JavaScript-funktionen "downloadFile" defineret i index.html.
        // Dette er selve DI-brugen af IJSRuntime (punkt 4.1)
        await JS.InvokeVoidAsync("downloadFile", sti);

        visning = "downloadKlar";
        StateHasChanged(); // Fortæller Blazor at UI'et skal genrenderes
    }

    // Nulstiller visningen tilbage til selve galleriet ("back"-funktionalitet)
    private void GaaTilbage()
    {
        visning = "galleri";
    }
}
```

### Pages/SizeSelector.razor

```razor
<h3>Vælg størrelse</h3>

@* Hver knap kalder VaelgStoerrelse med en fast streng-parameter ("small"/"medium"/"large") *@
<button class="btn btn-primary" @onclick='() => VaelgStoerrelse("small")'>Lille</button>
<button class="btn btn-primary" @onclick='() => VaelgStoerrelse("medium")'>Mellem</button>
<button class="btn btn-primary" @onclick='() => VaelgStoerrelse("large")'>Stor</button>

@code {
    // Punkt 4.5 + 4.8: [Parameter] gør det muligt for parent-komponenten (Home.razor)
    // at "sende" en callback-reference ind i denne child-komponent.
    // EventCallback<string> betyder callbacket sender en string tilbage (den valgte størrelse)
    [Parameter]
    public EventCallback<string> OnSizeSelected { get; set; }

    // Kaldes når brugeren klikker en af knapperne ovenfor
    private async Task VaelgStoerrelse(string stoerrelse)
    {
        // InvokeAsync "kalder tilbage" til parent-komponenten og sender stoerrelse med
        // som parameter - dette er selve callback-mekanismen
        await OnSizeSelected.InvokeAsync(stoerrelse);
    }
}
```

### wwwroot/index.html (relevant del)

```html
<body>
    <!-- Blazor "monterer" hele appen inde i dette element (id="app").
         Uden dette element kan Blazor ikke starte, og man får en hvid/tom skærm. -->
    <div id="app">
        <svg class="loading-progress">
            <circle r="40%" cx="50%" cy="50%" />
            <circle r="40%" cx="50%" cy="50%" />
        </svg>
        <div class="loading-progress-text"></div>
    </div>

    <!-- Vises kun hvis Blazor rammer en uhåndteret fejl under kørsel -->
    <div id="blazor-error-ui">
        An unhandled error has occurred.
        <a href="" class="reload">Reload</a>
        <a class="dismiss">🗙</a>
    </div>

    <!-- JavaScript-funktion der kaldes fra C# via IJSRuntime (JS interop).
         Bruges til at trigge en fil-download i browseren, når brugeren klikker billede 3. -->
    <script>
        function downloadFile(url) {
            const a = document.createElement('a');  // Opret et midlertidigt <a>-element
            a.href = url;                           // Peg på billedets URL
            a.download = url.split('/').pop();      // Sæt download-navnet til filnavnet
            document.body.appendChild(a);           // Tilføj elementet til DOM'en (krævet for at klik virker)
            a.click();                              // Simuler et klik -> starter download
            document.body.removeChild(a);           // Fjern det midlertidige element igen
        }
    </script>

    <!-- Indlæser selve Blazor WebAssembly runtime'en. Skal stå SIDST i body,
         og skal ligge inde i <body>, ikke mellem </head> og <body>. -->
    <script src="_framework/blazor.webassembly.js"></script>
</body>
```

## Svar til fremvisningsspørgsmål (punkt 4.1–4.8)

### 4.1 Dependency Injection
`@inject IJSRuntime JS` øverst i `Home.razor` er dependency injection. `IJSRuntime` er en indbygget service, som Blazors DI-container leverer automatisk, og som bruges til at kalde JavaScript-funktionen `downloadFile` fra C#-koden (i `StartDownload`).

### 4.2 Routing
`@page "/"` i toppen af `Home.razor` definerer routen for siden. Der er ikke flere routes i denne løsning, da alle "sider" (detaljevisning, størrelsesvalg, download-bekræftelse) styres internt i samme komponent via variablen `visning`, i stedet for separate URL'er.

### 4.3 Import (using)
Blazor-projektets `_Imports.razor` indeholder fælles `@using`-direktiver (fx `Microsoft.AspNetCore.Components`, `System.Net.Http.Json` osv.), som automatisk er tilgængelige i alle `.razor`-filer i mappen, herunder `Home.razor` og `SizeSelector.razor`.

### 4.4 Binding
- `@onclick="() => KlikPaaBillede(billede)"` er event-binding fra markup til C#-metode.
- `src="@billede"` er data-binding, hvor C#-variablen `billede` bindes ind i HTML-attributten.

### 4.5 Callback
Et callback er en mekanisme, hvor en child-komponent kan sende data eller en hændelse tilbage til sin parent-komponent. I `SizeSelector.razor` er der defineret en `EventCallback<string>` (`OnSizeSelected`). Når brugeren klikker på en størrelsesknap, kaldes `OnSizeSelected.InvokeAsync(stoerrelse)`, som "kalder tilbage" til parent (`Home.razor`) og udfører metoden `HaandterStoerrelseValgt`, som parent har bundet til callbacket via `<SizeSelector OnSizeSelected="HaandterStoerrelseValgt" />`.

### 4.6 View kalder metode i code-sektionen
`@onclick="() => KlikPaaBillede(billede)"` i view'et kalder metoden `KlikPaaBillede` i `@code`-sektionen **med en parameter** (`billede` – stien til det klikkede billede).

### 4.7 Funktion der kører når siden loades
`OnInitializedAsync()` er en livscyklus-metode, der automatisk kaldes, når komponenten initialiseres/loades. Den bruges til at populere listen `billeder`. Hvis listen er tom (fx fordi billedfilerne er slettet), viser UI'et automatisk teksten "Ingen billeder fundet" via `@if (billeder is null || !billeder.Any())`.

### 4.8 Parameter mellem Razor-komponenter
Ja – det gøres med `[Parameter]`-attributten. I `SizeSelector.razor` er `OnSizeSelected` erklæret som `[Parameter] public EventCallback<string> OnSizeSelected { get; set; }`, hvilket gør det muligt for parent-komponenten (`Home.razor`) at sende en callback-reference ind i child-komponenten. Almindelige data (strings, tal, objekter) kan sendes på samme måde med `[Parameter]`.

## Kendte forbedringsmuligheder

- Filnavne med mellemrum og danske bogstaver (`Skærmbillede 2025-03-30 215950.png`) bør ideelt omdøbes til noget uden specialtegn/mellemrum for at undgå URL-encoding-problemer.
- "Ingen billeder fundet"-tjekket er pt. statisk (antager altid at filerne findes). En mere retvisende implementation ville lave et reelt tjek, fx et `HttpClient`-kald mod hver fil-URL, for at verificere at filen faktisk findes i `wwwroot/img`.
