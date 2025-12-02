# HTML Modules and Imports

This is a define-and-use system for HTML.<br>
It bridges the longstanding gap between just having a `<template>` element in HTML and actually reusing markup in HTML.
It takes the existing HTML `<template>` element as half the idea and complements it with the other half of a working module system for HTML.

It follows a simple model:

```html
<!-- Define once -->
<template def="card">
    <!--Arbitrary content -->
    <h2>Title</h2>
    <p>Body text</p>
</template>

<!-- Use anywhere -->
<import ref="card"></import>
```

It models the same define-and-use system that SVG has had for years via its `<defs>` and `<use>` elements,
and the component model offered across modern UI frameworks – but formalizes the paradigm as a native language feature.

The new authoring patterns enabled by this define-and-use model brings HTML up to parity
with the modern UI frameworks that preceded it. And it goes beyond as a language level capability:

* works across regular DOM, Web Components, and Shadow DOM
* resolves live as the DOM changes – supporting edit-in-the-browser workflows
* requires no compilation or tooling

This document is the formal specification of this capability.

First is a high-level cheatsheet — the vocabulary of the system at a glance.

---

## The Imports Cheatsheet

| Concept                        | Markup Form                                                         | Purpose                                                                           |
| ------------------------------ | ------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Define a module**            | `<template def="name">`                                             | Creates a reusable block of markup.                                               |
| **Import a module**            | `<import ref="name">`                                               | Slots a module’s contents into the import location.                               |
| **Import a specific fragment** | `<import ref="name#frag">`                                          | Imports only the named fragment.                                                  |
| **Import all fragments**       | `<import ref="name#"` or `<import ref="name">`                      | Imports all _non-module_ contents of the module.                                     |
| **Import a nested module**     | `<import ref="name/sub">`                                           | Imports a submodule declared inside another module.                               |
| **Scope a module locally**     | `<template def="name" scoped>`                                      | Scopes the definition to its immediate containing element instead of the global document. |
| **Load a module from a file**  | `<template def="name" src="/path/file.html">`                       | Fetches and materializes module contents as if written inline.                    |
| **Lazy-load a remote module**  | `<template def="name" src="/path/file.html" loading="lazy">`        | Loads the remote content only when first referenced.                              |
| **Inherit a sibling module**   | `<template def="name" inherits="a b c">`                            | Makes selected siblings appear as part of this module’s own definition.           |
| **Extend a sibling module**    | `<template def="name" extends="base">`                              | Treats another module as the base structure and layers new content on top.        |
| **Declare a base import path** | `<div importscontext="/path">`                                      | Makes relative imports resolve against a chosen module path.                      |
| **Name a base import path**    | `<div importscontext="/path" contextname="ctx">`                    | Explicitly route imports through a named context.                                 |
| **Use inside Shadow DOM**      | `<template def="name">` + `<import ref="name">` inside a shadow dom | The shadow root acts as its own module registry.                                  |

---

## The Concepts

### 1. Modules – The Structural Unit

A module is a `<template>` element with an addressable name specified by a `def` attribute.
Modules can contain arbitrary HTML – including other modules.

```html
<template def="card">
    <header def="header"></header>
    <p def="body"></p>
    <footer def="footer"></footer>

    <template def="nested">
        <div def="frag1"></div>
    </template>
</template>
```

This produces a module tree:

```
card
├─ header        (fragment: #header)
├─ p             (fragment: #body)
├─ footer        (fragment: #footer)
└─ template      (submodule: nested)
   └─ div        (fragment: #frag1)
```

#### 1.1 Fragments

Any piece of non-module content inside a module is considered a fragment.

Fragments may be:

- **Named** (e.g. `def="body"`)
- **Unnamed** (no `def`)

### 2. Module Registries – Where They Live

All modules map to a registry, depending their definition scope. Registries are exposed as `defs` on the document object and on local DOM nodes.

#### 2.1 Top-Level Modules

A module placed directly in the document (`<template def>`) maps to the document's `defs` registry:

```html
<template def="card">
    ...
</template>
<template def="card2">
    ...
</template>
```

```js
document.defs
  |
  + card
  + card2
```

#### 2.2 Scoped modules

A module scoped to an element using the `scoped` attribute (`<template def scoped>`) maps to the element's `defs` registry:

```html
<div>
    <template def="card3" scoped>
        ...
    </template>
</div>
```

```js
div.defs
  |
  + card3
```

Scoped modules are invisible to imports outside their host subtree.

#### 2.3 Shadow Roots

A shadow root acts as a “document context” for modules placed inside it. These modules map to the shadow root's `defs` registry:

```html
<host-element>
    #shadow-root
    <template def="card4">
        ...
    </template>
</host-element>
```

```js
host-element.shadowRoot.defs
  |
  + card4
```

### 3. Path System – How They Are Accessed

