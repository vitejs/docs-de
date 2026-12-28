# Erste Schritte

<audio id="vite-audio">
  <source src="/vite.mp3" type="audio/mpeg">
</audio>

## Überblick

Vite (französisches Wort für "schnell", ausgesprochen [`/vi:t/`]<button style="border:none;padding:3px;border-radius:4px;vertical-align:bottom" id="play-vite-audio" aria-label="pronounce" onclick="document.getElementById('vite-audio').play();"><svg style="height:2em;width:2em"><use href="../images/voice.svg?no-inline#voice" /></svg></button>, wie "veet") ist eine neue Art von Frontend-Build-Tool, das die Erfahrung bei der Frontend-Entwicklung erheblich verbessert. Es besteht aus zwei Hauptbestandteilen:

- Einem Entwicklungsserver, der deine Quelldateien über [native ES-Module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), mit [umfangreichen integrierten Funktionen](./features) und erstaunlich schnellem [Hot Module Replacement (HMR)](./features#hot-module-replacement) bereitstellt.

- Einem [Build-Befehl](./build), der deinen Code mit [Rolldown](https://rolldown.rs) bündelt und so vorkonfiguriert ist, dass er hochoptimierte statische Assets für die Produktion ausgibt.

Vite ist meinungsfreudig und wird mit vernünftigen Standardeinstellungen ausgeliefert. Lies im [Features Guide](./features) nach, was alles möglich ist. Unterstützung für Frameworks oder Integration mit anderen Tools ist über [Plugins](./using-plugins) möglich. Die [Config Section](../config/) erklärt, wie du Vite bei Bedarf an dein Projekt anpassen kannst.

Darüber hinaus ist Vite über seine [Plugin-API](./api-plugin) und [JavaScript-API](./api-javascript) mit vollständiger Typisierungsunterstützung in hohem Maße erweiterbar.

Mehr über die Beweggründe für das Projekt erfährst du im Abschnitt [Warum Vite](./why).

<ScrimbaLink href="https://scrimba.com/intro-to-vite-c03p6pbbdq?via=vite" title="Kostenloser Vite-Kurs auf Scrimba">Lerne Vite durch interaktive Tutorials auf Scrimba</ScrimbaLink>

## Browser-Unterstützung

Während der Entwicklung geht Vite davon aus, dass ein moderner Browser genutzt wird. Das bedeutet, der Browser unterstützt den Großteil der aktuellen JavaScript und CSS Funktionalitäten. Aus diesem Grund setzt Vite [`esnext` als Transformationsziel](https://oxc.rs/docs/guide/usage/transformer/lowering.html#target). Dadurch wird eine Syntaxreduktion verhindert, sodass Vite Module so nah wie möglich am ursprünglichen Quellcode bereitstellen kann. Vite fügt etwas Laufzeitcode ein, damit der Entwicklungsserver funktioniert. Dieser Code nutzt Funktionen aus der [Baseline Newly Available](https://web-platform-dx.github.io/baseline/) zum Zeitpunkt der jeweiligen Veröffentlichung der Hauptversion (01.01.2026 für diese Hauptversion).

Für Produktions-Builds zielt Vite standardmäßig auf Browserversionen ab, die [Baseline](https://web-platform-dx.github.io/baseline/) Widely Available zu einem für jede Major-Version festgelegten Datum entsprechen. Für diese Major-Version sind das [Browserversionen, die etwa Mitte 2023 veröffentlicht wurden](https://web-platform-dx.github.io/supported-browsers/?widelyAvailableOnDate=2026-01-01). Das Ziel kann in der Konfiguration herabgesetzt werden. Zusätzlich können Legacy-Browser über das offizielle [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) unterstützt werden. Lies den Abschnitt [Erstellung für die Produktion](./build) für weitere Details.

## Vite online ausprobieren

Du kannst Vite online auf [StackBlitz](https://vite.new/) ausprobieren. Es führt das Vite-basierte Build-Setup direkt im Browser aus, so dass es fast identisch mit dem lokalen Setup ist, aber keine Installation auf deinem Rechner erfordert. Du kannst zu `vite.new/{template}` navigieren, um das zu verwendende Framework auszuwählen.

Folgende Vorlagen werden unterstützt:

|             JavaScript              |                TypeScript                 |
| :---------------------------------: | :---------------------------------------: |
| [vanilla](https://vite.new/vanilla) | [vanilla-ts](https://vite.new/vanilla-ts) |
|     [vue](https://vite.new/vue)     |     [vue-ts](https://vite.new/vue-ts)     |
|   [react](https://vite.new/react)   |   [react-ts](https://vite.new/react-ts)   |
|  [preact](https://vite.new/preact)  |  [preact-ts](https://vite.new/preact-ts)  |
|     [lit](https://vite.new/lit)     |     [lit-ts](https://vite.new/lit-ts)     |
|  [svelte](https://vite.new/svelte)  |  [svelte-ts](https://vite.new/svelte-ts)  |
|   [solid](https://vite.new/solid)   |   [solid-ts](https://vite.new/solid-ts)   |
|    [qwik](https://vite.new/qwik)    |    [qwik-ts](https://vite.new/qwik-ts)    |

## Scaffolding für dein erstes Vite-Projekt {#scaffolding-your-first-vite-project}

::: code-group

```bash [npm]
$ npm create vite@latest
```

```bash [Yarn]
$ yarn create vite
```

```bash [pnpm]
$ pnpm create vite
```

```bash [Bun]
$ bun create vite
```

```bash [Deno]
$ deno init --npm vite
```

:::

Folge dann den Anweisungen.

<ScrimbaLink href="https://scrimba.com/intro-to-vite-c03p6pbbdq/~0yhj?via=vite" title="Aufbau deines ersten Vite-Projekts">Sieh dir eine interaktive Lektion auf Scrimba an</ScrimbaLink>

::: tip Kompatibilitätshinweis
Vite erfordert [Node.js](https://nodejs.org/en/) Version 20.19+, 22.12+. Einige Vorlagen benötigen jedoch eine höhere Node.js-Version, um zu funktionieren. Bitte aktualisiere sie, wenn dein Paketmanager dich davor warnt.
:::

:::: details Verwendung von `create vite` mit Kommandozeilenoptionen

Du kannst auch direkt den Projektnamen und die zu verwendende Vorlage über zusätzliche Befehlszeilenoptionen angeben. Führe zum Beispiel ein Vite + Vue-Projekt aus, um ein Scaffold zu erstellen:

::: code-group

```bash [npm]
# npm 7+, extra double-dash is needed:
$ npm create vite@latest my-vue-app -- --template vue
```

```bash [Yarn]
$ yarn create vite my-vue-app --template vue
```

```bash [pnpm]
$ pnpm create vite my-vue-app --template vue
```

```bash [Bun]
$ bun create vite my-vue-app --template vue
```

```bash [Deno]
$ deno init --npm vite my-vue-app --template vue
```

:::

Siehe [create-vite](https://github.com/vitejs/vite/tree/main/packages/create-vite) für weitere Details zu jeder unterstützten Vorlage: `vanilla`, `vanilla-ts`, `vue`, `vue-ts`, `react`, `react-compiler`, `react-ts`, `react-compiler-ts`, `preact`, `preact-ts`, `lit`, `lit-ts`, `svelte`, `svelte-ts`, `solid`, `solid-ts`, `qwik`, `qwik-ts`.

Du kannst `.` für den Projektnamen verwenden, um im aktuellen Verzeichnis ein Gerüst zu erstellen.

::::

Um ein Projekt ohne interaktive Aufforderungen zu erstellen, kannst du die `--no-interactive`-Flag verwenden.

## Community Vorlagen

create-vite ist ein Tool, mit dem man schnell ein Projekt aus einer Basisvorlage für gängige Frameworks erstellen kann. Bei Awesome Vite findest du [von der Community gepflegte Vorlagen](https://github.com/vitejs/awesome-vite#templates), die andere Tools enthalten oder auf andere Frameworks abzielen.

Für eine Vorlage unter `https://github.com/user/project` kannst du sie online unter `https://github.stackblitz.com/user/project` ausprobieren (indem du `.stackblitz` nach `github` zur URL des Projekts hinzufügst).

Du kannst auch ein Tool wie [tiged](https://github.com/tiged/tiged) verwenden, um dein Projekt mit einer der Vorlagen zu unterlegen. Angenommen, das Projekt befindet sich auf GitHub und verwendet `main` als Standardzweig, kannst du eine lokale Kopie erstellen:

```bash
npx tiged user/project my-project
cd my-project

npm install
npm run dev
```

## Manuelle Installation

In deinem Projekt kannst du das `vite` CLI so installieren:

::: code-group

```bash [npm]
$ npm install -D vite
```

```bash [Yarn]
$ yarn add -D vite
```

```bash [pnpm]
$ pnpm add -D vite
```

```bash [Bun]
$ bun add -D vite
```

```bash [Deno]
$ deno add -D npm:vite
```

:::

Und eine `index.html` Datei wie folgt erstellen:

```html
<p>Hallo Vite!</p>
```

Dann führe den entsprechenden CLI-Befehl in deinem Terminal aus:

::: code-group

```bash [npm]
$ npx vite
```

```bash [Yarn]
$ yarn vite
```

````bash [pnpm]
$ pnpm vite
```

```bash [Bun]
$ bunx vite
```

```bash [Deno]
$ deno run -A npm:vite
```

:::

Die `index.html` wird auf `http://localhost:5173` bereitgestellt.

## `index.html` und Projekt-Root

Eine Sache, die dir vielleicht aufgefallen ist, ist, dass in einem Vite-Projekt `index.html` an vorderster Stelle steht, anstatt in `public` versteckt zu sein. Das ist beabsichtigt: Während der Entwicklung ist Vite ein Server, und `index.html` ist der Einstiegspunkt zu deiner Anwendung.

Vite behandelt die `index.html` als Quellcode und Teil des Modulgraphen. Es löst `<script type="module" src="...">` auf, das auf deinen JavaScript-Quellcode verweist. Sogar inline `<script type="module">` und CSS werden über `<link href>` referenziert und genießen damit Vite-spezifische Eigenschaften. Darüber hinaus werden URLs innerhalb von `index.html` automatisch umbasiert, so dass keine speziellen Platzhalter für `%PUBLIC_URL%` erforderlich sind.

Ähnlich wie bei statischen http-Servern gibt es bei Vite ein "Wurzelverzeichnis", von dem aus deine Dateien bereitgestellt werden. In der gesamten Dokumentation wird auf dieses Verzeichnis als `<root>` verwiesen. Absolute URLs in deinem Quellcode werden unter Verwendung des Projektstamms als Basis aufgelöst, sodass du Code schreiben kannst, als ob du mit einem normalen statischen Dateiserver arbeiten würdest (nur viel leistungsfähiger!).
Vite ist auch in der Lage, mit Abhängigkeiten umzugehen, die zu Orten außerhalb des Root-Dateisystems aufgelöst werden, was es sogar in einem Monorepo-basierten Setup nutzbar macht.

Vite unterstützt auch [mehrseitige Anwendungen](./build#multi-page-app) mit mehreren `.html`-Einstiegspunkten.

#### Alternative Root-Verzeichnisse spezifizieren

Das Ausführen von `vite` startet den Dev-Server unter Verwendung des aktuellen Arbeitsverzeichnisses als Root. Du kannst ein alternatives Wurzelverzeichnis mit `vite serve some/sub/dir` angeben.
Beachte, dass Vite auch [seine Konfigurationsdatei (d.h. `vite.config.js`)](/config/#configuring-vite) innerhalb des Projektstammes auflöst, sodass du sie verschieben musst, wenn das Wurzelverzeichnis geändert wird.

## Befehlszeilenschnittstelle (CLI)

In einem Projekt, in dem Vite installiert ist, kannst du das `vite`-Binary in deinen npm-Skripten verwenden oder es direkt mit `npx vite` ausführen. Hier sind die standardmäßigen npm-Skripte in einem gerüsteten Vite-Projekt:

<!-- prettier-ignore -->
```json [package.json]
{
  "scripts": {
    "dev": "vite", // start dev server, aliases: `vite dev`, `vite serve`
    "build": "vite build", // build for production
    "preview": "vite preview" // locally preview production build
  }
}
```

Du kannst zusätzliche CLI-Optionen wie `--port` oder `--open` angeben. Eine vollständige Liste der CLI-Optionen erhältst du, wenn du `npx vite --help` in deinem Projekt ausführst.

Erfahre mehr über die [Befehlszeilenschnittstelle](./cli.md).

## Unveröffentlichte Commits verwenden

Wenn du nicht auf eine neue Version warten kannst, um die neuesten Funktionen zu testen, kannst du einen spezifischen Commit von Vite installieren mit https://pkg.pr.new:

::: code-group

```bash [npm]
npm install -D https://pkg.pr.new/vite@SHA
```

```bash [Yarn]
$ yarn add -D https://pkg.pr.new/vite@SHA
```

```bash [pnpm]
$ pnpm add -D https://pkg.pr.new/vite@SHA
```

```bash [Bun]
$ bun add -D https://pkg.pr.new/vite@SHA
```

:::

Ersetze `SHA` mit irgendeinem von [Vites Commit SHAs](https://github.com/vitejs/vite/commits/main/). Beachte, dass nur Commits innerhalb des letzten Monats funktionieren werden, da ältere Veröffentlichungen gelöscht werden.

Alternativ kannst du auch das [Vite Repository](https://github.com/vitejs/vite) auf deiner lokalen Maschine klonen, anschließend bauen und es selbst verknüpfen ([pnpm](https://pnpm.io/) is required):

```bash
git clone https://github.com/vitejs/vite.git
cd vite
pnpm install
cd packages/vite
pnpm run build
pnpm link # use your preferred package manager for this step
```

Geh dann zu deinem Vite-basierten Projekt und führe `pnpm link vite` aus (oder den Paketmanager, den du zum globalen Verlinken von `vite` verwendet hast). Starte nun den Entwicklungsserver neu, um auf dem neuesten Stand zu sein!

Um mehr zu erfahren, wie und wann Vite neue Releases veröffentlicht, kannst du dir die [Release-Dokumentation](../releases.md) ansehen.

::: tip Abhängigkeiten die Vite benutzen

Um die von Abhängigkeiten transitiv verwendeter Vite-Version zu ersetzen, solltest du [npm-Überschreibungen](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#overrides) oder [pnpm-Überschreibungen](https://pnpm.io/settings#overrides) verwenden.

:::

## Community

Wenn du Fragen hast oder Hilfe benötigst, wende dich an die Community unter [Discord](https://chat.vite.dev) und [GitHub Discussions](https://github.com/vitejs/vite/discussions).
````
