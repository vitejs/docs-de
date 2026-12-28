# Gemeinsame Optionen

Sofern nicht anders angegeben, gelten die Optionen in diesem Abschnitt für alle Dev-, Build- und Preview-Versionen.

## root

- **Typ:** `string`
- **Standard:** `process.cwd()`

Projektstammverzeichnis (wo `index.html` sich befindet). Kann ein absoluter Pfad oder ein Pfad relativ zum aktuellen Arbeitsverzeichnis sein.

Siehe [Projektstamm](/guide/#index-html-and-project-root) für weitere Details.

## base

- **Typ:** `string`
- **Standard:** `/`
- **Verwandt:** [`server.origin`](/config/server-options.md#server-origin)

Öffentlicher Basispfad bei der Ausführung in Entwicklung oder Produktion. Gültige Werte sind:

- Absoluter URL-Pfadname, z.B. `/foo/`
- Vollständige URL, z. B. `https://bar.com/foo/` (Der Ursprungsteil wird in der Entwicklung nicht verwendet, daher ist der Wert derselbe wie `/foo/`)
- Leere Zeichenfolge oder `./` (für eingebettete Bereitstellung)

Siehe [Öffentlicher Basispfad](/guide/build#public-base-path) für weitere Details.

## Modus

- **Typ:** `string`
- **Standard:** `'development'` für die Ausführung, `'production'` für den Build

Die Angabe in der Konfiguration überschreibt den Standardmodus für **Ausführung und Build**. Dieser Wert kann auch über die Befehlszeile mit der Option `--mode` überschrieben werden.

Siehe [Umgebungsvariablen und Modi](/guide/env-and-mode) für weitere Details.

## input <NonInheritBadge />

- **Typ:** `string | string[] | { [entryAlias: string]: string }`

Einstiegspunkte Ihrer Anwendung, aufgelöst relativ zum Projekt-Root. Dient als Standardwert für [`build.rolldownOptions.input`](/config/build-options#build-rolldownoptions), [`build.lib.entry`](/config/build-options#build-lib), [`build.ssr`](/config/build-options#build-ssr) (falls `true`) und [`optimizeDeps.entries`](/config/dep-optimization-options#optimizedeps-entries), sofern diese nicht explizit gesetzt sind.

Das ist nützlich, wenn Ihre Anwendung keinen `index.html`-Einstieg verwendet: So müssen Sie den Einstieg nur einmal angeben, statt ihn in den oben genannten Optionen zu wiederholen.

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  input: 'src/main.ts',
})
```

## definieren

- **Typ:** `Record<string, string>`

Definieren von globalen Konstantenersatzwerten. Einträge werden während der Entwicklung als Globals definiert und während des Builds statisch ersetzt.

Vite verwendet [Oxcs Definitionsfunktion](https://oxc.rs/docs/guide/usage/transformer/global-variable-replacement#define), um Ersetzungen durchzuführen, daher müssen Wertausdrücke eine Zeichenkette sein, die einen JSON-serialisierbaren Wert (null, boolesch, Zahl, Zeichenkette, Array oder Objekt) oder einen einzelnen Bezeichner enthält. Bei Werten, die keine Strings sind, konvertiert Vite sie automatisch mit `JSON.stringify` in einen String.

**Beispiel:**

```js
export default defineConfig({
  define: {
    __APP_VERSION__: JSON.stringify('v1.0.0'),
    __API_URL__: 'window.__backend_api_url',
  },
})
```

:::tip HINWEIS
Für TypeScript-Benutzer stellen Sie sicher, dass Sie die Typerklärungen in der Datei `vite-env.d.ts` hinzufügen, um Typprüfungen und Intellisense zu erhalten.

Beispiel:

```ts
// vite-env.d.ts
declare const __APP_VERSION__: string
```

:::

## Plugins

- **Typ:** `(Plugin | Plugin[] | Promise<Plugin | Plugin[]>)[]`

Array von Plugins zur Verwendung. Falsche Plugins werden ignoriert, und Arrays von Plugins werden abgeflacht. Wenn ein Versprechen zurückgegeben wird, wird es vor der Ausführung aufgelöst. Siehe [Plugin-API](/guide/api-plugin) für weitere Details zu Vite-Plugins.

## publicDir

- **Typ:** `string | false`
- **Standard:** `"public"`

Verzeichnis zur Bereitstellung von einfachen statischen Assets. Dateien in diesem Verzeichnis werden während der Entwicklung unter `/` bereitgestellt und während des Builds in das Stammverzeichnis von `outDir` kopiert und immer unverändert bereitgestellt oder kopiert. Der Wert kann entweder ein absoluter Dateisystempfad oder ein Pfad relativ zum Projektstamm sein.

Die Definition von `publicDir` als `false` deaktiviert diese Funktion.

Siehe [Das `public`-Verzeichnis](/guide/assets#the-public-directory) für weitere Details.

## cacheDir

- **Typ:** `string`
- **Standard:** `"node_modules/.vite"`

Verzeichnis zur Speicherung von Cache-Dateien. Dateien in diesem Verzeichnis sind vorab gebündelte Abhängigkeiten oder einige andere von Vite generierte Cache-Dateien, die die Leistung verbessern können. Sie können die Flagge `--force` verwenden oder das Verzeichnis manuell löschen, um die Cache-Dateien neu zu generieren. Der Wert kann entweder ein absoluter Dateisystempfad oder ein Pfad relativ zum Projektstamm sein. Standardmäßig auf `.vite`, wenn keine `package.json` erkannt wird.

## resolve.alias

- **Typ:**
  `Record<string, string> | Array<{ find: string | RegExp, replacement: string }>`

Definiert Aliasse, welche Werte in `import`- oder `require`-Statements ersetzen. Die Funktionsweise ähnelt [`@rollup/plugin-alias`](https://github.com/rollup/plugins/tree/master/packages/alias).

Die Reihenfolge der Einträge ist wichtig, da zuerst definierte Regeln auch zuerst angewendet werden.

Beim Aliasieren von Dateisystempfaden sollten immer absolute Pfade verwendet werden. Relative Alias-Werte werden wie angegeben verwendet und nicht in Dateisystempfade aufgelöst.

Fortgeschrittene benutzerdefinierte Auflösung kann über [Plugins](/guide/api-plugin) erreicht werden.

::: warning Verwendung mit SSR
Wenn Sie Aliase für [SSR-externe Abhängigkeiten](/guide/ssr.md#ssr-externals) konfiguriert haben, möchten Sie möglicherweise die tatsächlichen `node_modules`-Pakete als Alias festlegen. Sowohl [Yarn](https://classic.yarnpkg.com/en/docs/cli/add/#toc-yarn-add-alias) als auch [pnpm](https://pnpm.io/aliases/) unterstützen das Aliasieren über das Präfix `npm:`.
:::

### Objektformat (`Record<string, string>`)

Das Objektformat ermöglicht die Spezifizierung eines Alias als Schlüssel und den dazugehörigen Wert als tatsächlichen Import-Wert. Zum Beispiel:

```js
resolve: {
  alias: {
    utils: '../../../utils',
    'batman-1.0.0': './joker-1.5.0'
  }
}
```

### Arrayformat (`Array<{ find: string | RegExp, replacement: string }>`)

Das Arrayformat erlaubt die Spezifizierung eines Alias als Objekt, welches nützlich für komplexe Schlüssel-Wert-Paare sein kann.

```js
resolve: {
  alias: [
    { find: 'utils', replacement: '../../../utils' },
    { find: 'batman-1.0.0', replacement: './joker-1.5.0' },
  ]
}
```

Wenn `find` ein regulärer Ausdruck ist, kann die `replacement`-Option [Ersetzungsmuster](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace#specifying_a_string_as_the_replacement) verwenden, wie `$1`. Um beispielsweise Erweiterungen mit einer anderen zu entfernen, kann folgendes Muster verwendet werden:

```js
{ find:/^(.*)\.js$/, replacement: '$1.alias' }
```

## resolve.dedupe

- **Typ:** `string[]`

Wenn Sie kopierte Kopien derselben Abhängigkeit in Ihrer App haben (wahrscheinlich aufgrund des Hoistings oder verknüpfter Pakete in Monorepos), verwenden Sie diese Option, um Vite dazu zu zwingen, aufgelistete Abhängigkeiten immer auf dieselbe Kopie (aus dem Projektstamm) zu lösen.

:::warning SSR + ESM
Für SSR-Builds funktioniert die Deduplizierung für ESM-Build-Ausgaben, die von `build.rolldownOptions.output` konfiguriert sind, nicht. Ein Workaround besteht darin, CJS-Build-Ausgaben zu verwenden, bis ESM eine bessere Plugin-Unterstützung für die Modulladung hat.
:::

## resolve.conditions <NonInheritBadge />

- **Typ:** `string[]`
- **Standard:** `['module', 'browser', 'development|production']` (`defaultClientConditions`)

Zusätzliche erlaubte Bedingungen bei der Auflösung von [bedingten Exports](https://nodejs.org/api/packages.html#packages_conditional_exports) aus einem Paket.

Ein Paket mit bedingten Exports kann das folgende `exports`-Feld in seiner `package.json` haben:

```json
{
  "exports": {
    ".": {
      "import": "./index.mjs",
      "require": "./index.js"
    }
  }
}
```

Hier sind `import` und `require` "Bedingungen". Bedingungen können verschachtelt sein und sollten von am spezifischsten bis am wenigsten spezifisch angegeben werden.

`development|production` ist ein spezieller Wert, der je nach dem Wert von `process.env.NODE_ENV` durch `production` oder `development` ersetzt wird. Er wird durch `production` ersetzt, wenn `process.env.NODE_ENV === 'production'` ist, und andernfalls durch `development`.

Beachten Sie, dass die Bedingungen `import`, `require` und `default` immer angewendet werden, wenn die Anforderungen erfüllt sind.

Außerdem wird die `style`-Bedingung angewendet, wenn Style-Importe aufgelöst werden, z. B. `@import 'my-library'`. Bei CSS-Pre-Prozessoren werden deren Bedingungen ebenfalls angewendet, das heißt `sass` für Sass und `less` für Less.

## resolve.mainFields <NonInheritBadge />

- **Typ:** `string[]`
- **Standard:** `['browser', 'module', 'jsnext:main', 'jsnext']` (`defaultClientMainFields`)

Liste der Felder in `package.json`, die bei der Auflösung des Einstiegspunktes eines Pakets zu versuchen sind. Beachten Sie, dass dies einen geringeren Vorrang hat als bedingte Exporte, die aus dem Feld `exports` aufgelöst werden: Wenn ein Einstiegspunkt erfolgreich aus `exports` aufgelöst wird, wird das Hauptfeld ignoriert.

## resolve.extensions

- **Typ:** `string[]`
- **Standard:** `['.mjs', '.js', '.mts', '.ts', '.jsx', '.tsx', '.json']`

Liste der Dateierweiterungen, die für Importe ohne Erweiterungen ausprobiert werden sollen. Beachten Sie, dass es **NICHT** empfohlen wird, Erweiterungen für benutzerdefinierte Importtypen (z. B. `.vue`) auszulassen, da dies die Unterstützung in der IDE und der Typprüfung stören kann.

## resolve.preserveSymlinks

- **Typ:** `boolean`
- **Standard:** `false`

Durch Aktivieren dieser Einstellung bestimmt Vite die Dateiidentität anhand des ursprünglichen Dateipfads (d. h. des Pfads ohne das Folgen von Symbolischen Links), anstelle des realen Dateipfads (d. h. des Pfads nach dem Folgen von Symbolischen Links).

- **Verwandt:** [esbuild#preserve-symlinks](https://esbuild.github.io/api/#preserve-symlinks), [webpack#resolve.symlinks](https://webpack.js.org/configuration/resolve/#resolvesymlinks)

## resolve.tsconfigPaths

- **Typ:** `boolean`
- **Standard:** `false`

Aktiviert die Funktion der `tsconfig` zur Pfadauflösung. Die Option `paths` in der `tsconfig.json` wird genutzt, um Importe aufzulösen. Siehe [Funktionen](/guide/features.md#paths) für mehr Details.

`paths` gilt nur für Dateien, die eine `tsconfig.json` über ihre Felder `files` oder `include` erfasst. Dateien mit Nicht-JS-Endungen sollten dort explizit aufgeführt werden, da ein einfaches `"src"`- oder `"**/*"`-`include` – in Übereinstimmung mit dem Verhalten von TypeScript – nur TS-/JS-Endungen erfasst. Um zum Beispiel einen `paths`-Alias in einer CSS-Datei zu verwenden (etwa `@import '@/foo.css'`), führen Sie diese Dateien in `files` auf oder ergänzen `include` um eine explizite Endung:

```json [tsconfig.json]
{
  "include": ["src", "src/**/*.css", "src/**/*.scss"]
}
```

::: warning Less wird nicht unterstützt
`resolve.tsconfigPaths` greift nicht innerhalb von `.less`-Dateien. Less übergibt Vite nur das Verzeichnis der importierenden Datei, nicht die Datei selbst, sodass Vite die passende `tsconfig.json` nicht finden kann. Verwenden Sie für `@import` in Less einen relativen Pfad oder [`resolve.alias`](#resolve-alias).
:::


## html.cspNonce

- **Typ:** `string`
- **Verwandt:** [Content Security Policy (CSP)](/guide/features#content-security-policy-csp)

Ein Platzhalter für einen Nonce-Wert, der bei der Generierung von Skript-/Style-Tags verwendet wird. Durch Festlegen dieses Werts wird auch ein Meta-Tag mit Nonce-Wert generiert.

## html.additionalAssetSources

- **Typ:** `Record<string, HtmlAssetSource>`

```ts
interface HtmlAssetSource {
  srcAttributes?: string[]
  srcsetAttributes?: string[]
  filter?: (data: {
    key: string
    value: string
    attributes: Record<string, string>
  }) => boolean
}
```

Legt zusätzliche HTML-Elemente und -Attribute fest, die als Asset-Quellen behandelt werden sollen. Dies erweitert die integrierte Liste, die Standardelemente wie `<img src>`, `<video src>`, `<link href>` usw. enthält.

Das ist nützlich, wenn Sie eigene Web Components oder nicht standardisierte Attribute (wie `data-*`) verwenden, die auf Assets verweisen.

**Beispiel:**

```js
export default defineConfig({
  html: {
    additionalAssetSources: {
      // Eigene Web Component
      'html-import': { srcAttributes: ['src'] },
      // data-*-Attribute zu einem bestehenden Element hinzufügen
      img: { srcAttributes: ['data-src-dark', 'data-src-light'] },
      // Im srcset-Format
      'my-picture': { srcsetAttributes: ['data-srcset'] },
      // Mit Filterfunktion
      'my-component': {
        srcAttributes: ['asset'],
        filter: ({ attributes }) => attributes.type === 'image',
      },
    },
  },
})
```

## css.modules

- **Typ:**

  ```ts
  interface CSSModulesOptions {
    getJSON?: (
      cssFileName: string,
      json: Record<string, string>,
      outputFileName: string,
    ) => void
    scopeBehaviour?: 'global' | 'local'
    globalModulePaths?: RegExp[]
    exportGlobals?: boolean
    generateScopedName?:
      | string
      | ((name: string, filename: string, css: string) => string)
    hashPrefix?: string
    /**
     * default: undefined
     */
    localsConvention?:
      | 'camelCase'
      | 'camelCaseOnly'
      | 'dashes'
      | 'dashesOnly'
      | ((
          originalClassName: string,
          generatedClassName: string,
          inputFile: string,
        ) => string)
  }
  ```

Konfigurieren Sie das Verhalten von CSS-Modulen. Die Optionen werden an [postcss-modules](https://github.com/css-modules/postcss-modules) übergeben.

Diese Option hat keine Auswirkungen, wenn [Lightning CSS](../guide/features.md#lightning-css) verwendet wird. Wenn aktiviert, sollte [`css.lightningcss.cssModules`](https://lightningcss.dev/css-modules.html) verwendet werden.

## css.postcss

- **Typ:** `string | (postcss.ProcessOptions & { plugins?: postcss.AcceptedPlugin[] })`

Inline-PostCSS-Konfiguration oder ein benutzerdefiniertes Verzeichnis zum Suchen der PostCSS-Konfiguration (Standard ist das Projektstammverzeichnis).

Für die Inline-PostCSS-Konfiguration wird dasselbe Format wie `postcss.config.js` erwartet. Für die `plugins`-Eigenschaft kann nur das [Array-Format](https://github.com/postcss/postcss-load-config/blob/main/README.md#array) verwendet werden.

Die Suche erfolgt mit [postcss-load-config](https://github.com/postcss/postcss-load-config) und nur die unterstützten Konfigurationsdateinamen werden geladen. Konfigurationsdateien außerhalb des Stammverzeichnisses des Arbeitsbereichs (oder des [Projekt-Stammverzeichnisses](/guide/#index-html-and-project-root), wenn kein Arbeitsbereich gefunden wird) werden standardmäßig nicht durchsucht. Sie können bei Bedarf einen benutzerdefinierten Pfad außerhalb des Stammverzeichnisses angeben, um stattdessen die spezifische Konfigurationsdatei zu laden.

Hinweis: Wenn eine Inline-Konfiguration bereitgestellt wird, sucht Vite nicht nach anderen PostCSS-Konfigurationsquellen.

## css.preprocessorOptions

- **Typ:** `Record<string, object>`

Geben Sie Optionen an, die an CSS-Präprozessoren übergeben werden sollen. Die Dateierweiterungen werden als Schlüssel für die Optionen verwendet. Die unterstützten Optionen für jeden Präprozessor finden Sie in der jeweiligen Dokumentation:

- `sass`/`scss`:
  - Nutzt `sass-embedded`, falls es installiert ist. Ansonsten wird `sass` verwendet. Für die höchste Performanz empfehlen wir, das Paket `sass-embedded` zu installieren.
  - [Optionen (modern)](https://sass-lang.com/documentation/js-api/interfaces/stringoptions/)
- `less`: [Optionen](https://lesscss.org/usage/#less-options).
- `styl`/`stylus`: Nur [`define`](https://stylus-lang.com/docs/js.html#define-name-node) wird unterstützt, das als Objekt übergeben werden kann.

**Beispiel:**

```js
export default defineConfig({
  css: {
    preprocessorOptions: {
      less: {
        math: 'parens-division',
      },
      styl: {
        define: {
          $specialColor: new stylus.nodes.RGBA(51, 197, 255, 1),
        },
      },
      scss: {
        api: 'modern-compiler', // or "modern"
        importers: [
          // ...
        ],
      },
    },
  },
})
```

### css.preprocessorOptions[extension].additionalData

- **Typ:** `string | ((source: string, filename: string) => (string | { content: string; map?: SourceMap }))`

Diese Option kann verwendet werden, um zusätzlichen Code für jeden Stil-Inhalt einzufügen. Beachten Sie, dass, wenn Sie tatsächliche Stile und nicht nur Variablen einfügen, diese Stile im endgültigen Paket dupliziert werden.

**Beispiel:**

```js
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `$injectedColor: orange;`,
      },
    },
  },
})
```

::: tip Import von Dateien
Da derselbe Code vor Dateien in verschiedenen Verzeichnissen eingefügt wird, werden relative Pfade nicht korrekt aufgelöst. Verwenden Sie stattdessen absolute Pfade oder [Aliase](#resolve-alias).
:::

## css.preprocessorMaxWorkers

- **Typ:** `number | true`
- **Standard:** `true`

Spezifiziert die maximale Anzahl an Threads, die CSS-Präprozessoren verwenden können. `true` beschreibt die Anzahl der CPUs `- 1`. Wenn der Wert auf `0` gesetzt wird, erstellt Vite keine Worker und die Präprozessoren werden im Haupt-Thread ausgeführt.

Abhängig von den Präprozessor-Optionen, führt Vite den Präprozessor auf dem Haupt-Thread aus, auch wenn diese Option nicht auf `0` gesetzt ist.

## dev.sourcemap

- **Experimentell:** [Feedback zu `dev.sourcemap.css` geben](https://github.com/vitejs/vite/discussions/13845)
- **Typ:** `boolean | { js?: boolean; css?: boolean }`
- **Standard:** `{ js: true, css: false }`

Definiert, ob Sourcemaps während der Entwicklung aktiviert werden sollen.

Wird `dev.sourcemap` auf einen `boolean` gesetzt, gilt dieser Wert sowohl für JS als auch für CSS.

## css.transformer

- **Experimentell:** [Feedback geben](https://github.com/vitejs/vite/discussions/13835)
- **Typ:** `'postcss' | 'lightningcss'`
- **Standard:** `'postcss'`

Wählt die für die CSS-Verarbeitung verwendete Engine aus. Weitere Informationen finden Sie unter [Lightning CSS](../guide/features.md#lightning-css).

::: info `@import` duplizieren
Beachten Sie, dass `postcss` (`postcss-import`) derzeit ein anderes Verhalten mit duplizierten `@import` von Browsern aufweist. Siehe [postcss/postcss-import#462](https://github.com/postcss/postcss-import/issues/462).
:::

## css.lightningcss

- **Experimentell:** [Feedback geben](https://github.com/vitejs/vite/discussions/13835)
- **Typ:**

```js
import type {
  CSSModulesConfig,
  Drafts,
  Features,
  NonStandard,
  PseudoClasses,
  Targets,
} from 'lightningcss'
```

```js
{
  targets?: Targets
  include?: Features
  exclude?: Features
  drafts?: Drafts
  nonStandard?: NonStandard
  pseudoClasses?: PseudoClasses
  unusedSymbols?: string[]
  cssModules?: CSSModulesConfig,
  // ...
}
```

Konfigurieren Sie Lightning CSS. Die vollständigen Transformationsoptionen finden Sie im [Lightning CSS-Repo](https://github.com/parcel-bundler/lightningcss/blob/master/node/index.d.ts).

## json.namedExports

- **Typ:** `boolean`
- **Standard:** `true`

Definiert, ob benannte Imports aus `.json`-Dateien unterstützt werden sollen.

Wenn Import-Attribute aktiviert sind, stellen Imports mit `with { type: 'json' }` unabhängig von dieser Einstellung nur den Default-Export bereit.

## json.stringify

- **Typ:** `boolean | 'auto'`
- **Standard:** `'auto'`

Wenn auf `true` gesetzt, wird importiertes JSON in `export default JSON.parse("...")` umgewandelt, was wesentlich performanter ist als Objektliterale, insbesondere wenn die JSON-Datei groß ist.

Bei der Einstellung `'auto'` werden die Daten nur dann stringifiziert, wenn [die Daten größer als 10kB sind](https://v8.dev/blog/cost-of-javascript-2019#json:~:text=A%20good%20rule%20of%20thumb%20is%20to%20apply%20this%20technique%20for%20objects%20of%2010%20kB%20or%20larger).

## oxc

- **Typ:** `OxcOptions | false`

`OxcOptions` erweitert [die Transformationsoptionen von Oxc](https://oxc.rs/docs/guide/usage/transformer). Der häufigste Anwendungsfall ist die Anpassung von JSX:

```js
export default defineConfig({
  oxc: {
    jsx: {
      runtime: 'classic',
      pragma: 'h',
      pragmaFrag: 'Fragment',
    },
  },
})
```

Standardmäßig wird die Transformation von Oxc auf Dateien mit den Erweiterungen `ts`, `jsx` und `tsx` angewendet. Sie können dies mit `oxc.include` und `oxc.exclude` anpassen, die eine Regex, ein [picomatch-Muster](https://github.com/micromatch/picomatch#globbing-features) oder ein Array davon sein können.

Darüber hinaus können Sie auch `oxc.jsxInject` verwenden, um automatisch JSX-Helper-Imports für jede von Oxc transformierte Datei einzufügen:

```js
export default defineConfig({
  oxc: {
    jsxInject: `import React from 'react'`,
  },
})
```

Auf `false` setzen, um die Oxc-Transformation zu deaktivieren.

## esbuild

- **Typ:** `ESBuildOptions | false`
- **Veraltet**

Diese Option wird intern zu `oxc` konvertiert. Verwenden Sie stattdessen die `oxc`-Option.

## assetsInclude

- **Typ:** `string | RegExp | (string | RegExp)[]`
- **Verwandt:** [Behandlung statischer Assets](/guide/assets)

Geben Sie zusätzliche [picomatch-Muster](https://github.com/micromatch/picomatch#globbing-features) an, die als statische Assets behandelt werden sollen, damit:

- Sie aus der Plugin-Transformationspipeline ausgeschlossen werden, wenn sie aus HTML referenziert oder direkt über `fetch` oder XHR angefordert werden.

- Beim Importieren aus JS wird ihre aufgelöste URL-Zeichenfolge zurückgegeben (dies kann überschrieben werden, wenn Sie ein Plugin mit `enforce: 'pre'` haben, um den Asset-Typ anders zu behandeln).

Die eingebauten Asset-Typenliste finden Sie [hier](https://github.com/vitejs/vite/blob/main/packages/vite/src/node/constants.ts).

**Beispiel:**

```js
export default defineConfig({
  assetsInclude: ['**/*.gltf'],
})
```

## logLevel

- **Typ:** `'info' | 'warn' | 'error' | 'silent'`

Passen Sie die Konsolenausgabe an. Standardmäßig ist dies auf `'info'` gesetzt.

## customLogger

- **Typ:**

  ```ts
  interface Logger {
    info(msg: string, options?: LogOptions): void
    warn(msg: string, options?: LogOptions): void
    warnOnce(msg: string, options?: LogOptions): void
    error(msg: string, options?: LogErrorOptions): void
    clearScreen(type: LogType): void
    hasErrorLogged(error: Error | RollupError): boolean
    hasWarned: boolean
  }
  ```

Verwenden Sie einen benutzerdefinierten Logger, um Nachrichten zu protokollieren. Sie können die `createLogger`-API von Vite verwenden, um den Standard-Logger zu erhalten und ihn anpassen, um beispielsweise die Nachricht zu ändern oder bestimmte Warnungen auszufiltern.

```js
import { createLogger, defineConfig } from 'vite'

