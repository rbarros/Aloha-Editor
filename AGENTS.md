# AGENTS.md

## Cursor Cloud specific instructions

### What this project is

Aloha Editor is a client-side **HTML5 WYSIWYG rich-text editor** library (JavaScript, AMD/`require.js`).
It is a browser library, not a server app: the editor runs **directly from the unminified sources in `src/`**,
loaded in the browser via `require.js`. No build step is required for day-to-day development — you edit files
under `src/` and refresh the browser. Vendored dependencies (jQuery, require.js, QUnit) are committed under
`src/lib/vendor` and `src/test/vendor`, so there is no package-manager install step.

Toolchains available in the environment: Node.js 22, Java 21, Maven 3.8.7. `php` is **not** installed (only the
optional i18n `build/gengo/*.php` scripts and the JSDoc API build use it).

### Run the editor (development)

Serve `src/` over HTTP and open a demo in the browser (opening the HTML files via `file://` will not work
because of `require.js` / AJAX loading):

```
cd src && python3 -m http.server 8000
```

Then open e.g. `http://localhost:8000/demo/simple/index.html`. Other demos live under `src/demo/*`
(`demo-app`, `boilerplate`, `world`, `block`, ...). Clicking into editable content brings up the floating
Aloha formatting toolbar (Bold/Italic/headings/links/etc.).

### Tests (QUnit, browser-based)

There is **no CLI test runner** — tests are QUnit suites that run in the browser. With `src/` served (see above),
open `http://localhost:8000/test/index.html` for the suite index, or a specific suite such as
`http://localhost:8000/test/unit/core.html`. QUnit shows the pass/fail summary at the top of the page.
(The `testswarm` inject in the test HTML only activates when a `?swarmURL=` query param is present; ignore it.)

### Lint (jslint4java via Maven)

The **full Maven lifecycle (`mvn test` / `mvn package`) is broken on Java 21**: the ancient `wro4j-maven-plugin`
1.4.7 minification/LESS-CSS step fails (ServiceLoader / `defineClass` module incompatibility). That step is
production packaging and is not needed for development. Run the lint goal **directly** instead:

```
mvn -B com.googlecode.jslint4java:jslint4java-maven-plugin:2.0.2:lint
```

This lints `src/` (excluding `vendor`/`shared`). `failOnError` is `false` by default, so it prints problems and
still reports `BUILD SUCCESS`. All required plugins/deps come from Maven Central and are cached in `~/.m2`.
(The `archiva.gentics.com` repo referenced in `pom.xml` is only for `distributionManagement`/deploy and is dead;
it is irrelevant to building or linting.)

### JS optimize build (requirejs)

The dev-usable JS build is the `require.js` optimizer, run directly with Node (no Maven needed):

```
node build/r.js -o build/aloha/build-profile-with-common-plugins.js
```

(or `build-profile-with-common-extra-plugins.js`). Output is written under `target/` (git-ignored). The full
Maven-produced minified/"bare" bundles + compiled CSS do not build on Java 21 — that is production packaging.

### pre-commit hook

`.githooks/pre-commit` rejects `debugger`/`alert(`/`console.log` in staged diffs and runs a global `jslint` CLI on
changed `.js` files. It is not wired up by default (no `core.hooksPath`) and the global `jslint` CLI is not installed.