Modules are addressed using paths. Given a module registry like the below, the table that follows shows how paths work:

```html
<template def="card">
    <header def="header"></header>
    <p def="body"></p>
    <footer def="footer"></footer>

    <template def="nested">
        <div def="frag1"></div>
    </template>
</template>
```

| Path           | Resolves To                             |
| -------------- | --------------------------------------- |
| `card`         | → `<template def="card">`                 |
| `card/nested`  | → `<template def="nested">` inside `card` |
| `card#header`  | → `<header def="header">` inside `card`   |
| `card#`        | → Array of all fragments in `card` (`#header` + `#body` + `#footer`)        |

In the above table:

+ A bare identifier yields a root module in the registry.
    
    ```html
    card → <template def="card">
    ```

+ A multi-level path yields a nested module in the module tree.
    
    ```html
    card/nested → <template def="nested">
    ```

+ A path with a `#` qualifier yields a named fragment in the module tree.
    
    ```html
    card#header → <header def="header">
    ```

+ A path terminating in a hash yields all fragments in the module tree – both named and unnamed fragments.
    
    ```html
    card# → <header def="header"> + <p def="body"> + <footer def="footer">
    ```

This path system is traversable either declaratively via the `<import ref>` element or programmatically via the `import()` API.

```html
<import ref="card"></import>
```

```js
document.import("card");
```

OOHTML's path system supports both relative and absolute paths.

#### 3.1 Relative Paths

Relative paths begin without a leading slash (`/`) and are resolved upwards from the local context to the document context – or shadow root context, when called from within Shadow trees – returning the first match in scope.

```html
<template def="card">...</template>
<div>
    <template def="card" scoped>...</template>
    <import ref="card"></import>
</div>
<import ref="card"></import>
```

Above, the first `<import>` resolves from the local `div.defs` registry, the second `<import>` resolves from the global `document.defs` registry.

```js
document.querySelector("div").import("card");
document.import("card2");
```

Above, the first `import()` resolves from the local `div.defs` registry, the second `import()` resolves from the global `document.defs` registry.

#### 3.2 Absolute Paths

Absolute paths begin with a leading slash (`/`) and are resolved absolutely from the document context.

```html
<template def="card">...</template>
<div>
    <template def="card" scoped>...</template>
    <import ref="/card"></import>
</div>
<import ref="/card"></import>
```

Above, both `<import>`s resolve from the global `document.defs` registry.

```js
document.querySelector("div").import("/card");
document.import("/card2");
```

Above, both `import()`s resolve from the global `document.defs` registry.

#### 3.3 Imports Contexts

The addressing system has the concept of base paths. A base path at any level in the DOM qualifies all relative imports within its subtree. This is done using the `importscontext` attribute:

```html
<section importscontext="/card">
    <import ref="nested"></import>
</section>
```

Above, the base path – `"/card"` – plus the relative import path – `"nested"` – gives `"/card/nested"`.

Imports contexts may be nested, with each declaration acting as a base for sub declarations:

```html
<section importscontext="/card">
    <section importscontext="/nested">
        <import ref="#frag1"></import>
    </section>
</section>
```

Above, the base path – `"/card"` – plus the sub-base path – `"/nested"` – plus the final relative import path – `"#frag1"` – gives `"/card/nested#frag1"`.

The resolution semantics above are the same for programmatic imports:

```html
<section importscontext="/card">
    <section importscontext="/nested">
        <div></div>
    </section>
</section>
```

```js
document.querySelector("div").import("#frag1"); // /card/nested#frag1
document.import("/card/nested#frag1"); // /card/nested#frag1
```

For more explicit composition patterns, imports contexts may be named using the `contextname` attribute:

```html
<section importscontext="/card" contextname="context1">
    <section importscontext="/nested">
    </section>
</section>
```

Import paths can directly reference these contexts by name – using the `@` prefix:

```html
<section importscontext="/card" contextname="context1">
    <section importscontext="/nested">
        <import ref="@context1#header"></import>
    </section>
</section>
```

The above `<import>` would resolve to `"/card#header"`.

The programmatic import form also follows the same semantics.

---

## The Module System

The core of this system is the HTML `<template>` element. OOHTML simply makes it accessible via a `def` attribute.

OOHTML also extends the `<template>` element with additional attributes to support advanced authoring patterns.

### Remote Modules

Modules don’t have to be defined inline. A module element – `<template def>` – can point to an external HTML file using `src` and have its contents fetched and mounted as its module tree.

```html
<template def="card" src="/partials/card.html"></template>
```

An external module file is a simple HTML file – with no `<head>` or `<body>` requirement – that contains the exact same contents as the module's inline form:

```html
<!-- /partials/card.html -->
<header def="header"></header>
<p def="body"></p>
<footer def="footer"></footer>

<template def="nested">
    <div def="frag1"></div>
</template>
```

