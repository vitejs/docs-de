# Build-Optionen

Sofern nicht anders angegeben, gelten die Optionen in diesem Abschnitt nur für den Build-Prozess.

## build.target

- **Typ:** `string | string[]`
- **Standard:** `'baseline-widely-available'`
- **Verwandt:** [Browser-Kompatibilität](/guide/build#browser-compatibility)

Browser-Kompatibilitätsziel für das endgültige Bundle. Der Standardwert ist ein spezieller Vite-Wert, `'baseline-widely-available'`, der auf die minimalen Browserversionen abzielt, die mit [Baseline](https://web-platform-dx.github.io/baseline/) Widely Available zu einem für jede Major-Version festgelegten Datum kompatibel sind ([01.01.2026 für diese Major-Version](https://web-platform-dx.github.io/supported-browsers/?widelyAvailableOnDate=2026-01-01)). Konkret sind dies `['chrome111', 'edge111', 'firefox114', 'safari16.4', 'ios16.4']`.

Ein weiterer spezieller Wert ist `'esnext'` - der die Unterstützung nativer dynamischer Importe voraussetzt und nur eine minimale Transpilierung durchführt.

Die Transformierung erfolgt mit Oxc Transformer, und der Wert sollte eine gültige [Oxc Transfomer-Zieloption](https://oxc.rs/docs/guide/usage/transformer/lowering#target) sein. Benutzerdefinierte Ziele können entweder eine ES-Version sein (z.B. `es2015`), ein Browser mit Version (z.B. `chrome58`) oder ein Array von mehreren Zielzeichenketten.

Beachten Sie, dass der Build eine Warnung ausgibt, wenn der Code Funktionen enthält, die von Oxc nicht sicher transpiliert werden können. Weitere Details finden Sie in den [Oxc-Dokumentationen](https://oxc.rs/docs/guide/usage/transformer/lowering#warnings).

## build.modulePreload

- **Typ:** `boolean | { polyfill?: boolean, resolveDependencies?: ResolveModulePreloadDependenciesFn }`
- **Standard:** `{ polyfill: true }`

Standardmäßig wird ein [Modul-Preload-Polyfill](https://guybedford.com/es-module-preloading-integrity#modulepreload-polyfill) automatisch eingefügt. Das Polyfill wird automatisch in das Proxy-Modul jeder `index.html`-Eingabe eingefügt. Wenn der Build so konfiguriert ist, dass eine benutzerdefinierte Eingabe verwendet wird, die nicht HTML ist, über `build.rolldownOptions.input`, ist es notwendig, das Polyfill in Ihrer benutzerdefinierten Eingabe manuell zu importieren:

```js
import 'vite/modulepreload-polyfill'
```

Hinweis: Das Polyfill gilt **nicht** für den [Library-Modus](/guide/build#library-mode). Wenn Sie Browser ohne native Unterstützung für dynamisches Importieren unterstützen müssen, sollten Sie es wahrscheinlich in Ihrer Bibliothek vermeiden.

Das Polyfill kann mit `{ polyfill: false }` deaktiviert werden.

Die Liste der Chunks, die für jedes dynamische Importieren vorab geladen werden sollen, wird von Vite berechnet. Standardmäßig wird ein absoluter Pfad, einschließlich des `base`, verwendet, wenn diese Abhängigkeiten geladen werden. Wenn das `base` relativ ist (`''` oder `'./'`), wird `import.meta.url` zur Laufzeit verwendet, um absolute Pfade zu vermeiden, die vom endgültigen bereitgestellten `base` abhängen.

Es gibt experimentelle Unterstützung für eine fein abgestimmte Kontrolle über die Liste der Abhängigkeiten und deren Pfade mithilfe der `resolveDependencies`-Funktion. [Feedback geben](https://github.com/vitejs/vite/discussions/13841). Es erwartet eine Funktion des Typs `ResolveModulePreloadDependenciesFn`:

```ts
type ResolveModulePreloadDependenciesFn = (
  url: string,
  deps: string[],
  context: {
    hostId: string
    hostType: 'html' | 'js'
  },
) => string[]
```

Die Funktion `resolveDependencies` wird für jeden dynamischen Import mit einer Liste der Chunks aufgerufen, von denen er abhängt, und sie wird auch für jeden Chunk aufgerufen, der in Entry-HTML-Dateien importiert wird. Ein neues dependencies-Array kann mit diesen gefilterten oder weiteren Abhängigkeiten zurückgegeben werden, wobei deren Pfade geändert werden. Die `deps`-Pfade sind relativ zum `build.outDir`. Der Rückgabewert sollte ein relativer Pfad zu `build.outDir` sein.

Bei JavaScript-Hosts wird dieser Callback ausgeführt, bevor Rolldown die Chunk-Hashes berechnet. Pfade können Platzhalter wie `!~{001}~` enthalten, auf die Dateinamenfilter passen können. Behalten Sie die Platzhalter in den zurückgegebenen Pfaden bei, damit Rolldown sie auflösen kann.

```js twoslash
/** @type {import('vite').UserConfig} */
const config = {
  // prettier-ignore
  build: {
    modulePreload: {
      resolveDependencies: (filename, deps, { hostId, hostType }) => {
        return deps.filter(condition)
      },
    },
  },
}
```

Die aufgelösten Abhängigkeitspfade können weiter mithilfe des [Plugin-Hooks `renderBuiltUrl` oder der Konfigurationsoption `experimental.renderBuiltUrl`](../guide/build.md#advanced-base-options) modifiziert werden.

## build.polyfillModulePreload

- **Typ:** `boolean`
- **Standard:** `true`
- **Veraltet:** Verwenden Sie stattdessen `build.modulePreload.polyfill`

Ob automatisch ein [Modul-Preload-Polyfill](https://guybedford.com/es-module-preloading-integrity#modulepreload-polyfill) eingefügt werden soll.

## build.outDir

- **Typ:** `string`
- **Standard:** `dist`

Geben Sie das Ausgabeverzeichnis an (relativ zum [Projektstamm](/guide/#index-html-und-projektstamm)).

## build.assetsDir

- **Typ:** `string`
- **Standard:** `assets`

Geben Sie das Verzeichnis an, unter dem generierte Assets eingebettet werden sollen (relativ zu `build.outDir`). Dies wird nicht im [Library-Modus](/guide/build#library-mode) verwendet.

## build.assetsInlineLimit

- **Typ:** `number` | `((filePath: string, content: Buffer) => boolean | undefined)`
- **Standard:** `4096` (4 KiB)

Importierte oder referenzierte Assets, die kleiner als diese Schwelle sind, werden als base64-URLs eingebettet, um zusätzliche HTTP-Anfragen zu vermeiden. Setzen Sie dies auf `0`, um die Einbettung vollständig zu deaktivieren.

Wenn ein Callback übergeben wird, kann ein boolescher Wert zurückgegeben werden, um ein opt-in oder opt-out zu bewirken. Wenn nichts zurückgegeben wird, dann greift die Standardlogik.

Git LFS-Platzhalter werden automatisch von der Einbettung ausgeschlossen, da sie den Inhalt der Datei, die sie repräsentieren, nicht enthalten.

:::tip HINWEIS
Wenn Sie `build.lib` angeben, wird `build.assetsInlineLimit` ignoriert und Assets werden unabhängig von ihrer Größe oder ob es sich um einen Git LFS-Platzhalter handelt, immer eingebettet.
:::

## build.cssCodeSplit

- **Typ:** `boolean`
- **Standard:** `true`

Aktivieren/Deaktivieren des Aufteilens von CSS-Code. Wenn diese Option aktiviert ist, wird CSS, das in asynchronen JS-Chunks importiert wird, als Chunks beibehalten und zusammen mit dem Chunk abgerufen.

Wenn deaktiviert, wird das gesamte CSS im gesamten Projekt in eine einzelne CSS-Datei extrahiert.

:::tip HINWEIS
Wenn Sie `build.lib` angeben, wird `build.cssCodeSplit` standardmäßig auf `false` gesetzt.
:::

## build.cssTarget

- **Typ:** `string | string[]`
- **Standard:** dasselbe wie [`build.target`](#build-target)

Diese Option ermöglicht es Benutzern, ein anderes Browserziel für die CSS-Minimierung als für die JavaScript-Transpilierung festzulegen.

Es sollte nur verwendet werden, wenn Sie einen nicht-mainstream Browser anvisieren. Ein Beispiel ist der Android WeChat WebView, der die meisten modernen JavaScript-Funktionen unterstützt, aber nicht die [`#RGBA` hexadezimale Farbnotation in CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#rgb_colors). In diesem Fall müssen Sie `build.cssTarget` auf `chrome61` setzen, um zu verhindern, dass Vite `rgba()`-Farben in `#RGBA`-hexadezimale Notationen umwandelt.

Wenn `build.cssMinify` auf `'lightningcss'` steht (Standard), hat diese Option beim Minifizieren Vorrang vor [`css.lightningcss.targets`](./shared-options.md#css-lightningcss).

## build.cssMinify

- **Typ:** `boolean | 'lightningcss' | 'esbuild'`
- **Standard:** `'lightningcss'`, aber `false`, wenn [`build.minify`](#build-minify) für den Client-Build deaktiviert ist

Diese Option ermöglicht es Benutzern, die CSS-Minimierung speziell zu überschreiben, anstatt auf die Standardwerte von `build.minify` zurückzugreifen. Dadurch können Sie die Minimierung für JS und CSS unabhängig voneinander konfigurieren. Vite verwendet standardmäßig [Lightning CSS](https://lightningcss.dev/minification.html), um CSS zu minimieren. Es kann mit [`css.lightningcss`](./shared-options.md#css-lightningcss) konfiguriert werden. Setzen sie die Option auf `'esbuild'`, um esbuild stattdessen zu verwenden.

esbuild muss installiert sein, wenn der Wert `'esbuild'` entspricht.

```sh
npm add -D esbuild
```

## build.sourcemap

- **Typ:** `boolean | 'inline' | 'hidden'`
- **Standard:** `false`

Erzeugen von Produktionsquellekarten. Wenn `true`, wird eine separate Sourcemap-Datei erstellt. Wenn `'inline'`, wird die Sourcemap als Daten-URI an die resultierende Ausgabedatei angehängt. `'hidden'` funktioniert wie `true`, außer dass die entsprechenden Sourcemap-Kommentare in den gebündelten Dateien unterdrückt werden.

## build.chunkImportMap

- **Typ:** `boolean`
- **Standard:** `false`
- **Experimentell**
- **Verwandt:** [Optimierung per Chunk-Import-Map](/guide/features#chunk-import-map-optimization)

Legt fest, ob Import Maps verwendet werden, um die Caching-Effizienz von Chunks zu verbessern.

Beachten Sie, dass diese Option [Unterstützung für `import.meta.resolve`](https://caniuse.com/mdn-javascript_operators_import_meta_resolve) erfordert. Wenn Sie ältere Browser unterstützen müssen, sehen Sie sich [`@vitejs/plugin-legacy`](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) an.

## build.rolldownOptions

- **Typ:** [`RolldownOptions`](https://rolldown.rs/reference/)

Direktes Anpassen des zugrunde liegenden Rolldown-Bündels. Dies entspricht den Optionen, die aus einer Rolldown-Konfigurationsdatei exportiert werden können, und wird mit den internen Rolldown-Optionen von Vite zusammengeführt. Weitere Details finden Sie in den [Rolldown-Optionen-Dokumenten](https://rolldown.rs/reference/).

Vite überschreibt den Rolldown-Standardwert für `preserveEntrySignatures`. Wenn diese Option nicht gesetzt ist, verwendet Vite `false` für reguläre Client-Builds, `'strict'` für Library-Builds und `'allow-extension'` für SSR-Builds.

Statt `build.rolldownOptions.input` wird empfohlen, die Top-Level-Option [`input`](/config/shared-options#input) zu setzen, da sie auch in der Entwicklung verwendet wird. Ist `build.rolldownOptions.input` gesetzt, überschreibt es die Top-Level-Option `input` nur für den Build.

## build.rollupOptions

- **Typ:** `RolldownOptions`
- **Veraltet**

Diese Option ist ein Alias von der `build.rolldownOptions`-Option. Nutzen Sie stattdessen `build.rolldownOptions`.

## build.dynamicImportVarsOptions

- **Typ:** `{ include?: string | RegExp | (string | RegExp)[], exclude?: string | RegExp | (string | RegExp)[] }`
- **Verwandt:** [Dynamisches Importieren](/guide/features#dynamic-import)

Legt fest, ob dynamische Importe mit Variablen transformiert werden sollen.

## build.lib

- **Typ:** `{ entry?: string | string[] | { [entryAlias: string]: string }, name?: string, formats?: ('es' | 'cjs' | 'umd' | 'iife')[], fileName?: string | ((format: ModuleFormat, entryName: string) => string), cssFileName?: string }`
- **Verwandt:** [Library-Modus](/guide/build#library-mode)

Als Bibliothek erstellen. `entry` verwendet standardmäßig die Top-Level-Option [`input`](/config/shared-options#input); eine der beiden ist erforderlich, da die Bibliothek HTML nicht als Eintrag verwenden kann. `name` ist die exponierte globale Variable und erforderlich, wenn `formats` `'umd'` oder `'iife'` enthält. Die Standardformate sind `['es', 'umd']` oder `['es', 'cjs']`, wenn mehrere Einträge verwendet werden.

`fileName` ist der Name der ausgegebenen Paketdatei, der standardmäßig dem `"name"` in `package.json` entspricht. Er kann auch als Funktion definiert werden, die `format` und `entryName` als Argumente übernimmt und den Dateinamen zurückgibt.

Wenn Ihr Paket CSS importiert, kann `cssFileName` verwendet werden, um den Namen der CSS-Datei-Ausgabe anzugeben. Der Standardwert ist derselbe wie `fileName`, wenn dieser als Zeichenfolge festgelegt ist, andernfalls wird ebenfalls auf `name` in `package.json` zurückgegriffen.

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: ['src/main.js'],
      fileName: (format, entryName) => `my-lib-${entryName}.${format}.js`,
      cssFileName: 'my-lib-style',
    },
  },
})
```

## build.license

- **Typ:** `boolean | { fileName?: string }`
- **Standard:** `false`
- **Verwandt:** [Lizenz](/guide/features#license)

Wenn der Wert auf `true` gesetzt ist, wird der Build die Datei `.vite/license.md` erstellen, die alle Lizenzen der gebündelten Abhängigkeiten enthält. 

Wenn `fileName` übergeben wird, wird er für den Lizenzdateinamen verwendet, welcher relativ zum `outDir` ist.

Wenn `fileName` mit `.json` endet, werden die rohen JSON-Metadaten stattdessen generiert und können für die  Weiterverarbeitung verwendet werden. Zum Beispiel:

```json
[
  {
    "name": "dep-1",
    "version": "1.2.3",
    "identifier": "CC0-1.0",
    "text": "CC0 1.0 Universal\n\n..."
  },
  {
    "name": "dep-2",
    "version": "4.5.6",
    "identifier": "MIT",
    "text": "MIT License\n\n..."
  }
]
```

::: tip

Falls Sie die Lizenzdatei im gebauten Code referenzieren möchten, können Sie [`build.rolldownOptions.output.postBanner`](https://rolldown.rs/reference/OutputOptions.postBanner#postbanner) nutzen, um einen Kommentar am Beginn der Dateien einzufügen. Zum Beispiel:

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    license: true,
    rolldownOptions: {
      output: {
        postBanner:
          '/* See licenses of bundled dependencies at https://example.com/license.md */',
      },
    },
  },
})
```

:::

## build.manifest

- **Typ:** `boolean | string`
- **Standard:** `false`
- **Verwandt:** [Backend-Integration](/guide/backend-integration)

Legt fest, ob eine Manifestdatei erstellt werden soll, die eine Zuordnung von nicht gehashten Dateinamen von Assets zu ihren gehashten Versionen enthält, die dann von einem Server-Framework verwendet werden kann, um die richtigen Asset-Links zu rendern.

Wenn der Wert eine Zeichenfolge ist, wird er als Manifestdateipfad relativ zu `build.outDir` verwendet. Bei der Einstellung `true` lautet der Pfad `.vite/manifest.json`.

Falls Sie ein Plugin schreiben und jeden Ausgabechunk oder Asset-bezogene CSS und statische Assets während des Builds inspizieren wollen, können Sie auch die [`viteMetadata`-Output-API für Bündelmetadaten](/guide/api-plugin#output-bundle-metadata) verwenden.

## build.ssrManifest

- **Typ:** `boolean | string`
- **Standard:** `false`
- **Verwandt:** [Server-seitiges Rendern](/guide/ssr)

Legt fest, ob eine SSR-Manifestdatei zur Bestimmung von Stilverknüpfungen und Anweisungen zum Vorladen von Assets in der Produktion generiert werden soll.

Wenn der Wert eine Zeichenfolge ist, wird er als Manifestdateipfad relativ zu `build.outDir` verwendet. Bei der Einstellung `true` lautet der Pfad `.vite/ssr-manifest.json`.

## build.ssr

- **Typ:** `boolean | string`
- **Standard:** `false`
- **Verwandt:** [Server-seitiges Rendern](/guide/ssr)

Erzeugen Sie einen build, der für serverseitiges Rendern (SSR) geeignet ist. Der Wert kann eine Zeichenkette sein, um das SSR-Eingabeziel direkt anzugeben, oder `true`,

was erfordert, dass das SSR-Eingabeziel über [`input`](/config/shared-options#input) oder `build.rolldownOptions.input` festgelegt wird.

## build.emitAssets

- **Typ:** `boolean`
- **Standard:** `false`

Bei Nicht-Client-Builds werden statische Assets nicht ausgegeben, da davon ausgegangen wird, dass sie als Teil des Client-Builds ausgegeben werden. Mit dieser Option können Frameworks die Ausgabe dieser Assets in anderen Build-Umgebungen erzwingen. Es liegt in der Verantwortung des Frameworks, die Assets in einem Post-Build-Schritt zusammenzuführen.


## build.ssrEmitAssets

- **Typ:** `boolean`
- **Standard:** `false`

Während des SSR-Builds werden statische Assets nicht ausgegeben, da davon ausgegangen wird, dass sie als Teil des Client-Builds ausgegeben werden. Mit dieser Option können Frameworks die Ausgabe sowohl im Client- als auch im SSR-Build erzwingen. Es liegt in der Verantwortung des Frameworks, die Assets in einem Post-Build-Schritt zusammenzuführen. Diese Option wird durch `build.emitAssets` ersetzt, sobald die Environment-API stabil ist.

## build.minify

- **Typ:** `boolean | 'oxc' | 'terser' | 'esbuild'`
- **Standard:** 'oxc' für Client-Build, 'false' für SSR-Build

Setzen Sie dies auf `false`, um die Minimierung zu deaktivieren, oder geben Sie den Minimierer an, der verwendet werden soll. Die Standardeinstellung ist [Oxc Minimierer](https://oxc.rs/docs/guide/usage/minifier), das 30 ~ 90x schneller als terser ist und nur eine 0,5 ~ 2% schlechtere Komprimierung bietet. [Benchmarks](https://github.com/privatenumber/minification-benchmarks)

`build.minify: 'esbuild'` ist veraltet und wird in der Zukunft entfernt.

Beachten Sie, dass die Option `build.minify` keine Leerzeichen minimiert, wenn das Format `'es'` im Lib-Modus verwendet wird, da es reine Anmerkungen entfernt und Tree-Shaking bricht.

esbuild oder Terser müssen installiert sein, wenn der Wert auf `'esbuild'` oder `'terser'` gesetzt ist.

```sh
npm add -D esbuild
npm add -D terser
```

## build.terserOptions

- **Typ:** `TerserOptions`

Zusätzliche [Minimierungsoptionen](https://terser.org/docs/api-reference#minify-options), die an Terser übergeben werden sollen.

Darüber hinaus können Sie auch die Option `maxWorkers: number` übergeben, um die maximale Anzahl der zu erzeugenden Worker anzugeben. Der Standardwert ist die Anzahl der CPUs - 1.

## build.write

- **Typ:** `boolean`
- **Standard:** `true`

Setzen Sie dies auf `false`, um das Bündel nicht auf die Festplatte zu schreiben. Dies wird hauptsächlich bei [programmatischen `build()`-Aufrufen](/guide/api-javascript#build) verwendet, bei denen das Bündel vor dem Schreiben auf die Festplatte weiterverarbeitet werden muss.

## build.emptyOutDir

- **Typ:** `boolean`
- **Standard:** `true`, wenn `outDir` im `root` liegt

Standardmäßig leert Vite das `outDir` beim Build, wenn es sich im Projektstamm befindet. Es wird eine Warnung ausgegeben, wenn `outDir` außerhalb des `root` liegt, um das versehentliche Löschen wichtiger Dateien zu vermeiden. Sie können diese Option explizit setzen, um die Warnung zu unterdrücken. Dies ist auch über die Befehlszeile als `--emptyOutDir` verfügbar.

## build.copyPublicDir

- **Typ:** `boolean`
- **Standard:** `true`

Standardmäßig kopiert Vite Dateien aus dem `publicDir` in das `outDir` beim Build. Setzen Sie dies auf `false`, um dies zu deaktivieren.

## build.reportCompressedSize

- **Typ:** `boolean`
- **Standard:** `true`

Aktivieren/Deaktivieren der Berichterstellung über die Größe der gzip-komprimierten Dateien. Das Komprimieren großer Ausgabedateien kann langsam sein, daher kann das Deaktivieren dieser Option die Build-Leistung für große Projekte erhöhen.

## build.chunkSizeWarningLimit

- **Typ:** `number`
- **Standard:** `500`

Begrenzung für die Größe von Chunk-Warnungen (in kB). Sie wird mit der unkomprimierten Chunk-Größe verglichen, da die [JavaScript-Größe selbst mit der Ausführungszeit zusammenhängt](https://v8.dev/blog/cost-of-javascript-2019).

## build.watch

- **Typ:** [`WatcherOptions`](https://rolldown.rs/reference/InputOptions.watch)`| null`
- **Standard:** `null`

Setzen Sie dies auf `{}`, um den Rolldown-Watcher zu aktivieren. Dies wird hauptsächlich in Fällen verwendet, die Build-only-Plugins oder Integrationsprozesse involvieren.

::: warning Verwendung von Vite unter WSL2

Es gibt Fälle, in denen das Dateisystem-Watching nicht mit WSL2 funktioniert. Weitere Details finden Sie unter [`server.watch`](./server-options.md#server-watch).

:::