const logger = createLogger()
const loggerWarn = logger.warn

logger.warn = (msg, options) => {
  // Ignore empty CSS files warning
  if (msg.includes('vite:css') && msg.includes(' is empty')) return
  loggerWarn(msg, options)
}

export default defineConfig({
  customLogger: logger,
})
```

## clearScreen

- **Typ:** `boolean`
- **Standard:** `true`

Legen Sie fest, ob der Konsolenbildschirm bei jedem Neustart gelöscht werden soll. Wenn Sie dieses Verhalten deaktivieren möchten, setzen Sie es auf `false`.

## envDir

- **Typ:** `string | false`
- **Standard:** `root`

Das Verzeichnis, aus dem die `.env`-Dateien geladen werden. Kann ein absoluter Pfad oder ein Pfad relativ zum Projektstammverzeichnis sein. `false` deaktiviert das Laden der `.env`-Datei.

Weitere Informationen zu Umgebungsdateien finden Sie [hier](/guide/env-and-mode#env-files).

## envPrefix

- **Typ:** `string | string[]`
- **Standard:** `VITE_`

Umgebungsvariablen, die mit `envPrefix` beginnen, werden über `import.meta.env` in Ihrem Client-Quellcode freigegeben.

:::warning SICHERHEITSHINWEISE
`envPrefix` sollte nicht als `''` festgelegt werden, da dies alle Ihre Umgebungsvariablen freigibt und unerwartetes Lecken sensibler Informationen verursachen kann. Vite gibt einen Fehler aus, wenn `''` erkannt wird.

Wenn Sie eine nicht vorab festgelegte Variable freigeben möchten, können Sie [define](#define) verwenden, um sie freizugeben:

```js
define: {
  'import.meta.env.ENV_VARIABLE': JSON.stringify(process.env.ENV_VARIABLE)
}
```

:::

## appType

- **Typ:** `'spa' | 'mpa' | 'custom'`
- **Standard:** `'spa'`

Ob Ihre Anwendung eine Single Page Application (SPA), eine [Multi Page Application (MPA)](../guide/build#multi-page-app) oder eine benutzerdefinierte Anwendung (SSR und Frameworks mit benutzerdefinierter HTML-Behandlung) ist:

- `'spa'`: HTML-Middleware einschließen und SPA-Fallback verwenden. Konfigurieren Sie [sirv](https://github.com/lukeed/sirv) mit `single: true` in der Vorschau.
- `'mpa'`: HTML-Middleware einschließen
- `'custom'`: Keine HTML-Middleware einschließen

Weitere Informationen finden Sie im [SSR-Handbuch von Vite](/guide/ssr#vite-cli). Verwandt: [`server.middlewareMode`](./server-options#server-middlewaremode).

## devtools

- **Experimentell:** [Geben Sie Feedback](https://github.com/vitejs/devtools/discussions)
- **Typ:** `boolean` | `DevToolsConfig`
- **Standard:** `false`

Aktivieren Sie die DevTools-Integration, um den Dev-Server zu untersuchen und Builds zu analysieren.
Stellen Sie sicher, dass `@vitejs/devtools` als Abhängigkeit installiert ist. Installieren Sie `@vitejs/devtools-vite`, um den Vite-Dev-Server zu untersuchen, und `@vitejs/devtools-rolldown`, um die Build-Analyse zu aktivieren. DevTools läuft standardmäßig sowohl für `serve` als auch für `build`; verwenden Sie `apply`, um es auf einen der beiden Befehle zu beschränken.

Die `config`-Hooks von Plugins können die Option `devtools` nicht ändern. Setzen Sie sie stattdessen in der Benutzerkonfiguration.

Sofern installiert, stellt `@vitejs/devtools` die Typdefinitionen für diese Option bereit:

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  devtools: {
    apply: 'serve',
  },
})
```