Post-loading and mouting, a remote module becomes indistinguishable from its inline form – having same module tree as its inline form:

```
card
├─ header        (fragment: #header)
├─ p             (fragment: #body)
├─ footer        (fragment: #footer)
└─ template      (submodule: nested)
   └─ div        (fragment: #frag1)
```

#### Loading Behavior

Remote modules load immediately upon being parsed. But network fetches may be deferred until they are actually needed using the `loading="lazy"` directive:

```html
<template def="card" src="/partials/card.html" loading="lazy"></template>
```

That defers fetching until the first time the module is accessed via `<import>` or `import()`:

```html
<section>
    <!-- First import triggers network load -->
    <import ref="/card#root"></import>
</section>
```

```js
// Also triggers load on first call if still pending
const handle = document.import("/card#root");
```

### Module Inheritance

Modules can reuse structure from their parent module tree. OOHTML provides two complementary options:

* **The `inherits` attribute** – lets a module **adopt named definitions** from its parent module tree
* **The `extends` attribute** – lets a module **mirror the structure** of a named module in its parent module tree

#### The `inherits` Attribute

`inherits` lets a module **adopt named definitions** from its parent module tree. Inherited definitions appear in the new module tree as though they were defined there.

```html
<template def="layout">
    <header def="header"></header>
    <footer def="footer"></footer>

    <template def="page" inherits="header footer">
        <main def="main"></main>
    </template>
</template>
```

The effective definition tree of the above becomes:

```text
layout
├─ header
├─ footer
└─ page
   ├─ header   (inherited live reference)
   ├─ footer   (inherited live reference)
   └─ main
```

The `inherits` attribute supports both module and fragment definitions:

  * **Module Identifier** (e.g. `inherits="common"`)
  * **Fragment Identifiers** (e.g. `inherits="#header #footer"`)

#### The `extends` Attribute

`extends` lets a module **mirror the structure** of a named module in its parent module tree. Extended modules have _their inner structure_ mirrored in the new module tree as though they were defined there.

```html
<template def="layout">
    <template def="common">
        <header def="header"></header>
        <footer def="footer"></footer>

        <template def="extra">
            <aside def="note"></aside>
        </template>
    </template>

    <template def="page" extends="common">
        <main def="main"></main>
    </template>
</template>
```

The effective definition tree of the above becomes:

```text
layout
├─ common
│  ├─ header
│  ├─ footer
│  └─ extra
│     └─ note
└─ page
   ├─ header   (from common)
   ├─ footer   (from common)
   ├─ extra    (submodule from common)
   │  └─ note
   └─ main
```

The `extends` attribute supports module definitions only:

* **Module Identifiers** (e.g. `extends="common"`)

#### Live Binding Behaviour

Both `inherits` and `extends` are live bindings. Changes to the referenced nodes in the source module tree are reflected live in the mirroring module tree.

## The Import System

Modules are definitions; imports are materializations of those definitions. The import system offers two complementary import mechanisms: the `<import>` element (declarative) and the `import()` API (programmatic).

### The `<import>` Element

The `<import>` element is the declarative face of the module system. It is a normal element in the document but takes a reference to a structure in the module registry. 

It resolves the path specified in its `ref` attribute and *slots* the referenced contents in its place in the document:

* locates the referenced module or fragment(s)
* clones the result
* *slots* them in its place in the document

Resolution happens synchronously as an `<import>` element is parsed or dynamically added to the DOM.

#### Path Resolution

