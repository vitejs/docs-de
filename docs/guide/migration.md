# Migration von v7

Wenn Sie von `rolldown-vite` migrieren, der technischen Vorschauversion von Rolldown, die Vite für v6 und v7 integriert, gelten nur die Abschnitte, deren Titel das Element <Badge text="NRV" type="warning" /> enthalten.

## Änderung des Standard-Browserziels [<Badge text="NRV" type="warning" />](#migration-from-v7)

Der Standardwert für `build.target`, `'baseline-widely-available'`, wurde auf einen neueren Browser aktualisiert.

- Chrome 107 → 111
- Edge 107 → 111
- Firefox 104 → 114
- Safari 16.0 → 16.4

Diese Browserversionen entsprechen den [Baseline Widely Available](https://web-platform-dx.github.io/baseline/)-Funktionsumfängen zum Stand vom 01.01.2026. Mit anderen Worten: Sie wurden alle ungefähr vor zweieinhalb Jahren veröffentlicht.

## Rolldown

Vite 8 verwendet [Rolldown](https://rolldown.rs/) und [Oxc](https://oxc.rs/)-basierte Tools anstelle von [esbuild](https://esbuild.github.io/) und [Rollup](https://rollupjs.org/).

### Schrittweise Migration

Das Paket `rolldown-vite` implementiert Vite 7 mit Rolldown-Integration, jedoch ohne die übrigen Änderungen von Vite 8. Dies kann als Zwischenschritt bei der Migration zu Vite 8 genutzt werden. Siehe [Anleitung zur Rolldown-Integration](https://v7.vite.dev/guide/rolldown) in der Vite-7-Dokumentation, um von Vite 7 auf `rolldown-vite` umzusteigen.

Benutzer, die von `rolldown-vite` auf Vite 8 migrieren, können die Änderung an der Abhängigkeit in der `package.json` rückgängig machen und auf Vite 8 aktualisieren:

```json
{
  "devDependencies": {
    "vite": "npm:rolldown-vite@7.2.2" // [!code --]
    "vite": "^8.0.0" // [!code ++]
  }
}
```

### Der Abhängigkeitsoptimierer verwendet nun Rolldown

Rolldown wird nun anstelle von esbuild für die Abhängigkeitsoptimierung verwendet. Vite unterstützt weiterhin die Option [`optimizeDeps.esbuildOptions`](/config/dep-optimization-options#optimizedeps-esbuildoptions) aus Gründen der Abwärtskompatibilität, indem diese automatisch in [`optimizeDeps.rolldownOptions`](/config/dep-optimization-options#optimizedeps-rolldownoptions) umgewandelt wird. `optimizeDeps.esbuildOptions` ist nun veraltet und wird in Zukunft entfernt. Wir empfehlen Ihnen daher, auf `optimizeDeps.rolldownOptions` umzusteigen.

Die folgenden Optionen werden automatisch konvertiert:

- [`esbuildOptions.minify`](https://esbuild.github.io/api/#minify) -> `rolldownOptions.output.minify`
- [`esbuildOptions.treeShaking`](https://esbuild.github.io/api/#tree-shaking) -> `rolldownOptions.treeshake`
- [`esbuildOptions.define`](https://esbuild.github.io/api/#define) -> `rolldownOptions.transform.define`
- [`esbuildOptions.loader`](https://esbuild.github.io/api/#loader) -> `rolldownOptions.moduleTypes`
- [`esbuildOptions.preserveSymlinks`](https://esbuild.github.io/api/#preserve-symlinks) -> `!rolldownOptions.resolve.symlinks`
- [`esbuildOptions.resolveExtensions`](https://esbuild.github.io/api/#resolve-extensions) -> `rolldownOptions.resolve.extensions`
- [`esbuildOptions.mainFields`](https://esbuild.github.io/api/#main-fields) -> `rolldownOptions.resolve.mainFields`
- [`esbuildOptions.conditions`](https://esbuild.github.io/api/#conditions) -> `rolldownOptions.resolve.conditionNames`
- [`esbuildOptions.keepNames`](https://esbuild.github.io/api/#keep-names) -> `rolldownOptions.output.keepNames`
- [`esbuildOptions.platform`](https://esbuild.github.io/api/#platform) -> `rolldownOptions.platform`
- [`esbuildOptions.plugins`](https://esbuild.github.io/plugins/) -> `rolldownOptions.plugins` (teilweise Unterstützung)

Sie können die von der Kompatibilitätsschicht festgelegten Optionen auch über den `configResolved`-Hook abrufen:

```js
const plugin = {
  name: 'log-config',
  configResolved(config) {
    console.log('options', config.optimizeDeps.rolldownOptions)
  },
}
```

### JavaScript-Transformation mit Oxc

Anstelle von esbuild wird nun Oxc für die JavaScript-Transformation verwendet. Vite unterstützt die Option [`esbuild`](/config/shared-options#esbuild) aus Gründen der Abwärtskompatibilität weiterhin, konvertiert sie jedoch automatisch in [`oxc`](/config/shared-options#oxc). `esbuild` ist nun veraltet und wird in Zukunft entfernt. Wir empfehlen Ihnen daher, auf `oxc` umzusteigen.

Die folgenden Optionen werden automatisch konvertiert:

- `esbuild.jsxInject` -> `oxc.jsxInject`
- `esbuild.include` -> `oxc.include`
- `esbuild.exclude` -> `oxc.exclude`
- [`esbuild.jsx`](https://esbuild.github.io/api/#jsx) -> [`oxc.jsx`](https://oxc.rs/docs/guide/usage/transformer/jsx)
  - `esbuild.jsx: 'preserve'` -> `oxc.jsx: 'preserve'`
  - `esbuild.jsx: 'automatic'` -> `oxc.jsx: { runtime: 'automatic' }`
    - [`esbuild.jsxImportSource`](https://esbuild.github.io/api/#jsx-import-source) -> `oxc.jsx.importSource`
  - `esbuild.jsx: 'transform'` -> `oxc.jsx: { runtime: 'classic' }`
    - [`esbuild.jsxFactory`](https://esbuild.github.io/api/#jsx-factory) -> `oxc.jsx.pragma`
    - [`esbuild.jsxFragment`](https://esbuild.github.io/api/#jsx-fragment) -> `oxc.jsx.pragmaFrag`
  - [`esbuild.jsxDev`](https://esbuild.github.io/api/#jsx-dev) -> `oxc.jsx.development`
  - [`esbuild.jsxSideEffects`](https://esbuild.github.io/api/#jsx-side-effects) -> `oxc.jsx.pure`
- [`esbuild.define`](https://esbuild.github.io/api/#define) -> [`oxc.define`](https://oxc.rs/docs/guide/usage/transformer/global-variable-replacement#define)
- [`esbuild.banner`](https://esbuild.github.io/api/#banner) -> benutzerdefiniertes Plugin mit Transform-Hook
- [`esbuild.footer`](https://esbuild.github.io/api/#footer) -> benutzerdefiniertes Plugin mit Transform-Hook

Die Option [`esbuild.supported`](https://esbuild.github.io/api/#supported) wird von Oxc nicht unterstützt. Wenn Sie diese Option benötigen, lesen Sie bitte [oxc-project/oxc#15373](https://github.com/oxc-project/oxc/issues/15373).

Sie können die von der Kompatibilitätsschicht festgelegten Optionen über den `configResolved`-Hook abrufen:

```js
const plugin = {
  name: 'log-config',
  configResolved(config) {
    console.log('options', config.oxc)
  },
}
```

::: info Unterstützung für Standard-Dekoratoren

Vor Oxc 0.164.0 / Rolldown 1.6.0 / Vite 8.4.6 wurden Standard-Dekoratoren nicht unterstützt, und diese Seite empfahl, Babel- oder SWC-Plugins zu verwenden. Inzwischen werden sie unterstützt, und Sie können diese Plugins entfernen.

Vite transformiert `.js`- und `.mjs`-Dateien während der Entwicklung standardmäßig nicht. Um darin Standard-Dekoratoren zu verwenden, setzen Sie [`oxc.include` und `oxc.exclude`](/config/shared-options#oxc):

```js
import { defineConfig } from 'vite'

export default defineConfig({
  oxc: {
    include: /\.m?[jt]sx?$/,
    // .js- und .mjs-Dateien in node_modules weiterhin überspringen
    exclude: /\/node_modules\/.*\.m?js$/,
  },
})
```

:::

#### esbuild-Fallbacks

`esbuild` wird von Vite nicht mehr direkt verwendet und ist nun eine optionale Abhängigkeit. Wenn Sie ein Plugin verwenden, das die Funktion `transformWithEsbuild` nutzt, müssen Sie `esbuild` als `devDependency` installieren. Die Funktion `transformWithEsbuild` ist veraltet und wird in Zukunft entfernt. Wir empfehlen stattdessen die Umstellung auf die neue Funktion `transformWithOxc`.

### JavaScript-Minifizierung durch Oxc

Für die JavaScript-Minifizierung wird nun der Oxc-Minimierer anstelle von esbuild verwendet. Sie können die veraltete Option [`build.minify: ‚esbuild‘`](/config/build-options#build-minify) verwenden, um wieder zu esbuild zurückzukehren. Diese Konfigurationsoption wird in Zukunft entfernt, und Sie müssen `esbuild` als `devDependency` installieren, da Vite nicht mehr direkt auf esbuild angewiesen ist.

Wenn Sie bisher die `esbuild.minify*`-Optionen zur Steuerung des Minifizierungsverhaltens verwendet haben, können Sie nun stattdessen `build.rolldownOptions.output.minify` verwenden. Wenn Sie die Option `esbuild.drop` verwendet haben, können Sie nun die [`build.rolldownOptions.output.minify.compress.drop*`-Optionen](https://oxc.rs/docs/guide/usage/minifier/dead-code-elimination) verwenden.

esbuild und der Oxc-Minimierer gehen von leicht unterschiedlichen Annahmen bezüglich des Quellcodes aus. Falls Sie vermuten, dass der Minimierer Fehler in Ihrem Code verursacht, können Sie diese Annahmen hier vergleichen:

- [Annahmen von esbuild bei der Minimierung](https://esbuild.github.io/api/#minify-considerations)
- [Annahmen des Oxc-Minimierers](https://github.com/oxc-project/oxc/blob/main/crates/oxc_minifier/docs/ASSUMPTIONS.md)

Bitte melden Sie alle Probleme, die Sie im Zusammenhang mit der Minifizierung in Ihren JavaScript-Apps feststellen.

### CSS-Minimierung mit Lightning CSS

[Lightning CSS](https://lightningcss.dev/) wird nun standardmäßig für die CSS-Minifizierung verwendet. Mit der Option [`build.cssMinify: 'esbuild'`](/config/build-options#build-cssminify) können Sie wieder zu esbuild zurückwechseln. Beachten Sie, dass Sie `esbuild` als Entwicklungsabhängigkeit installieren müssen.

Lightning CSS unterstützt bessere Syntax-Optimierungen und die Größe Ihres CSS-Bündels kann höher ausfallen.

### Konsistente CommonJS-Interoperabilität

Der `default`-Import aus einem CommonJS-Modul (CJS) wird nun einheitlich behandelt.

Wenn eine der folgenden Bedingungen zutrifft, entspricht der `default`-Import dem Wert von `module.exports` des importierten CJS-Moduls. Andernfalls entspricht der `default`-Import dem Wert von `module.exports.default` des importierten CJS-Moduls:

- Der Importeur hat die Endung `.mjs` oder `.mts`.
- Das dem Importeur am nächsten liegende `package.json`-Datei enthält ein `type`-Feld, das auf `module` gesetzt ist.
- Der Wert `module.exports.__esModule` des importierten CJS-Moduls ist nicht auf `true` gesetzt.

::: details Das bisherige Verhalten

In der Entwicklungsumgebung ist der `default`-Import der Wert von `module.exports` des importierten CJS-Moduls, wenn eine der folgenden Bedingungen erfüllt ist. Andernfalls ist der `default`-Import der Wert von `module.exports.default` des importierten CJS-Moduls:

- _Der Importer ist in der Abhängigkeitsoptimierung enthalten_ und hat die Endung `.mjs` oder `.mts`.
- _Der Importer ist in der Abhängigkeitsoptimierung enthalten_ und das dem Importer am nächsten liegende `package.json` hat ein `type`-Feld, das auf `module` gesetzt ist.
- Der Wert `module.exports.__esModule` des importierten CJS-Moduls ist nicht auf `true` gesetzt.

Im Build-Modus lauteten die Bedingungen:

- Der Wert `module.exports.__esModule` des importierten CJS-Moduls ist nicht auf `true` gesetzt.
- _Die Eigenschaft `default` von `module.exports` existiert nicht_.

(vorausgesetzt, [`build.commonjsOptions.defaultIsModuleExports`](https://github.com/rollup/plugins/tree/master/packages/commonjs#defaultismoduleexports) wurde nicht vom Standardwert `'auto'` geändert)

:::

Weitere Informationen finden Sie in Rolldowns Dokumentation zu diesem Problem: [Mehrdeutiger `default`-Import aus CJS-Modulen - CJS-Bündelung | Rolldown](https://rolldown.rs/in-depth/bundling-cjs#ambiguous-default-import-from-cjs-modules).

### Aufhebung der Modulauflösung mittels Format-Sniffing

Wenn sowohl das Feld `browser` als auch das Feld `module` in `package.json` vorhanden waren, hat Vite das Feld früher anhand des Dateiinhalts aufgelöst und es hat versucht die ESM-Datei für Browser auszuwählen. Dies wurde eingeführt, weil einige Pakete das Feld `module` verwendeten, um auf ESM-Dateien für Node.js zu verweisen, während andere Pakete das Feld `browser` nutzten, um auf UMD-Dateien für Browser zu verweisen. Da das moderne `exports`-Feld dieses Problem gelöst hat und mittlerweile von vielen Paketen verwendet wird, nutzt Vite diese Heuristik nicht mehr und beachtet stets die Reihenfolge der Option [`resolve.mainFields`](/config/shared-options#resolve-mainfields). Falls Sie sich auf dieses Verhalten verlassen haben, können Sie die Option [`resolve.alias`](/config/shared-options#resolve-alias) verwenden, um das Feld der gewünschten Datei zuzuordnen, oder einen Patch mit Ihrem Paketmanager anwenden (z. B. `patch-package`, `pnpm patch`).

### `require`-Aufrufe für externalisierte Module

`require`-Aufrufe für externalisierte Module werden nun als `require`-Aufrufe beibehalten und nicht in `import`-Anweisungen umgewandelt. Dies dient dazu, die Semantik von `require`-Aufrufen zu bewahren. Wenn Sie diese in `import`-Anweisungen umwandeln möchten, können Sie das in [Rolldown integrierte `esmExternalRequirePlugin`](https://rolldown.rs/builtin-plugins/esm-external-require) verwenden, das aus `vite` reexportiert wird.

```js
import { defineConfig, esmExternalRequirePlugin } from 'vite'

export default defineConfig({
  // ...
  plugins: [
    esmExternalRequirePlugin({
      external: ['react', 'vue', /^node:/],
    }),
  ],
})
```

Weitere Informationen finden Sie in der Dokumentation von Rolldown: [`require` externe Module - CJS bündeln | Rolldown](https://rolldown.rs/in-depth/bundling-cjs#require-external-modules).

### `import.meta.url` in UMD / IIFE

`import.meta.url` wird in den Ausgabeformaten UMD / IIFE nicht länger polyfilled. Es wird standardmäßig durch `undefined` ersetzt. Wenn Sie das bisherige Verhalten bevorzugen, können Sie die Option [`define`](/config/shared-options#define) zusammen mit der Option [`build.rolldownOptions.output.intro`](https://rolldown.rs/reference/OutputOptions.intro) verwenden. Weitere Details finden Sie in der Rolldown-Dokumentation: [Bekannte `import.meta`-Eigenschaften - Nicht-ESM-Ausgabeformate | Rolldown](https://rolldown.rs/in-depth/non-esm-output-formats#well-known-import-meta-properties).

### Option `build.rollupOptions.watch.chokidar` entfernt

Die Option `build.rollupOptions.watch.chokidar` wurde entfernt. Bitte wechseln Sie zur Option [`build.rolldownOptions.watch.watcher`](https://rolldown.rs/reference/InputOptions.watch#watcher).

### Die Option `build.rollupOptions.output.manualChunks` ist veraltet

Die Option `output.manualChunks` ist veraltet. Rolldown verfügt über die flexiblere Option [`codeSplitting`](https://rolldown.rs/reference/OutputOptions.codeSplitting). Weitere Informationen zu `codeSplitting` finden Sie in der Dokumentation von Rolldown: [Manual Code Splitting - Rolldown](https://rolldown.rs/in-depth/manual-code-splitting).

### Entfernte Option `build.rollupOptions.output.experimentalMinChunkSize` {#removed-build-rollupoptions-output-experimentalminchunksize-option}

Die Option `build.rollupOptions.output.experimentalMinChunkSize` wird nicht mehr unterstützt, und Rolldown hat keine Option, die kleine Chunks auf dieselbe Weise zusammenführt (`codeSplitting.minSize` führt keine Chunks zusammen, sondern überspringt nur `groups`, die zu klein sind). Wenn Sie sie verwendet haben, um viele kleine Dateien zu vermeiden, können Sie stattdessen [`codeSplitting.inlineChunks`](https://rolldown.rs/in-depth/inline-chunks) (Vite 8.4.4+) verwenden. Damit werden kleine gemeinsam genutzte Chunks in die Chunks kopiert, die sie importieren.

Falls Ihre Konfiguration noch `build.rollupOptions` verwendet, benennen Sie es zuerst in `build.rolldownOptions` um. Sind beide gesetzt, ignoriert Vite `rollupOptions` ohne Warnung.

Für eine App mit einer einzigen HTML-Seite beginnen Sie mit dieser Konfiguration:

```js
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rolldownOptions: {
      output: {
        codeSplitting: {
          // Gemeinsam genutzte Chunks unter 10 KiB (vor der Minifizierung)
          // in die Chunks kopieren, die sie importieren
          inlineChunks: {
            maxSize: 10 * 1024,
            // Chunks mit Styles getrennt lassen, da das Kopieren
            // ändern kann, welche Style-Regel greift
            exclude:
              /\.(css|scss|sass|less|styl|stylus|pcss|postcss|sss)(\?|$)/,
          },
          groups: [
            // Den beim Start benötigten Code zusammenhalten
            {
              name: 'initial',
              tags: ['$initial'],
              includeDependenciesRecursively: false,
            },
          ],
        },
      },
    },
  },
})
```

Ihr bisheriger Wert für `experimentalMinChunkSize` lässt sich nicht übertragen. Beginnen Sie daher mit 10 KiB und vergleichen Sie, wie viele Dateien Ihre Seiten laden. Die erste Seite lädt eventuell ein paar Dateien mehr, prüfen Sie also auch andere Seiten.

Manche Apps benötigen eine andere Konfiguration:

- **Gemeinsam genutzte Komponenten mit Styles:** `exclude` hält sie in separaten Dateien. Wenn Ihre Styles nicht [von der Reihenfolge der Regeln abhängen](https://rolldown.rs/in-depth/inline-chunks#plugins), können Sie es entfernen, damit Seiten weniger Dateien laden.
- **Bestehende `manualChunks` oder `groups`:** `manualChunks` wird ignoriert, wenn `codeSplitting` gesetzt ist. Um eine `manualChunks`-Funktion beizubehalten, fügen Sie sie als Gruppe hinzu: `{ name: manualChunks }`. Platzieren Sie sie und alle Vendor-Gruppen vor der Gruppe `initial`, die sonst die beim Start geladenen Module übernimmt.
- **Viele kleine Module, die mit `import()` geladen werden, etwa Icons:** `inlineChunks` führt sie nicht zusammen. Wenn es in Ordnung ist, sie alle gemeinsam zu laden, fügen Sie nach der Gruppe `initial` eine Gruppe für sie hinzu, z. B. `{ name: 'icons', test: /[\\/]icons[\\/]/, includeDependenciesRecursively: false }`.
- **Mehrere HTML-Seiten:** Entfernen Sie die Gruppe `initial`. Mit ihr würde jede Seite den Startcode aller Seiten laden.
- **SSR- oder Bibliotheks-Builds:** Diese Builds schlagen mit dieser Konfiguration fehl, da sie die [Voraussetzungen von `inlineChunks`](https://rolldown.rs/in-depth/inline-chunks#usage) nicht erfüllen. Setzen Sie diese Optionen bei einer App mit SSR stattdessen in `environments.client.build.rolldownOptions`. Verwenden Sie diese Konfiguration nicht für eine Bibliothek.
- **Ein Meta-Framework wie SvelteKit oder React Router im Framework-Modus:** Diese Konfiguration kann den Build fehlschlagen lassen. Wie die Aufteilung in Chunks konfiguriert wird, entnehmen Sie der Dokumentation des Frameworks.

### `build()` wirft `BundleError`

_Diese Änderung betrifft nur Nutzer:innen der JS-API._

`build()` wirft jetzt einen [`BundleError`](https://rolldown.rs/reference/TypeAlias.BundleError) statt des rohen Fehlers, der im Plugin geworfen wurde. `BundleError` ist als `Error & { errors?: RolldownError[] }` typisiert und fasst die einzelnen Fehler in einem `errors`-Array zusammen. Wenn Sie die einzelnen Fehler benötigen, greifen Sie auf `.errors` zu:

```js
try {
  await build()
} catch (e) {
  if (e.errors) {
    for (const error of e.errors) {
      console.log(error.code) // Fehlercode
    }
  }
}
```

### Modultypunterstützung und automatische Erkennung

Die Änderung betrifft nur Plugin-Authoren.

Rolldown hat eine experimentelle [Modultypunterstützung](https://rolldown.rs/guide/notable-features#module-types), welche ähnlich zu [esbuilds `loader`-Option](https://esbuild.github.io/api/#loader) ist. Dadurch setzt Rolldown automatisch einen Modultyp basierend auf der Erweiterung der aufgelösten ID. Wenn Sie den Inhalt von anderen Typen in `load`- oder `transform`-Hooks zu JavaScript konvertieren, müssen Sie möglicherweise `moduleType: 'js'` zum zurückgegebenen Wert hinzufügen.

```js
import fs from 'node:fs'

const plugin = {
  name: 'txt-loader',
  load: {
    filter: { id: /\.txt$/ },
    handler(id) {
      const content = fs.readFileSync(id, 'utf-8')
      return {
        code: `export default ${JSON.stringify(content)}`,
        moduleType: 'js', // [!code ++]
      }
    },
  },
}
```

### Weitere veraltete Funktionen

Die folgenden Optionen sind veraltet und werden in Zukunft entfernt:

- `build.rollupOptions`: umbenannt in `build.rolldownOptions`
- `worker.rollupOptions`: umbenannt in `worker.rolldownOptions`
- `build.commonjsOptions`: hat nun keine Auswirkung mehr
- `build.dynamicImportVarsOptions.warnOnError`: hat nun keine Auswirkung mehr
- `resolve.alias[].customResolver`: Nutzen Sie stattdessen ein benutzerdefiniertes Plugin mit `resolveId`-Hook und `enforce: 'pre'`

## Entfernte veraltete Funktionen [<Badge text="NRV" type="warning" />](#migration-from-v7)

- Die Übergabe einer URL an `import.meta.hot.accept` wird nicht länger unterstützt. Bitte übergeben Sie stattdessen eine ID. ([#21382](https://github.com/vitejs/vite/pull/21382))

## Fortgeschrittenes

Diese grundlegenden Änderungen werden voraussichtlich nur einen kleine Anzahl von Anwendungsfällen betreffen.

- [Extglobs](https://github.com/micromatch/picomatch/blob/master/README.md#extglobs) werden noch nicht unterstützt ([rolldown-vite#365](https://github.com/vitejs/rolldown-vite/issues/365))
- TypeScripts-Legacy-Namespace wird nur teilweise unterstützt. Siehe [Oxc-Transformer-Dokumentation](https://oxc.rs/docs/guide/usage/transformer/typescript.html#partial-namespace-support) für mehr Details.
- `define` teilt keine Referenz für Objekte: Wenn Sie ein Objekt als Wert an `define` übergeben, erhält jede Variable eine separate Kopie des Objekts. Weitere Details finden Sie in der [Oxc-Transformer-Dokumentation](https://oxc.rs/docs/guide/usage/transformer/global-variable-replacement#define)
- Änderungen am `bundle`-Objekt (`bundle` ist ein Objekt, das in den Hooks `generateBundle` / `writeBundle` übergeben und von der Funktion `build` zurückgegeben wird):
  - Die Zuweisung an `bundle[foo]` wird nicht unterstützt. Dies wird auch von Rollup nicht empfohlen. Bitte verwenden Sie stattdessen `this.emitFile()`.
  - Die Referenz wird nicht zwischen den Hooks geteilt ([rolldown-vite#410](https://github.com/vitejs/rolldown-vite/issues/410))
  - `structuredClone(bundle)` führt zu einem Fehler mit `DataCloneError: #<Object> could not be cloned`. Dies wird nicht mehr unterstützt. Bitte klonen Sie es mit `structuredClone({ ...bundle })`. ([rolldown-vite#128](https://github.com/vitejs/rolldown-vite/issues/128))
- Alle parallelen Hooks in Rollup funktionieren wie sequenzielle Hooks. Siehe [Rolldown-Dokumentation](https://rolldown.rs/apis/plugin-api#sequential-hook-execution) für mehr Details.
- ``use strict`;` wird manchmal nicht eingefügt. Weitere Details finden Sie in der [Rolldown-Dokumentation](https://rolldown.rs/in-depth/directives).
- Die Umwandlung auf ES5 und darunter mit plugin-legacy wird nicht unterstützt ([rolldown-vite#452](https://github.com/vitejs/rolldown-vite/issues/452))
- Die Übergabe desselben Browsers mit mehreren Versionen an die Option `build.target` führt nun zu einem Fehler: esbuild wählt die neueste Version aus, was wahrscheinlich nicht beabsichtigt war.
- Fehlende Unterstützung durch Rolldown: Die folgenden Funktionen werden von Rolldown nicht unterstützt und sind auch in Vite nicht mehr verfügbar.
  - `build.rollupOptions.output.format: 'system'` ([rolldown#2387](https://github.com/rolldown/rolldown/issues/2387))
  - `build.rollupOptions.output.format: 'amd'` ([rolldown#2528](https://github.com/rolldown/rolldown/issues/2528))
  - `shouldTransformCachedModule`-Hook ([rolldown#4389](https://github.com/rolldown/rolldown/issues/4389))
  - `resolveImportMeta`-Hook ([rolldown#1010](https://github.com/rolldown/rolldown/issues/1010))
  - `renderDynamicImport`-Hook ([rolldown#4532](https://github.com/rolldown/rolldown/issues/4532))
- Die Funktionen `parseAst` / `parseAstAsync` sind nun veraltet und werden durch die Funktionen `parse` / `parseAsync` ersetzt, die mehr Funktionen haben
- Kommentare werden vor dem `renderChunk`-Hook entfernt statt danach
- Kommentare, die nicht [hier](https://rolldown.rs/reference/OutputOptions.comments) aufgeführt sind, werden verschoben, während Rollup Kommentare nur entfernt, wenn der angrenzende Code entfernt wird

## Migration von Version 6

Lesen Sie zunächst den [Leitfaden zur Migration von Version 6](https://v7.vite.dev/guide/migration) in der Vite-v7-Dokumentation, um zu erfahren, welche Änderungen erforderlich sind, um Ihre App auf Vite 7 umzustellen, und fahren Sie dann mit den Änderungen auf dieser Seite fort.