Weitere Details finden Sie unter [Vite DevTools](https://github.com/vitejs/devtools).

## tsconfig

- **Typ:** `string`

Pfad zur TypeScript-Konfigurationsdatei, die von Vite verwendet wird. Relative Pfade werden ausgehend vom Projekt-[`root`](#root) aufgelöst.

Wenn diese Option nicht gesetzt ist, ermittelt Vite für jede Datei die nächstgelegene passende `tsconfig.json`. Siehe [TypeScript Compiler-Optionen](/guide/features#typescript-compiler-options) für weitere Details.

::: warning Automatische Ermittlung bevorzugen
Von dieser Option wird abgeraten, da sie Vites dateibezogene tsconfig-Ermittlung überschreibt, die auf den TypeScript-Language-Server abgestimmt ist. Platzieren Sie stattdessen eine `tsconfig.json` in der Nähe der Dateien, die sie konfiguriert, und verwenden Sie für Multi-Projekt-Setups TypeScript-[`references`](https://www.typescriptlang.org/tsconfig/#references).

Wenn Sie Importe umleiten möchten, verwenden Sie lieber [`resolve.alias`](#resolve-alias) oder die Felder `imports` und `exports` in der `package.json`, anstatt eine tsconfig allein wegen [`compilerOptions.paths`](https://www.typescriptlang.org/tsconfig/#paths) auszuwählen. Verwenden Sie diese Option nur, wenn die automatische Ermittlung die beabsichtigte Konfiguration nicht erkennen kann.
:::

## future

- **Typ:** `Record<string, 'warn' | undefined>`
- **Verwandt:** [Breaking Changes](/changes/)

Aktivieren Sie zukünftige grundlegende Änderungen, um eine reibungslose Migration zur nächsten Hauptversion von Vite vorzubereiten. Die Liste kann jederzeit aktualisiert, ergänzt oder gekürzt werden, wenn neue Funktionen entwickelt werden.

Weitere Informationen zu den möglichen Optionen finden Sie auf der Seite [Grundlegende Änderungen](/changes/).