Import paths work as described in the [Path System](#3-path-system--how-they-are-accessed). The `<import>` element instantiates what this path resolves to in the module registry. But it strictly adheres to instantiating a module's _fragments_ (contents); not the module itself nor its nested submodules. This happens with a simple normalization:

- when the reference path points to a module object itself, normalize to its fragments (e.g., `<import ref="card"></import>` → `<import ref="card#"></import>`).

**Declaration**

```html
<template def="card">
    <h2 def="header"></h2>
    <p def="body"></p>
    <footer></footer>
    <template def="nested"><div></div></template>
</template>

<import ref="card"></import>
```

**Resolution**

```html
<h2 def="header"></h2>
<p def="body"></p>
<footer></footer>
```

Direct fragment references naturally work without needing normalization – naturally resolving to a fragment node.

**Declaration**

```html
<import ref="card#body"></import>
```

**Resolution**

```html
<p def="body"></p>
```

#### Live Binding Behaviour

Both *pre-resolution* (before a reference path resolves) and *post-resolution* (after a reference path resolves), the `<import>` element maintains an active subscription to its reference in the registry. It automatically reflects patches to this registry location, and changes to the reference path itself:

- on module not found, it waits
- on module found, it resolves; the `<import>` element is replaced with resolved contents
- on module patched, it patches its own slotted copy *differentialy*
- on module lost, it dissolves; the `<import>` element is restored to its slot

The `<import>` element is effectively a *live* mirror of the module registry. This behaviour is the anchor for OOHTML's dynamic module graphs – supporting:

* asynchronous module loading over the network
* dynamically built/patched module trees – e.g. by a Hot Module Replacement (HMR) system

#### Placeholder Behaviour

An `<import>` element retains its place in the DOM in the event of non-resolution. It effectively becomes a dynamic placeholder for async parts of the document. Its placeholder behaviour can be leveraged for many things on the UI.

```html
<import class="fancy-placeholder" ref="transactions">
    Loading your transaction history...
</import>

<style>
    .fancy-placeholder {
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100px;
    }
</style>
```

---

### The Import API

The **HTMLImports API** is the programmatic primitive of the import system.

It gives you an imperative way to import module definitions for instantiation or manipulation. It is exposed both globally on top-level document contexts, and locally on DOM nodes:

- **on the `document` object** – as `document.import()`
- **on the `ShadowRoot` object** – as `shadowRoot.import()`
- **on DOM nodes** – as `element.import()`

Like its declarative counterpart, the `HTMLImports` API is context-aware and supports asynchronous module graphs:

- resolves module paths based on its location in the DOM tree
- supports live mode

#### Basic Usage

Each call returns a handle with a `value` property:

```js
const handle = document.import("/card#title");
console.log("title fragment:", handle.value); // <h2 def="title">…</h2> (or undefined if not found)
```

It optionally takes a callback as result handler:

```js
let value;
document.import("/card#title", (result) => {
    // Called synchrousnously the first time
    value = result;
});
console.log("title fragment:", value); // <h2 def="title">…</h2> (or undefined if not found)
```

If the reference path resolves at call time, `value` is the referenced module or fragment. If the reference path is an async module edge – arriving later from remote loading or programmatic injection, for example – `value` is initially `undefined`.

#### Path Resolution

Import paths work as described in the [Path System](#3-path-system--how-they-are-accessed). Unlike with the `<import>` element, no special normalization is applied. The path ending – as-is – determines the result type:

+ A bare _identifier_ ending returns a module object.
    
    ```html
    card → <template def="card">
    ```
    
    ```html
    card/nested → <template def="nested">
    ```

+ A _fragment_ ending (`#...`) returns a named fragment in the referenced module tree.
    
    ```html
    card#header → <header def="header">
    ```

+ A _wildcard_ ending (`#`) returns _an array_ of all fragments in the referenced module tree – both named and unnamed fragments.
    
    ```html
    card# → [<header def="header">, <p def="body">, <footer def="footer">]
    ```

The API also does not automatically clone the result nodes. This is left to the care of the caller.

##### Context-Awareness

`element.import(path, …)` behaves like `document.import()`, but when called with a relative path, it resolves upward from the element’s context to the document context – or shadow root context, when called from within Shadow trees – returning the first match in scope.

```html
<section importscontext="/card">
    <div id="host">
        <!-- card-local imports here resolve from /card… -->
    </div>
</section>
```

```js
const localNode = document.getElementById("host");

// Resolves relative to /card
const handle = localNode.import("#title"); // → /card#title

// Still possible to bypass the context:
const globalHandle = localNode.import("/other#title"); // → /other#title
```

This mirrors the behavior of `<import ref="…">`.

#### Live Imports

For async module graphs, you can subscribe to **live updates** of a module path using the `options.live` parameter:

```js
const handle = document.import("/card#title", { live: true });
console.log(handle.value); // initial resolved node or undefined
```

`handle.value` will continuously reflect changes in the referenced location in the module system. The Observer API may be used to observe the `value` property:

```js
// Observe changes over time
Observer.observe(handle, "value", e => {
    console.log("title changed:", e.value);
});
```

The _callback_ form of this API also takes the `options.live` parameter but emits results:

```js
document.import("/card#title", { live: true }, (node) => {
    console.log("title updated:", node);
});
```

In both forms, “live” mode means that result is re-emitted when the module graph changes or when the reference path changes due to changes in `importscontext` declarations:

- on module not found or lost, `value` === `undefined`
- on module found or gained, `value` === result
- on `importscontext` re-declarations, either of the above holds again

Live imports can be cancelled either:

* via the handle’s `abort()` method, or
* via a custom `AbortController` instance.

```js
const handle = document.import("/card#title", { live: true });

// Later…
handle.abort();
```

```js
// Custom AbortController
const controller = new AbortController();

const handle = document.import("/card#title", {
    live: true,
    signal: controller.signal,
});

// Later…
controller.abort();
```

---

## SSR

_**TODO**. You may want to look at the [SSR](#ssr) section of the old [HTML Imports](https://github.com/webqit/oohtml/tree/4.5.10?tab=readme-ov-file#declarative-module-imports) docs._