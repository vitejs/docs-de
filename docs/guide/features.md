# Funktionen

Auf grundlegender Ebene ist die Entwicklung mit Vite nicht sehr unterschiedlich von der Verwendung eines statischen Dateiservers. Allerdings bietet Vite viele Verbesserungen gegenüber nativen ESM-Imports, um verschiedene Funktionen zu unterstützen, die in typischen Konfigurationen mit Build-Tools zu finden sind.

## Auflösen und Vorab-Bündeln von npm-Abhängigkeiten

Native ES-Imports unterstützen keine sogenannten "bare module imports" wie folgendes Beispiel:

```js
import { someMethod } from 'my-dep'
```

Dieser Import führt im Browser zu einem Fehler. Vite erkennt solche "bare module imports" in allen bereitgestellten Quelldateien und führt die folgenden Schritte aus:

1. [Vorab-Bündeln](./dep-pre-bundling), um die Ladezeit der Seite zu verbessern und CommonJS / UMD-Module in ESM umzuwandeln. Der Vorab-Bündelungsschritt wird mit [Rolldown](https://rolldown.rs/) durchgeführt und macht Vites Startzeit deutlich schneller als bei jedem auf JavaScript basierenden Build-Tool.

2. Ändern der Imports in gültige URLs wie `/node_modules/.vite/deps/my-dep.js?v=f3sf2ebd`, damit der Browser sie ordnungsgemäß importieren kann.

**Abhängigkeiten werden stark zwischengespeichert**

Vite zwischenspeichert Abhängigkeitsanfragen über HTTP-Header. Wenn Sie also eine Abhängigkeit lokal bearbeiten/fehlerbeheben möchten, befolgen Sie die Schritte [hier](./dep-pre-bundling#browser-cache).

## Hot Module Replacement (HMR)

Vite bietet eine [HMR-API](./api-hmr) über nativen ESM. Frameworks mit HMR-Fähigkeiten können diese API nutzen, um sofortige und präzise Aktualisierungen ohne Neuladen der Seite oder Verlust des Anwendungsstatus bereitzustellen. Vite bietet First-Party-HMR-Integrationen für [Vue Single File Components](https://github.com/vitejs/vite-plugin-vue/tree/main/packages/plugin-vue) und [React Fast Refresh](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react). Es gibt auch offizielle Integrationen für Preact über [@prefresh/vite](https://github.com/JoviDeCroock/prefresh/tree/main/packages/vite).

Beachten Sie, dass Sie diese nicht manuell einrichten müssen - wenn Sie [eine App über `create-vite`](./) erstellen, sind diese Vorlagen bereits für Sie vorconfiguriert.

## TypeScript

Vite unterstützt das Importieren von `.ts`-Dateien von Haus aus.

### Nur Transpilation

Beachten Sie, dass Vite nur Transpilierung für `.ts`-Dateien durchführt und **keine** Typüberprüfung durchführt. Es geht davon aus, dass die Typüberprüfung von Ihrer IDE und Ihrem Build-Prozess durchgeführt wird.

Der Grund, warum Vite die Typüberprüfung nicht im Rahmen des Transformationsprozesses durchführt, ist, dass diese beiden Aufgaben grundlegend unterschiedlich arbeiten. Transpilation kann auf Dateiebene arbeiten und passt perfekt zum on-demand-Kompiliermodell von Vite. Im Vergleich dazu erfordert die Typüberprüfung Kenntnisse über den gesamten Modulgraphen. Das Hineinzwängen der Typüberprüfung in den Transformationsprozess von Vite wird zwangsläufig die Geschwindigkeitsvorteile von Vite beeinträchtigen.

Vites Aufgabe ist es, Ihre Quellmodule so schnell wie möglich in eine Form zu bringen, die im Browser ausgeführt werden kann. Zu diesem Zweck empfehlen wir, statische Analyseprüfungen aus dem Transformationsprozess von Vite auszulagern. Dieses Prinzip gilt auch für andere statische Analyseprüfungen wie ESLint.

- Für Production-Builds können Sie den Befehl `tsc --noEmit` zusätzlich zum Build-Befehl von Vite ausführen.

- Während der Entwicklung, wenn Sie mehr als nur IDE-Hinweise benötigen, empfehlen wir das Ausführen von `tsc --noEmit --watch` in einem separaten Prozess oder die Verwendung von [vite-plugin-checker](https://github.com/fi3ework/vite-plugin-checker), wenn Sie Typfehler direkt im Browser gemeldet haben möchten.

Vite verwendet [Oxc Transformer](https://oxc.rs/docs/guide/usage/transformer.html), um TypeScript in JavaScript zu transpilieren, was schneller ist als das native `tsc`, und HMR-Updates können in weniger als 50 ms im Browser reflektiert werden.

Verwenden Sie die [Type-Only Imports and Export](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html#type-only-imports-and-export)-Syntax, um potenzielle Probleme wie falsche Bündelung von nur-Typ-Imports zu vermeiden, zum Beispiel:

```ts
import type { T } from 'only/types'
export type { T }
```

### TypeScript Compiler-Optionen {#typescript-compiler-options}

Vite berücksichtigt einige der Optionen in der `tsconfig.json` und setzt die entsprechenden Oxc-Transformer-Optionen. Standardmäßig verwendet Vite für jede Datei die nächstgelegene übergeordnete `tsconfig.json`, die zur Datei passt. Eine über das [`references`](https://www.typescriptlang.org/tsconfig/#references)-Feld dieser Konfiguration referenzierte Konfiguration wird verwendet, wenn sie zur Datei passt. Eine Konfiguration passt zur Datei, wenn die Datei die Felder [`files`](https://www.typescriptlang.org/tsconfig/#files), [`include`](https://www.typescriptlang.org/tsconfig/#include) und [`exclude`](https://www.typescriptlang.org/tsconfig/#exclude) der Konfiguration erfüllt.

Wenn die Optionen in der Vite-Konfiguration und der `tsconfig.json` gesetzt sind, hat der Wert in der Vite-Konfiguration Vorrang.

Einige Konfigurationsfelder unter `compilerOptions` in `tsconfig.json` erfordern besondere Aufmerksamkeit.

#### `isolatedModules`

- [TypeScript Dokumentation](https://www.typescriptlang.org/tsconfig#isolatedModules)

Sollte auf `true` gesetzt werden.

Der Grund dafür ist, dass Oxc Transformer nur die Transpilierung ohne Typinformationen durchführt und bestimmte Funktionen wie `const enum` und implizite nur-Typen-Imports nicht unterstützt.

Sie müssen `"isolatedModules": true` in Ihrer `tsconfig.json` unter `compilerOptions` festlegen, damit TypeScript Sie vor den Funktionen warnt, die nicht mit isolierter Transpilierung funktionieren.

Falls eine Bibliothek nicht gut mit `"isolatedModules": true` funktioniert, können Sie `"skipLibCheck": true` verwenden, um die Fehler vorübergehend zu unterdrücken, bis sie behoben sind.

#### `useDefineForClassFields`

- [TypeScript documentation](https://www.typescriptlang.org/tsconfig#useDefineForClassFields)

Der Standardwert wird `true` sein, wenn das TypeScript-Ziel `ES2022` oder neuer ist, einschließlich `ESNext`. Es ist konsistent mit dem [Verhalten von `TypeScript` 4.3.2+](https://github.com/microsoft/TypeScript/pull/42663).

Andere TypeScript-Ziele werden standardmäßig auf `false` gesetzt.

`true` ist das standardmäßige Verhalten der ECMAScript-Laufzeitumgebung.

Wenn Sie eine Bibliothek verwenden, die sich stark auf Klassenfelder stützt, achten Sie bitte auf die beabsichtigte Verwendung dieser Felder durch die Bibliothek.

Während die meisten Bibliotheken `"useDefineForClassFields": true"` erwarten, können Sie `useDefineForClassFields` explizit auf `false` setzen, falls Ihre Bibliothek das nicht unterstützt.

#### `target`

- [TypeScript Dokumentation](https://www.typescriptlang.org/tsconfig#target)

Vite ignoriert den `target`-Wert in der `tsconfig.json` und folgt damit dem gleichen Verhalten wie [esbuild](https://esbuild.github.io/).

Um das Ziel in dev anzugeben, kann die Option [`oxc.target`](/config/shared-options.html#oxc) verwendet werden, die für eine minimale Transpilierung auf `esnext` voreingestellt ist. In Builds hat die Option [`build.target`](/config/build-options.html#build-target) höhere Priorität als `oxc.target` und kann bei Bedarf ebenfalls gesetzt werden.

#### `emitDecoratorMetadata`

- [TypeScript-Dokumentation](https://www.typescriptlang.org/tsconfig#emitDecoratorMetadata)

Diese Option wird nur teilweise unterstützt. Eine vollständige Unterstützung erfordert Typinferenz durch den TypeScript-Compiler, die nicht unterstützt wird. Details finden Sie in der [Dokumentation von Oxc Transformer](https://oxc.rs/docs/guide/usage/transformer/typescript.html#decorators).

#### `paths`

- [TypeScript-Dokumentation](https://www.typescriptlang.org/tsconfig/#paths)

[`resolve.tsconfigPaths: true`](/config/shared-options.md#resolve-tsconfigpaths) kann spezifiziert werden, um Vite anzuweisen die `paths`-Option in der `tsconfig.json` zu nutzen, um Importe aufzulösen.

Beachten Sie, dass diese Funktion Performanzeinbußen mit sich bringt und [das TypeScript-Team davon abrät, die Option zu verwenden, um das Verhalten der externen Tools zu verändern](https://www.typescriptlang.org/tsconfig/#paths:~:text=Note%20that%20this%20feature%20does%20not%20change%20how%20import%20paths%20are%20emitted%20by%20tsc%2C%20so%20paths%20should%20only%20be%20used%20to%20inform%20TypeScript%20that%20another%20tool%20has%20this%20mapping%20and%20will%20use%20it%20at%20runtime%20or%20when%20bundling.).


#### Andere Compiler-Optionen, die das Build-Ergebnis beeinflussen

- [`Erweiterungen`](https://www.typescriptlang.org/tsconfig#extends)
- [`importsNotUsedAsValues`](https://www.typescriptlang.org/tsconfig#importsNotUsedAsValues)
- [`preserveValueImports`](https://www.typescriptlang.org/tsconfig#preserveValueImports)
- [`verbatimModuleSyntax`](https://www.typescriptlang.org/tsconfig#verbatimModuleSyntax)
- [`jsx`](https://www.typescriptlang.org/tsconfig#jsx)
- [`jsxFactory`](https://www.typescriptlang.org/tsconfig#jsxFactory)
- [`jsxFragmentFactory`](https://www.typescriptlang.org/tsconfig#jsxFragmentFactory)
- [`jsxImportSource`](https://www.typescriptlang.org/tsconfig#jsxImportSource)
- [`experimentalDecorators`](https://www.typescriptlang.org/tsconfig#experimentalDecorators)

::: tip `skipLibCheck`
Vite-Start-Vorlagen haben `"skipLibCheck": true` gesetzt, um die Überprüfung von Abhängigkeiten zu vermeiden, da sie möglicherweise nur bestimmte Versionen und Konfigurationen von TypeScript unterstützen. Mehr dazu erfahren Sie unter [vuejs/vue-cli#5688](https://github.com/vuejs/vue-cli/pull/5688).
:::

### Client-Typen

Die Standardtypen von Vite sind für die Node.js-API. Um die Umgebung von clientseitigem Code in einer Vite-Anwendung zu optimieren, fügen Sie `vite/client` to `compilerOptions.types` in der `tsconfig.json`: hinzu:

```json [tsconfig.json]
{
  "compilerOptions": {
    "types": ["some-other-global-lib"]
  }
}
```

Beachten Sie, dass wenn [`compilerOptions.types`](https://www.typescriptlang.org/tsconfig#types) angegeben ist, werden nur diese Pakete in den globalen Bereich aufgenommen (anstelle aller sichtbaren „@types“-Pakete). Dies wird seit TS 5.9 empfohlen.


::: details Using triple-slash directive

Alternativ können Sie eine `d.ts`-Deklarationsdatei anlegen:

```typescript [vite-env.d.ts]
/// <reference types="vite/client" />
```
:::

`vite/client` stellt die folgenden Arten von Shims bereit:

- Asset-Importe (z.B. Importieren einer `.svg`-Datei)
- Typen für die in Vite eingefügten [Konstanten](./env-and-mode#env-variables) auf `import.meta.env`
- Typen für die [HMR-API](./api-hmr) unter `import.meta.hot`

::: tip
Um die Standardtypisierung außer Kraft zu setzen, fügen Sie eine Typdefinitionsdatei hinzu, die Ihre Typisierungen enthält. Fügen Sie dann die Typreferenz vor "vite/client" ein.

Zum Beispiel, um den Standardimport von `*.svg` zu einer React-Komponente zu machen:

- `vite-env-override.d.ts` (die Datei, die Ihre Eingaben enthält):
  ```ts
  declare module '*.svg' {
    const content: React.FC<React.SVGProps<SVGElement>>
    export default content
  }
  ```
- Wenn Sie `compilerOptions.types` verwenden, stellen Sie sicher, dass die Datei in der `tsconfig.json` enthalten ist:
  ```json [tsconfig.json]
  {
    "include": ["src", "./vite-env-override.d.ts"]
  }
  ```
- Wenn Sie Triple-Slash-Direktiven verwenden, aktualisieren Sie die Datei, die den Verweis auf `vite/client` enthält (normalerweise `vite-env.d.ts`):
  ```ts
  /// <reference types="./vite-env-override.d.ts" />
  /// <reference types="vite/client" />
  ```

:::

## HTML

HTML-Dateien stehen im Mittelpunkt eines Vite-Projekts und dienen als Einstiegspunkte für Ihre Anwendung, wodurch die Erstellung von einseitigen und mehrseitigen Anwendungen vereinfacht wird.

Alle HTML-Dateien im Stammverzeichnis Ihres Projekts können direkt über den entsprechenden Verzeichnispfad aufgerufen werden:

- `<root>/index.html` -> `http://localhost:5173/`
- `<root>/about.html` -> `http://localhost:5173/about.html`
- `<root>/blog/index.html` -> `http://localhost:5173/blog/index.html`

Von HTML-Elementen wie `<script type="module" src>` und `<link href>` referenzierte Assets werden verarbeitet und als Teil der App gebündelt. Die vollständige Liste der unterstützten Elemente lautet wie folgt:

- `<audio src>`
- `<embed src>`
- `<img src>` und `<img srcset>`
- `<image href>` and `<image xlink:href>`
- `<input src>`
- `<link href>` und `<link imagesrcset>`
- `<object data>`
- `<script type="module" src>`
- `<source src>` und `<source srcset>`
- `<track src>`
- `<use href>` und `<use xlink:href>`
- `<video src>` und `<video poster>`
- `<meta content>`
  - Nur wenn das Attribut `name` mit `msapplication-tileimage`, `msapplication-square70x70logo`, `msapplication-square150x150logo`, `msapplication-wide310x150logo`, `msapplication-square310x310logo`, `msapplication-config` oder `twitter:image` übereinstimmt
  - Oder nur, wenn das Attribut `property` mit `og:image`, `og:image:url`, `og:image:secure_url`, `og:audio`, `og:audio:secure_url`, `og:video` oder `og:video:secure_url` übereinstimmt

```html {4-5,8-9}
<!DOCTYPE html>
<html>
  <head>
    <link rel="icon" href="/favicon.ico" />
    <link rel="stylesheet" href="/src/styles.css" />
  </head>
  <body>
    <img src="/src/images/logo.svg" alt="logo" />
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

Um die HTML-Verarbeitung für bestimmte Elemente zu deaktivieren, können Sie das Attribut `vite-ignore` zum Element hinzufügen. Dies kann nützlich sein, wenn Sie auf externe Assets oder CDN verweisen.

## Frameworks

Alle modernen Frameworks unterstützen die Integration mit Vite. Die meisten Framework-Plugins werden von den jeweiligen Framework-Teams gepflegt, mit Ausnahme der offiziellen Vue- und React-Vite-Plugins, die von der Vite-Organsitation gepflegt werden:

- Vue Unterstützung via [@vitejs/plugin-vue](https://github.com/vitejs/vite-plugin-vue/tree/main/packages/plugin-vue)
- Vue JSX Unterstützung via [@vitejs/plugin-vue-jsx](https://github.com/vitejs/vite-plugin-vue/tree/main/packages/plugin-vue-jsx)
- React Unterstützung via [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react)
- React mit SWC Unterstützung via [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react-swc)
- [React Server Components (RSC)](https://react.dev/reference/rsc/server-components) Unterstützung via [@vitejs/plugin-rsc](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-rsc)

Siehe [Plugins Guide](https://vite.dev/plugins) für mehr Informationen.

Siehe [Plugins Guide](/plugins/) für mehr Informationen.

## JSX

.jsx"- und "tsx"-Dateien werden ebenfalls von Haus aus unterstützt. JSX Transpilierung wird auch über [Oxc Transformer](https://oxc.rs/docs/guide/usage/transformer.html) gehandhabt.

Das Framework Ihrer Wahl konfiguriert JSX standardmäßig (z. B. Vue-Benutzer sollten das offizielle [@vitejs/plugin-vue-jsx](https://github.com/vitejs/vite-plugin-vue/tree/main/packages/plugin-vue-jsx) Plugin verwenden, das Vue 3-spezifische Funktionen wie HMR, globale Komponentenauflösung, Direktiven und Slots bietet).

Wenn JSX mit einem eigenen Framework verwendet wird, können benutzerdefinierte `jsxFactory` und `jsxFragment` mit der [`oxc` Option](/config/shared-options.md#oxc) konfiguriert werden. Zum Beispiel das Preact-Plugin würde Folgendes nutzen:

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  oxc: {
    jsx: {
      importSource: 'preact',
    },
  },
})
```

Mehr Details in der [Oxc-Transformer-Dokumentation](https://oxc.rs/docs/guide/usage/transformer/jsx.html).

Sie können die JSX-Helfer mit `jsxInject` injizieren (eine Option, die nur für Vite verfügbar ist), um manuelle Importe zu vermeiden:

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  oxc: {
    jsxInject: `import React from 'react'`,
  },
})
```

## CSS

Der Import von `.css`-Dateien fügt deren Inhalt über ein `<style>`-Tag mit HMR-Unterstützung in die Seite ein. Sie können das verarbeitete CSS auch als Zeichenfolge als Standardexport des Moduls abrufen.

### `@import` Inlining und Rebasing

Vite ist vorkonfiguriert, um CSS `@import` Inlining über `postcss-import` zu unterstützen. Vite-Aliase werden auch für CSS `@import` respektiert. Darüber hinaus werden alle CSS `url()`-Referenzen, auch wenn die importierten Dateien in verschiedenen Verzeichnissen liegen, immer automatisch umbasiert, um die Korrektheit zu gewährleisten.

`@import`-Aliase und URL-Rebasing werden auch für Sass- und Less-Dateien unterstützt (siehe [CSS Pre-processors](#css-pre-processors)).

### PostCSS

Wenn das Projekt eine gültige PostCSS-Konfiguration enthält (ein beliebiges Format, das von [postcss-load-config](https://github.com/postcss/postcss-load-config) unterstützt wird, z. B. `postcss.config.js`), wird diese automatisch auf alle importierten CSS angewendet.

Beachten Sie, dass die CSS-Minifizierung nach PostCSS ausgeführt wird und die Option [`build.cssTarget`](/config/build-options.md#build-csstarget) verwendet wird.

### CSS-Module

Jede CSS-Datei, die mit `.module.css` endet, wird als [CSS-Modul-Datei](https://github.com/css-modules/css-modules) betrachtet. Beim Importieren einer solchen Datei wird das entsprechende Modulobjekt zurückgegeben:

```css [example.module.css]
.red {
  color: red;
}
```

```js
import classes from './example.module.css'
document.getElementById('foo').className = classes.red
```

Das Verhalten von CSS-Modulen kann über die Option [`css.modules`](/config/shared-options.md#css-modules) konfiguriert werden.

Wenn `css.modules.localsConvention` so eingestellt ist, dass camelCase locals aktiviert sind (z.B. `localsConvention: 'camelCaseOnly'`), können Sie auch benannte Importe verwenden:

```js
// .apply-color -> applyColor
import { applyColor } from './example.module.css'
document.getElementById('foo').className = applyColor
```

### CSS-Präprozessoren

Da Vite nur auf moderne Browser abzielt, wird empfohlen, native CSS-Variablen mit PostCSS-Plugins zu verwenden, die CSSWG-Entwürfe implementieren (z. B. [postcss-nesting](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-nesting)) und einfaches, den zukünftigen Standards entsprechendes CSS erstellen.

Abgesehen davon bietet Vite integrierte Unterstützung für `.scss`, `.sass`, `.less`, `.styl` und `.stylus` Dateien. Es ist nicht notwendig, Vite-spezifische Plugins für diese Dateien zu installieren, aber der entsprechende Präprozessor selbst muss installiert sein:

```bash
# .scss and .sass
npm add -D sass-embedded # empfohlen für bessere Performance
npm add -D sass # falls die Plattform nicht unterstützt wird

# .less
npm add -D less

# .styl and .stylus
npm add -D stylus
```

Bei der Verwendung von Vue-Einzeldateikomponenten aktiviert dies auch automatisch `<style lang="sass">` und andere.

Vite verbessert die `@import`-Auflösung für Sass und Less, so dass Vite-Aliase ebenfalls respektiert werden. Außerdem werden relative `url()`-Referenzen innerhalb importierter Sass/Less-Dateien, die sich in anderen Verzeichnissen als die Stammdatei befinden, automatisch umgestellt, um die Korrektheit sicherzustellen. Das Rebasing von `url()`-Referenzen, die mit einer Variablen oder einer Interpolation beginnen, wird aufgrund der API-Einschränkungen nicht unterstützt.

`@import` alias und url rebasing werden für Stylus aufgrund seiner API-Beschränkungen nicht unterstützt.

Sie können auch CSS-Module in Kombination mit Präprozessoren verwenden, indem Sie der Dateierweiterung `.module` voranstellen, zum Beispiel `style.module.scss`.

### Deaktivieren der CSS-Injektion in die Seite

Die automatische Injektion von CSS-Inhalten kann über den Abfrageparameter `?inline` ausgeschaltet werden. In diesem Fall wird der verarbeitete CSS-String wie üblich als Standard-Export des Moduls zurückgegeben, aber die Stile werden nicht in die Seite injiziert.

```js
import styles from './foo.css' // will be injected into the page
import otherStyles from './bar.css?inline' // will not be injected
```

:::tip HINWEIS
Standard- und benannte Importe aus CSS-Dateien (z.B. `import style from './foo.css'`) wurden seit Vite 5 entfernt. Verwenden Sie stattdessen die `?inline`-Query-Komponente.
:::

### Lightning CSS

Vite verwendet standardmäßig [Lightning CSS](https://lightningcss.dev/), um CSS in Produktions-Builds zu minifizieren. Für die übrige CSS-Verarbeitung wird jedoch weiterhin PostCSS verwendet.

Es gibt eine experimentelle Unterstützung, um die CSS-Verarbeitung vollständig mit Lightning CSS durchzuführen. Sie können sich dafür entscheiden, indem Sie [`css.transformer: 'lightningcss'`](../config/shared-options.md#css-transformer) hinzufügen.

Um dies zu konfigurieren, können Sie Lightning CSS-Optionen an die Konfigurationsoption [`css.lightningcss`](../config/shared-options.md#css-lightningcss) übergeben. Um CSS-Module zu konfigurieren, verwenden Sie [`css.lightningcss.cssModules`](https://lightningcss.dev/css-modules.html) anstelle von [`css.modules`](../config/shared-options.md#css-modules) (die die Art und Weise konfiguriert, wie PostCSS CSS-Module behandelt).

## Statische Assets

<ScrimbaLink href="https://scrimba.com/intro-to-vite-c03p6pbbdq/~05pq?via=vite" title="Statische Ressourcen in Vite">Sehen Sie sich eine interaktive Lektion auf Scrimba an</ScrimbaLink>

Beim Importieren eines statischen Assets wird die aufgelöste öffentliche URL zurückgegeben, wenn es bereitgestellt wird:

```js
import imgUrl from './img.png'
document.getElementById('hero-img').src = imgUrl
```

Spezielle Abfragen können die Art und Weise, wie Assets geladen werden, verändern:

```js
// Explicitly load assets as URL (automatically inlined depending on the file size)
import assetAsURL from './asset.js?url'
```

```js
// Load assets as strings
import assetAsString from './shader.glsl?raw'
```

```js
// Load Web Workers
import Worker from './worker.js?worker'
```

```js
// Web Workers inlined as base64 strings at build time
import InlineWorker from './worker.js?worker&inline'
```

Wenn `experimental.importAttributes` aktiviert ist, können Sie den Inhalt eines Assets außerdem mit `with { type: 'text' }` als UTF-8-String oder mit `with { type: 'bytes' }` als `Uint8Array` importieren.

Weitere Einzelheiten unter [Statische Vermögensverwaltung](./assets).

## JSON

JSON-Dateien können direkt importiert werden - benannte Importe werden ebenfalls unterstützt:

```js
// import the entire object
import json from './example.json'
// import a root field as named exports - helps with tree-shaking!
import { field } from './example.json'
```

## Glob-Import

Vite unterstützt den Import von mehreren Modulen aus dem Dateisystem über die spezielle Funktion `import.meta.glob`:

```js
const modules = import.meta.glob('./dir/*.js')
```

Der obige Code wird in den folgenden Code umgewandelt:

```js
// code produced by vite
const modules = {
  './dir/bar.js': () => import('./dir/bar.js'),
  './dir/foo.js': () => import('./dir/foo.js'),
}
```

Sie können dann die Schlüssel des Objekts "Module" durchlaufen, um auf die entsprechenden Module zuzugreifen:

```js
for (const path in modules) {
  modules[path]().then((mod) => {
    console.log(path, mod)
  })
}
```

Übereinstimmende Dateien werden standardmäßig über den dynamischen Import nachgeladen und während des Builds in einzelne Teile aufgeteilt. Wenn Sie lieber alle Module direkt importieren möchten (z. B. im Vertrauen darauf, dass Seiteneffekte in diesen Modulen zuerst angewendet werden), können Sie `{ eager: true }` als zweites Argument übergeben:

```js
const modules = import.meta.glob('./dir/*.js', { eager: true })
```

Der obige Code wird in den folgenden Code umgewandelt:

```js
// code produced by vite
import * as __vite_glob_0_0 from './dir/bar.js'
import * as __vite_glob_0_1 from './dir/foo.js'
const modules = {
  './dir/bar.js': __vite_glob_0_0,
  './dir/foo.js': __vite_glob_0_1,
}
```

### Mehrere Patterns

Das erste Argument kann ein Array von Globs sein, zum Beispiel

```js
const modules = import.meta.glob(['./dir/*.js', './another/*.js'])
```

### Negative Patterns

Negative glob-Muster werden ebenfalls unterstützt (mit dem Präfix `!`). Um einige Dateien aus dem Ergebnis zu ignorieren, können Sie dem ersten Argument "exclude glob patterns" hinzufügen:

```js
const modules = import.meta.glob(['./dir/*.js', '!**/bar.js'])
```

```js
// code produced by vite
const modules = {
  './dir/foo.js': () => import('./dir/foo.js'),
}
```

#### Benannte Importe

Es ist möglich, nur Teile der Module mit den `import` Optionen zu importieren.

```ts
const modules = import.meta.glob('./dir/*.js', { import: 'setup' })
```

```ts
// code produced by vite
const modules = {
  './dir/bar.js': () => import('./dir/bar.js').then((m) => m.setup),
  './dir/foo.js': () => import('./dir/foo.js').then((m) => m.setup),
}
```

In Kombination mit `eager` ist es sogar möglich, das Tree-Shaking für diese Module zu aktivieren.

```ts
const modules = import.meta.glob('./dir/*.js', {
  import: 'setup',
  eager: true,
})
```

```ts
// code produced by vite:
import { setup as __vite_glob_0_0 } from './dir/bar.js'
import { setup as __vite_glob_0_1 } from './dir/foo.js'
const modules = {
  './dir/bar.js': __vite_glob_0_0,
  './dir/foo.js': __vite_glob_0_1,
}
```

Setzen Sie `import` auf `default`, um den Standard-Export zu importieren.

```ts
const modules = import.meta.glob('./dir/*.js', {
  import: 'default',
  eager: true,
})
```

```ts
// code produced by vite:
import { default as __vite_glob_0_0 } from './dir/bar.js'
import { default as __vite_glob_0_1 } from './dir/foo.js'
const modules = {
  './dir/bar.js': __vite_glob_0_0,
  './dir/foo.js': __vite_glob_0_1,
}
```

#### Benutzerdefinierte Abfragen

Sie können auch die Option `query` verwenden, um Abfragen für Importe zu stellen, zum Beispiel um Assets [als String](/guide/assets.html#importing-asset-as-string) oder [als URL](/guide/assets.html#importing-asset-as-url) zu importieren:

```ts
const moduleStrings = import.meta.glob('./dir/*.svg', {
  query: '?raw',
  import: 'default',
})
const moduleUrls = import.meta.glob('./dir/*.svg', {
  query: '?url',
  import: 'default',
})
```

```ts
// code produced by vite:
const moduleStrings = {
  './dir/bar.svg': () => import('./dir/bar.svg?raw').then((m) => m['default']),
  './dir/foo.svg': () => import('./dir/foo.svg?raw').then((m) => m['default']),
}
const moduleUrls = {
  './dir/bar.svg': () => import('./dir/bar.svg?url').then((m) => m['default']),
  './dir/foo.svg': () => import('./dir/foo.svg?url').then((m) => m['default']),
}
```

You can also provide custom queries for other plugins to consume:

```ts
const modules = import.meta.glob('./dir/*.js', {
  query: { foo: 'bar', bar: true },
})
```

#### Import-Attribute {#import-attributes}

Wenn `experimental.importAttributes` aktiviert ist, können Sie mit der Option `with` Attribute an jeden generierten Import übergeben.

```js
const loadMessages = import.meta.glob('./messages/*.txt', {
  import: 'default',
  with: { type: 'text' },
})

const english = await loadMessages['./messages/en.txt']()
```

#### Basispfad

Sie können auch die `base`-Option nutzen, um einen Basispfad für Importe zu nutzen:

```ts twoslash
import 'vite/client'
// ---cut---
const modulesWithBase = import.meta.glob('./**/*.js', {
  base: './base',
})
```

```ts
// Von Vite erzeugter Code:
const modulesWithBase = {
  './dir/foo.js': () => import('./base/dir/foo.js'),
  './dir/bar.js': () => import('./base/dir/bar.js'),
}
```

Die `base`-Option kann nur ein Verzeichnispfad relativ zur importierenden Datei sein oder ein absoluter Pfad zum Root-Verzeichnis des Projekts. Aliase und virtuelle Module werden nicht unterstützt.

Nur die Globs, welche relative Pfade sind, werden als relativ zur aufgelösten Basis interpretiert.

Alle resultierenden Modulschlüssel werden so geändert, dass sie relativ zur Basis sind, sofern diese angegeben ist.

#### Groß-/Kleinschreibung beim Abgleich

Standardmäßig wird beim Glob-Abgleich zwischen Groß- und Kleinschreibung unterschieden. Mit der Option `caseSensitive` können Sie dieses Verhalten ändern:

```ts twoslash
import 'vite/client'
// ---cut---
const modules = import.meta.glob('./dir/module*.js', {
  caseSensitive: false,
})
```

Mit `caseSensitive: false` findet der Glob Dateien unabhängig von der Groß-/Kleinschreibung (z. B. werden `Module.js`, `module.js` und `MODULE.js` alle von `module*.js` erfasst).


### Glob Import Caveats

Beachten Sie dies:

- Dies ist ein reines Vite-Feature und kein Web- oder ES-Standard.
- Die glob-Muster werden wie Import-Spezifizierer behandelt: Sie müssen entweder relativ (beginnen mit `./`) oder absolut (beginnen mit `/`, aufgelöst relativ zum Projektroot) oder ein Alias-Pfad sein (siehe [Option `resolve.alias`](/config/shared-options.md#resolve-alias)).
- Der Glob-Abgleich erfolgt über [`tinyglobby`](https://github.com/SuperchupuDev/tinyglobby). Sehen Sie sich die Dokumenation für [unterstützte Glob-Muster an](https://superchupu.dev/tinyglobby/comparison).
- Sie sollten auch beachten, dass alle Argumente in `import.meta.glob` als Literale **übergeben werden müssen**. Sie können KEINE Variablen oder Ausdrücke in ihnen verwenden.

## Dynamischer Import

Ähnlich wie [glob-import](#glob-import), unterstützt Vite auch den dynamischen Import mit Variablen.

```ts
const module = await import(`./dir/${file}.js`, { with: { type: 'bytes' } })
```

Beachten Sie, dass Variablen nur Dateinamen eine Ebene tiefer darstellen. Wenn `file` `'foo/bar'` ist, würde der Import fehlschlagen. Für fortgeschrittene Anwendungen können Sie die Funktion [glob-import](#glob-import) verwenden.

Außerdem ist zu beachten, dass der dynamische Import den folgenden Regeln entsprechen muss, um gebündelt zu werden:

- Importe müssen mit `./`, `../` oder `#` starten: ``import(`./dir/${foo}.js`)`` ist gültig, aber ``import(`${foo}.js`)`` nicht.
- Importe müssen mit einer Dateiendung enden: ``import(`./dir/${foo}.js`)`` ist gültig, aber ``import(`./dir/${foo}`)`` nicht.
- Importe zum eigenen Verzeichnis müssen ein Muster für Dateinamen spezifizieren: ``import(`./prefix-${foo}.js`)`` ist gültig, aber ``import(`./${foo}.js`)`` nicht.
- Die Option `with` ist ein Objektliteral, das ausschließlich String-Literale als Werte enthält.

Diese Regeln werden erzwungen, um versehentliches Importieren von Dateien zu vermeiden, die nicht gebündelt werden sollen. Beispielsweise würde `import(foo)` ohne diese Regeln alles im Dateisystem importieren.

## WebAssembly

Vite unterstützt den Import vorkompilierter `.wasm`-Dateien auf zwei Arten: direkt als [ES-Modul](#esm-integration), wenn Sie nur die Exporte des Moduls benötigen, oder mit [`?init`](#manuelle-initialisierung), wenn Sie die Instanziierung explizit steuern möchten.

### ESM-Integration {#esm-integration}

Eine `.wasm`-Datei kann direkt importiert werden. Vite liest die Importe und Exporte des Moduls aus der Binärdatei, instanziiert es und stellt seine Exporte als benannte ES-Modul-Exporte bereit:

```js
import { add } from './add.wasm'

console.log(add(1, 2)) // 3
```

Deklariert das WebAssembly-Modul eigene Importe, löst Vite diese aus JavaScript-Modulen auf. Der Modulname jedes Imports wird als Import-Specifier behandelt (relativ zur `.wasm`-Datei aufgelöst), und die angeforderten Member werden automatisch mit der Instanz verbunden.

Dies folgt dem [WebAssembly/ES Module Integration Proposal](https://github.com/WebAssembly/esm-integration). Da ein WebAssembly-Modul asynchron instanziiert wird, verhält sich eine direkt importierte `.wasm`-Datei wie ein asynchrones Modul und erfordert Unterstützung für Top-Level-`await`.

Module werden mit aktivierten Proposals für [JS String Builtins](https://github.com/WebAssembly/js-string-builtins) und [Imported String Constants](https://github.com/WebAssembly/js-string-builtins) kompiliert, entsprechend dem Loader der WebAssembly/ES Module Integration.

::: tip TypeScript-Unterstützung

Da die Typen von `.wasm`-Dateien unbekannt sind, meldet TypeScript Fehler wie `Module '"*.wasm"' has no exported member 'add'`. Um das zu beheben, aktivieren Sie [`allowArbitraryExtensions`](https://www.typescriptlang.org/tsconfig/#allowArbitraryExtensions) in Ihrer `tsconfig.json` und legen neben Ihrer `.wasm`-Datei eine Deklarationsdatei an. Mit aktiviertem `allowArbitraryExtensions` sucht TypeScript beim Auflösen eines `.wasm`-Imports nach einer Deklarationsdatei mit dem Namen `{filename}.d.wasm.ts`. Für `add.wasm` legen Sie zum Beispiel `add.d.wasm.ts` an:

```ts [add.d.wasm.ts]
export function add(a: number, b: number): number
```

:::

::: details Unterstützung für Source Phase Imports

#### Source Phase Imports {#source-phase-imports}

Das ESM-Integration-Proposal definiert außerdem [Source Phase Imports](https://github.com/tc39/proposal-source-phase-imports) für `.wasm`-Dateien. Diese liefern Ihnen das kompilierte [`WebAssembly.Module`](https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface/Module), ohne es zu instanziieren, und überlassen die Instanziierung vollständig Ihnen. Dies ist der Standardweg, um die Kontrolle über die Instanziierung zu übernehmen, und wird die empfohlene Alternative zu [`?init`](#manual-initialization) sein, sobald [TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/#source-phase-imports) als stabile Version veröffentlicht ist:

```js
import source mod from './example.wasm'

// `mod` ist ein `WebAssembly.Module`; instanziieren Sie es, wann (und wie) Sie möchten
const instance = await WebAssembly.instantiate(mod)
instance.exports.test()
```

Da Ihnen die `WebAssembly.Instance` gehört, können Sie die eigenen Importe des Moduls bedienen und es so oft wie nötig instanziieren:

```js
import source mod from './example.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': {
    someFunc: () => {
      /* ... */
    },
  },
})
```

Auch die dynamische Form wird zum `WebAssembly.Module` aufgelöst:

```js
const mod = await import.source('./example.wasm')
```

:::

### Manuelle Initialisierung {#manual-initialization}

Wenn Sie steuern möchten, wann und wie das Modul instanziiert wird, importieren Sie es mit `?init`. Der Standardexport wird eine Initialisierungsfunktion sein, die ein Promise der [`WebAssembly.Instance`](https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface/Instance) zurückgibt:

```js
import init from './example.wasm?init'

init().then((instance) => {
  instance.exports.test()
})
```

Die init-Funktion kann auch ein importObject annehmen, das als zweites Argument an [`WebAssembly.instantiate`](https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface/instantiate) weitergegeben wird:

```js
init({
  imports: {
    someFunc: () => {
      /* ... */
    },
  },
}).then(() => {
  /* ... */
})
```

Im Produktions-Build werden `.wasm`-Dateien, die kleiner als `assetsInlineLimit` sind, als base64-Strings inlined. Andernfalls werden sie wie ein [statisches Asset](./assets) behandelt und bei Bedarf abgerufen.

::: warning Für den SSR-Build werden nur Laufzeitumgebungen unterstützt, die mit Node.js kompatibel sind

Auf Grund einer fehlenden universellen Möglichkeit eine Datei zu laden, ist die interne Implementierung für direkte `.wasm`-Importe, Source Phase Imports und `.wasm?init` auf das `node:fs`-Modul angewiesen. Das bedeutet, dass diese Features bei SSR-Builds nur in Laufzeitumgebungen funktioniert, die mit Node.js kompatibel sind.

:::

### Zugriff auf das WebAssembly-Modul

Wenn Sie Zugriff auf das "Modul"-Objekt benötigen, z.B. um es mehrfach zu instanziieren, verwenden Sie einen [expliziten URL-Import](./assets#explicit-url-imports), um das Asset aufzulösen, und führen Sie dann die Instanziierung durch:

```js
import wasmUrl from 'foo.wasm?url'

const main = async () => {
  const responsePromise = fetch(wasmUrl)
  const { module, instance } = await WebAssembly.instantiateStreaming(
    responsePromise
  )
  /* ... */
}

main()
```

## Web Workers

### Import mit Konstruktoren

Ein Web-Worker-Skript kann mit [`new Worker()`](https://developer.mozilla.org/en-US/docs/Web/API/Worker/Worker) und [`new SharedWorker()`](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker/SharedWorker) importiert werden. Im Vergleich zu den Worker-Suffixen lehnt sich diese Syntax näher an die Standards an und ist der **empfohlene** Weg, um Worker zu erstellen.

```ts
const worker = new Worker(new URL('./worker.js', import.meta.url))
```

Der Worker-Konstruktor akzeptiert auch Optionen, die verwendet werden können, um "Modul"-Arbeiter zu erstellen:

```ts
const worker = new Worker(new URL('./worker.js', import.meta.url), {
  type: 'module',
})
```

Die Erkennung von Workern funktioniert nur, wenn der Konstruktor `new URL()` direkt innerhalb der Deklaration `new Worker()` verwendet wird. Andernfalls wird er stattdessen als [statische Asset-URL](./assets#new-url-url-import-meta-url) behandelt. Außerdem müssen alle Optionsparameter statische Werte sein (d.h. String-Literale).

### Import mit Abfrage-Suffixen

Ein Webworker-Skript kann direkt importiert werden, indem man `?worker` oder `?sharedworker` an die Importanfrage anhängt. Der Standard-Export ist ein eigener Worker-Konstruktor:

```js
import MyWorker from './worker?worker'

const worker = new MyWorker()
```

Das Arbeitsskript kann auch ESM-`import`-Anweisungen anstelle von ìmportScripts()`Ω verwenden. **Anmerkung**: Während der Entwicklung ist dies auf [browser native support](https://caniuse.com/?search=module%20worker) angewiesen, aber für den Produktions-Build wird es wegkompiliert.

Standardmäßig wird das Arbeitsskript als separater Chunk im Produktions-Build ausgegeben. Wenn Sie den Worker als base64-String einbinden möchten, fügen Sie die Abfrage `inline` hinzu:

```js
import MyWorker from './worker?worker&inline'
```

Wenn Sie den Worker als URL abrufen möchten, fügen Sie die Abfrage `url` hinzu:

```js
import MyWorker from './worker?worker&url'
```

See [Worker Options](/config/worker-options.md) for details on configuring the bundling of all workers.

## Content Security Policy (CSP)

Für den Einsatz von CSP müssen aufgrund von Vite's Interna bestimmte Direktiven oder Configs gesetzt werden.

### [`'nonce-{RANDOM}'`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/Sources#nonce-base64-value)

Falls [`html.cspNonce`](/config/shared-options#html-cspnonce) gesetzt ist, fügt Vite ein nonce-Attribut mit dem angegebenen Wert zu allen `<script>`- und `<style>`-Tags sowie zu `<link>`-Tags für Stylesheets und Modul-Preloading hinzu. Falls diese Option gesetzt ist, fügt Vite außerdem ein Meta-Tag ein (`<meta property="csp-nonce" nonce="PLACEHOLDER" />`).

Der nonce-Wert eines Meta-Tags mit `property="csp-nonce"` wird von Vite bei Bedarf sowohl während der Entwicklung als auch nach dem Build verwendet.

:::warning
Stellen Sie sicher, dass Sie den Platzhalter bei jeder Anfrage durch einen eindeutigen Wert ersetzen. Dies ist wichtig, um zu verhindern, dass die Richtlinie einer Ressource umgangen wird, was sonst leicht möglich wäre.
:::

### [`data:`](<https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/Sources#scheme-source:~:text=schemes%20(not%20recommended).-,data%3A,-Allows%20data%3A>)

By default, during build, Vite inlines small assets as data URIs. Allowing `data:` for related directives (e.g. [`img-src`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/img-src), [`font-src`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/font-src)), or, disabling it by setting [`build.assetsInlineLimit: 0`](/config/build-options#build-assetsinlinelimit) is necessary.

:::warning
Do not allow `data:` for [`script-src`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src). It will allow injection of arbitrary scripts.
:::

## Lizenz

Vite kann während des Builds mit Hilfe der [`build.license`](/config/build-options.md#build-license)-Option eine Datei mit den Lizenzen aller Abhängigkeiten generieren. Sie kann zur Kenntlichmachung der, durch die App verwendeten, Abhängigkeiten genutzt werden.

```js twoslash [vite.config.js]
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    license: true,
  },
})
```

Dies generiert eine `.vite/license.md`-Datei mit einer Ausgabe die wie folgt aussehen könnte:

```md
# Licenses

The app bundles dependencies which contain the following licenses:

## dep-1 - 1.2.3 (CC0-1.0)

CC0 1.0 Universal

...

## dep-2 - 4.5.6 (MIT)

MIT License

...
```

Um die Datei an einem anderen Pfad bereitzustellen, kann beispielsweise `{ fileName: 'license.md' }` angegeben werden, damit sie durch `https://example.com/license.md` abgerufen werden kann. Für mehr Informationen, schauen Sie sich die [`build.license`](/config/build-options.md#build-license)-Dokumentation an.

## Build-Optimierungen

> Die unten aufgeführten Funktionen werden (mit Ausnahme der experimentellen Chunk-Import-Map-Funktion) automatisch als Teil des Build-Prozesses angewendet und müssen nicht explizit konfiguriert werden, es sei denn, Sie möchten sie deaktivieren.

### CSS-Code-Aufteilung

Vite extrahiert automatisch das CSS, das von Modulen in einem asynchronen Chunk verwendet wird, und erzeugt dafür eine separate Datei. Die CSS-Datei wird automatisch über einen `<link>`-Tag geladen, wenn der zugehörige asynchrone Chunk geladen wird, und der asynchrone Chunk wird garantiert erst ausgewertet, nachdem das CSS geladen wurde, um [FOUC](https://en.wikipedia.org/wiki/Flash_of_unstyled_content#:~:text=A%20flash%20of%20unstyled%20content,before%20all%20information%20is%20retrieved.) zu vermeiden.

Wenn Sie das gesamte CSS lieber in eine einzige Datei extrahiert haben möchten, können Sie die Aufteilung des CSS-Codes deaktivieren, indem Sie [`build.cssCodeSplit`](/config/build-options.md#build-csscodesplit) auf `false` setzen.

### Generierung von Preload-Direktiven

Vite generiert automatisch `<link rel="modulepreload">` Direktiven für Eintrags-Chunks und deren direkte Importe in der erstellten HTML.

### Asynchrones Laden von Chunks Optimierung

In realen Anwendungen erzeugt Rollup oft "gemeinsame" Chunks - Code, der von zwei oder mehreren anderen Chunks gemeinsam genutzt wird. In Kombination mit dynamischen Importen kommt es häufig zu folgendem Szenario:

<script setup>
import graphSvg from '../images/graph.svg?raw'
</script>
<svg-image :svg="graphSvg" />

In den nicht optimierten Szenarien muss der Browser beim Import des asynchronen Chunks "A" zunächst "A" anfordern und analysieren, bevor er herausfinden kann, dass er auch den gemeinsamen Chunk "C" benötigt. Dies führt zu einem zusätzlichen Netzwerk-Roundtrip:

```
Entry ---> A ---> C
```

Vite schreibt automatisch Code-getrennte dynamische Importaufrufe mit einem Vorladeschritt um, so dass, wenn "A" angefordert wird, "C" **parallel** abgerufen wird:

```
Entry ---> (A + C)
```

Es ist möglich, dass "C" weitere Importe hat, was im nicht optimierten Szenario zu noch mehr Roundtrips führen würde. Die Optimierung von Vite verfolgt alle direkten Importe, um die Roundtrips unabhängig von der Importtiefe vollständig zu eliminieren.

### Optimierung per Chunk-Import-Map {#chunk-import-map-optimization}

Um die Cache-Trefferquote von Chunks zu verbessern, kann Vite eine Import Map für Chunks erstellen. Dadurch wird das Problem der kaskadierenden Cache-Invalidierung vermieden, das bei ES-Modulen auftritt.

Betrachten Sie zum Beispiel folgendes Szenario:

```
Entry --> A ---> C
```

Wird `C` aktualisiert, muss eigentlich nur `C` invalidiert werden. Verweist `A` jedoch über eine normale URL in einem statischen Import auf `C` (d. h. der Hash von `C` ist in der URL enthalten), ändert sich der Inhalt von `A`, sodass auch `A` invalidiert werden müsste. Dasselbe gilt für `Entry`.

Mithilfe von Import Maps lässt sich dieses Problem vermeiden. Ist diese Optimierung aktiviert, erstellt Vite eine Import Map, die die ID jedes Chunks auf seine URL abbildet, und verwendet in den Import-Anweisungen die Chunk-ID statt der URL. So muss bei einer Aktualisierung nur der aktualisierte Chunk invalidiert werden, während die Chunks, die darauf verweisen, unverändert bleiben.

Beachten Sie, dass diese Optimierung derzeit nicht für CSS und Assets gilt. Wenn Sie ein Asset aktualisieren, werden die Chunks, die darauf verweisen, invalidiert. Die Invalidierung kaskadiert dabei jedoch nicht weiter, und der Chunk, der den invalidierten Chunk importiert, wird nicht invalidiert.

Um diese Funktion zu aktivieren, setzen Sie [`build.chunkImportMap`](/config/build-options.md#build-chunkimportmap) auf `true`.
