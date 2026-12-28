# Erstellung für die Produktion

Wenn es Zeit ist, Ihre App für die Produktion bereitzustellen, führen Sie einfach den Befehl `vite build` aus. Standardmäßig verwendet er `<root>/index.html` als den Einstiegspunkt für den Build und erzeugt ein Anwendungsbündel, das sich für die Bereitstellung über einen statischen Hosting-Dienst eignet. Werfen Sie einen Blick auf die [Bereitstellung einer statischen Website](./static-deploy) für Anleitungen zu beliebten Diensten.

<ScrimbaLink href="https://scrimba.com/intro-to-vite-c03p6pbbdq/~037q?via=vite" title="Bauen für die Produktion">Sehen Sie sich eine interaktive Lektion auf Scrimba an</ScrimbaLink>

## Browserkompatibilität

Standardmäßig zielt das Produktionsbündel auf die minimalen Browserversionen ab, die mit [Baseline](https://web-platform-dx.github.io/baseline/) Widely Available zu einem für jede Major-Version festgelegten Datum kompatibel sind. Der Standardbereich für unterstützte Browser in dieser Major-Version ist:

<!-- Suche nach der `ESBUILD_BASELINE_WIDELY_AVAILABLE_TARGET` Konstante für mehr Informationen -->

- Chrome >=111
- Edge >=111
- Firefox >=114
- Safari >=16.4

Sie können benutzerdefinierte Ziele über die [`build.target` Konfigurationsoption](/config/build-options.md#build-target) festlegen, wobei das niedrigste Ziel `es2015` ist. Wenn ein niedrigeres Ziel festgelegt wird, benötigt Vite dennoch die Mindestanforderungen an die Browserunterstützung, da es auf den [nativen, dynamischen ESM-Import](https://caniuse.com/es6-module-dynamic-import) und [`import.meta`](https://caniuse.com/mdn-javascript_operators_import_meta) angewiesen ist:

<!-- Suche nach der `defaultEsbuildSupported` Konstante für mehr Informationen -->

- Chrome >=64
- Firefox >=67
- Safari >=11.1
- Edge >=79

Beachten Sie, dass Vite standardmäßig nur Syntaxtransformationen verarbeitet und **keine Polyfills** abdeckt. Sie könnten zum Beispiel https://cdnjs.cloudflare.com/polyfill/, um automatisch Polyfill-Bundles auf Grundlage des UserAgent-Strings des Browsers des Nutzers zu generieren.

Ältere Browser können über [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) unterstützt werden, der automatisch Legacy-Chunks und entsprechende Polyfills für ES-Sprachfunktionen generiert. Die Legacy-Chunks werden nur in Browsern geladen, die keine native Unterstützung für ESM haben.

## Öffentlicher Basispfad

- Verwandt: [Asset-Verarbeitung](./assets)

Wenn Sie Ihr Projekt unter einem verschachtelten öffentlichen Pfad bereitstellen, geben Sie einfach die [`base` Konfigurationsoption](/config/shared-options.md#base) an, und alle Asset-Pfade werden entsprechend umgeschrieben. Diese Option kann auch als Befehlszeilenflagge angegeben werden, z. B. `vite build --base=/mein/öffentlicher/pfad/`.

JS-importierte Asset-URLs, CSS-`url()`-Verweise und Asset-Verweise in Ihren `.html`-Dateien werden während des Builds automatisch angepasst, um diese Option zu respektieren.

Die Ausnahme ist, wenn Sie URLs dynamisch konkatentieren müssen. In diesem Fall können Sie die global injizierte Variable `import.meta.env.BASE_URL` verwenden, die der öffentliche Basispfad sein wird. Beachten Sie, dass diese Variable während des Builds statisch ersetzt wird und daher genau so erscheinen muss, wie sie ist (d. h. `import.meta.env['BASE_URL']` funktioniert nicht).

Für erweiterte Steuerung des Basispfads siehe [Erweiterte Basisoptionen](#erweiterte-basisoptionen).

In Browser-Builds mit Formaten wie IIFE oder UMD kann Vite `document.baseURI` als Fallback-Basis verwenden, wenn relative Asset-URLs aufgelöst werden. Ein HTML-`<base href>` kann daher beeinflussen, wohin diese URLs aufgelöst werden. Stellen Sie sicher, dass die Dokumentbasis unter der Kontrolle Ihrer Anwendung bleibt.

## Anpassen des Builds

Der Build kann über verschiedene [Build-Konfigurationsoptionen](/config/build-options.md) angepasst werden. Konkret können Sie die zugrunde liegenden [Rolldown-Optionen](https://rolldown.rs/reference/) direkt über `build.rolldownOptions` anpassen:

```js [vite.config.js]
export default defineConfig({
  build: {
    rolldownOptions: {
      // https://rolldown.rs/reference/
    },
  },
})
```

Sie können beispielsweise mehrere Rolldown-Ausgaben mit Plugins spezifizieren, die nur während des Builds angewendet werden.

## Chunking-Strategie

Sie können konfigurieren, wie Chunks aufgeteilt werden, indem Sie [`build.rolldownOptions.output.codeSplitting`](https://rolldown.rs/reference/OutputOptions.codeSplitting) verwenden (siehe [Rolldown-Dokumentation](https://rolldown.rs/in-depth/manual-code-splitting)). Wenn Sie ein Framework verwenden, lesen Sie dessen Dokumentation, um zu konfigurieren, wie Chunks aufgeteilt werden.

## Fehlerbehandlung beim Laden

Vite gibt das Ereignis `vite:preloadError` aus, wenn das Laden dynamischer Importe fehlschlägt. `event.payload` enthält den ursprünglichen Importfehler. Wenn Sie `event.preventDefault()` aufrufen, wird der Fehler nicht ausgelöst.

```js
window.addEventListener('vite:preloadError', (event) => {
  window.location.reload() // for example, refresh the page
})
```

Browser, die [wiederholbares Laden von Modulen](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import#browser_compatibility) unterstützen, erlauben es einer Anwendung oder einem Framework, den ursprünglichen dynamischen Import nach einem vorübergehenden Netzwerk- oder HTTP-Fehler erneut zu versuchen. Ältere Browser erfordern ein Neuladen der Seite, da sie den Fehler in der Modul-Map zwischenspeichern.

Bei einer neuen Bereitstellung kann der Hosting-Dienst die Assets aus früheren Bereitstellungen löschen. Infolgedessen kann es bei einem Benutzer, der Ihre Website vor der neuen Bereitstellung besucht hat, zu einem Importfehler kommen. Dieser Fehler tritt auf, weil die auf dem Gerät dieses Benutzers ausgeführten Assets veraltet sind und er versucht, den entsprechenden alten Chunk zu importieren, der gelöscht wurde. Dieses Ereignis ist nützlich, um diese Situation zu beheben. Stellen Sie in diesem Fall sicher, dass Sie „Cache-Control: no-cache“ in der HTML-Datei festlegen, da sonst weiterhin auf die alten Assets verwiesen wird.

## Neuerstellen bei Dateiänderungen

Sie können den Rolldown-Watcher mit `vite build --watch` aktivieren. Oder Sie können die zugrundeliegenden [`WatcherOptions`](https://rolldown.rs/reference/InputOptions.watch) direkt über `build.watch` anpassen:

```js [vite.config.js]
export default defineConfig({
  build: {
    watch: {
      // https://rolldown.rs/reference/InputOptions.watch
    },
  },
})
```

Mit der `--watch`-Flag aktiviert, führen Änderungen an der `vite.config.js`, sowie an allen zu bündelnden Dateien, zu einer Neukompilierung. Beachten Sie, dass Änderungen an der Konfiguration and ihren Abhängigkeiten einen Neustart des Build-Commands benötigen.

## Multi-Page-App

Angenommen, Sie haben folgende Quellcodestruktur:

```
├── package.json
├── vite.config.js
├── index.html
├── main.js
└── nested
    ├── index.html
    └── nested.js
```

Während der Entwicklung navigieren oder verlinken Sie einfach zu `/nested/` - es funktioniert wie erwartet, genauso wie für einen normalen statischen Dateiserver.

Während des Builds müssen Sie nur mehrere `.html`-Dateien als Einstiegspunkte angeben:

```js twoslash [vite.config.js]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  input: {
    main: resolve(import.meta.dirname, 'index.html'),
    nested: resolve(import.meta.dirname, 'nested/index.html'),
  },
})
```

Wenn Sie einen anderen Root angeben, denken Sie daran, dass `import.meta.dirname` immer der Ordner Ihrer vite.config.js-Datei ist, wenn die Eingabepfade aufgelöst werden. Daher müssen Sie Ihren `root`-Eintrag den Argumenten für `resolve` hinzufügen.

Beachten Sie, dass Vite für HTML-Dateien den Namen des Eintrags im Objekt `rollupOptions.input` ignoriert und stattdessen die aufgelöste ID der Datei respektiert, wenn das HTML-Asset im dist-Ordner generiert wird. Dies stellt eine konsistente Struktur mit der Funktionsweise des Entwicklungsservers sicher.

## Bibliotheksmodus

Wenn Sie eine auf den Browser ausgerichtete Bibliothek entwickeln, verbringen Sie wahrscheinlich die meiste Zeit auf einer Test-/Demo-Seite, die Ihre eigentliche Bibliothek importiert. Mit Vite können Sie Ihre `index.html` für diesen Zweck verwenden, um ein reibungsloses Entwicklungserlebnis zu erhalten.

Wenn es Zeit ist, Ihre Bibliothek für die Verteilung zu bündeln, verwenden Sie die [`build.lib`-Konfigurationsoption](/config/build-options.md#build-lib). Stellen Sie sicher, dass Sie auch Abhängigkeiten externisieren, die Sie nicht in Ihre Bibliothek bündeln möchten, z. B. `vue` oder `react`:

```js twoslash [vite.config.js]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      // Kann auch ein Dictionary oder ein Array von mehreren Einstiegspunkten sein
      entry: resolve(import.meta.dirname, 'lib/main.js'),
      name: 'MyLib',
      // Die richtigen Dateierweiterungen werden hinzugefügt
      fileName: 'my-lib',
    },
    rolldownOptions: {
      // Stellen Sie sicher, dass Abhängigkeiten, die nicht in Ihre Bibliothek gebündelt werden sollen, externisiert werden
      external: ['vue'],
      output: {
        // Stellen Sie globale Variablen für die Verwendung im UMD-Build bereit
        // für externalisierte Abhängigkeiten
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})
```

```js twoslash [vite.config.js (mehrere Einstiegspunkte)]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: {
        'my-lib': resolve(import.meta.dirname, 'lib/main.js'),
        secondary: resolve(import.meta.dirname, 'lib/secondary.js'),
      },
      name: 'MyLib',
    },
    rolldownOptions: {
      // Stellen Sie sicher, dass Abhängigkeiten, die nicht in Ihre Bibliothek gebündelt werden sollen, externisiert werden
      external: ['vue'],
      output: {
        // Stellen Sie globale Variablen für die Verwendung im UMD-Build bereit
        // für externalisierte Abhängigkeiten
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})
```

Die Eingabedatei enthält Exporte, die von Benutzern Ihres Pakets importiert werden können:

```js [lib/main.js]
import Foo from './Foo.vue'
import Bar from './Bar.vue'
export { Foo, Bar }
```

Wenn Sie `vite build` mit dieser Konfiguration ausführen, wird eine Rollup-Voreinstellung verwendet, die auf die Auslieferung von Bibliotheken ausgerichtet ist und zwei Bundle-Formate erzeugt:

- `es` und `umd` (für einen einzelnen Eintrag)
- `es` und `cjs` (für mehrere Einträge)

Die Formate können mit der Option [„build.lib.formats“](/config/build-options.md#build-lib) konfiguriert werden.

```
$ vite build
building for production...
dist/my-lib.js      0.08 kB / gzip: 0.07 kB
dist/my-lib.umd.cjs 0.30 kB / gzip: 0.16 kB
```

Empfohlenes `package.json` für Ihre Bibliothek:

```json [package.json]
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.umd.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.umd.cjs"
    }
  }
}
```

Oder, wenn mehrere Einstiegspunkte freigegeben werden:

```json [package.json]
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.cjs"
    },
    "./secondary": {
      "import": "./dist/secondary.js",
      "require": "./dist/secondary.cjs"
    }
  }
}
```

:::

### CSS-Unterstützung

Wenn Ihre Bibliothek CSS importiert, wird es neben den erstellten JS-Dateien als einzelne CSS-Datei gebündelt, z. B. `dist/my-lib.css`. Der Name lautet standardmäßig `build.lib.fileName`, kann aber auch mit [`build.lib.cssFileName`](/config/build-options.md#build-lib) geändert werden.

Sie können die CSS-Datei in Ihrer `package.json` exportieren, damit sie von Benutzern importiert werden kann:

```json {12}
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.umd.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.umd.cjs"
    },
    "./style.css": "./dist/my-lib.css"
  }
}
```

::: tip File Extensions
If the `package.json` does not contain `"type": "module"`, Vite will generate different file extensions for Node.js compatibility. `.js` will become `.mjs` and `.cjs` will become `.js`.
:::

::: tip Umgebungsvariablen
Im Bibliotheksmodus werden alle Verwendungen von [`import.meta.env.*`](./env-and-mode.md) statisch ersetzt, wenn sie für die Produktion erstellt wurden. Die Verwendung von `process.env.*` wird jedoch nicht ersetzt, so dass die Nutzer Ihrer Bibliothek diese dynamisch ändern können. Wenn dies unerwünscht ist, können Sie `define: { 'process.env.NODE_ENV': '"production"' }` setzen, um sie statisch zu ersetzen, oder [`esm-env`](https://github.com/benmccann/esm-env) für eine bessere Kompatibilität mit Bundlern und Laufzeiten verwenden.
:::

::: warning Erweiterte Verwendung
Der Bibliotheksmodus enthält eine einfache und vorgegebene Konfiguration für browserorientierte und JS-Framework-Bibliotheken. Wenn Sie nicht browserorientierte Bibliotheken erstellen oder erweiterte Build-Workflows benötigen, können Sie [tsdown](https://tsdown.dev/) oder [Rolldown](https://rolldown.rs/) direkt verwenden.
:::

## Erweiterte Basisoptionen

::: warning
Diese Funktion ist experimentell. [Feedback geben](https://github.com/vitejs/vite/discussions/13834).
:::

Für fortgeschrittene Anwendungsfälle können die bereitgestellten Assets und öffentlichen Dateien in unterschiedlichen Pfaden liegen, um z.B. verschiedene Caching-Strategien zu verwenden. Ein Benutzer kann wählen, in drei verschiedenen Pfaden bereitzustellen:

- Die generierten Einstiegs-HTML-Dateien (die während SSR verarbeitet werden können)
- Die generierten gehashten Assets (JS, CSS und andere Dateitypen wie Bilder)
- Die kopierten [öffentlichen Dateien](assets.md#the-public-directory)

Eine einzige statische [Basis](#public-base-path) reicht in diesen Szenarien nicht aus. Der experimentelle Plugin-Hook `renderBuiltUrl` kann gebaute URLs während des Builds ändern.

```ts
import type { Plugin } from 'vite'

const publicCdn: Plugin = {
  name: 'public-cdn',
  renderBuiltUrl: {
    filter: { type: ['public'] },
    handler(specifier) {
      if (specifier.type === 'url') {
        return {
          type: 'url',
          value: {
            ...specifier.value,
            protocol: 'https:',
            hostname: 'cdn.example.com',
          },
        }
      }
      return specifier
    },
  },
}
```

Jeder passende Hook erhält das Ergebnis des vorherigen Hooks. Der Hook-Kontext stellt die aktuelle Build-Umgebung als `this.environment` bereit. URL-Pfadnamen und -Fragmente liegen in ihrer URL-kodierten Form vor. Verwenden Sie `searchParams`, um Query-Parameter zu lesen und zu ändern.

Verwenden Sie `static-import`, um nach Imports und Re-Exports zwischen erzeugten Chunks zu filtern, und `dynamic-import` für literale dynamische Imports zwischen erzeugten Chunks. Vite übernimmt die umgeschriebenen Specifier auch in Module-Preloads und die generierte Chunk-Import-Map. In JavaScript ist `hostId` der Dateiname des Ausgabe-Chunks und kann noch Hash-Platzhalter enthalten.

Vite unterstützt außerdem die Konfigurationsoption `experimental.renderBuiltUrl`. Ist sie gesetzt, hat sie Vorrang vor dem Plugin-Hook.

```ts twoslash
import type { UserConfig } from 'vite'
// prettier-ignore
const config: UserConfig = {
  experimental: {
    renderBuiltUrl(
      filename: string,
      { hostType }: { hostType: 'js' | 'css' | 'html' },
    ) {
      if (hostType === 'js') {
        return { runtime: `window.__toCdnUrl(${JSON.stringify(filename)})` }
      } else {
        return { relative: true }
      }
    },
  },
}
```

Wenn die gehashten Assets und öffentlichen Dateien nicht gemeinsam bereitgestellt werden, können für jede Gruppe unabhängig Optionen mit dem Assettyp in der zweiten `context`-Parameter gegebenen `renderBuiltUrl`-Funktion definiert werden.

```ts twoslash
import type { UserConfig } from 'vite'
import path from 'node:path'
// prettier-ignore
const config: UserConfig = {
  // ---cut-before---
  experimental: {
    renderBuiltUrl(filename, { hostId, hostType, type }) {
      if (type === 'public') {
        return 'https://www.domain.com/' + filename
      } else if (path.extname(hostId) === '.js') {
        return {
          runtime: `window.__assetsPath(${JSON.stringify(filename)})`,
        }
      } else {
        return 'https://cdn.domain.com/assets/' + filename
      }
    },
  },
  // ---cut-after---
}
```

Beachten Sie, dass der übergebene `filename` eine dekodierte URL ist. Gibt die Funktion einen URL-String zurück, sollte dieser ebenfalls dekodiert sein. Vite übernimmt die Kodierung beim Rendern der URLs automatisch. Wird ein Objekt mit `runtime` zurückgegeben, müssen Sie sich bei Bedarf selbst um die Kodierung kümmern, da der Laufzeitcode unverändert ausgegeben wird.

Bei JavaScript-Preload-Abhängigkeiten können `filename` und `hostId` Hash-Platzhalter von Rolldown wie `!~{001}~` enthalten. Behalten Sie diese Platzhalter bei, wenn Sie eine URL oder einen Laufzeitausdruck zurückgeben, der diese Pfade verwendet.
Vite akzeptiert sowohl literale Platzhalter als auch Platzhalter mit prozentkodierten geschweiften Klammern, etwa `!~%7B001%7D~` oder `!~%7b001%7d~`, und löst beide Formen in die endgültigen Hashes auf.
