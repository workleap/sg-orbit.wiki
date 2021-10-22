## Packages breaking changes

### Deprecation

* `@orbit-ui/fonts`, `@orbit-ui/foundation`, `@orbit-ui/css-normalize`, `@orbit-ui/react-components` and `@orbit-ui/react` packages have been deprecated and will be deleted soon.
* `@orbit-ui/react-components` have been renamed to `@orbit-ui/components`.
* `@orbit-ui/react` have been renamed to `@sharegate/orbit-ui`.

> ShareGate font is now included in Orbit bundle package. Orbit foundation variables have been replaced by a combination of a theme object and a JavaScript utility function called `createThemeVars()` which dynamically render CSS variables at runtime based on the theme object values.

### Repurposed

* `@orbit-ui/tachyons` have been moved out of Orbit repository (and Orbit bundle package) and repurposed as a legacy package to favor a new CSS in JS approach.

> The purpose of `@orbit-ui/tachyons` is to help apps progressively migrate from Tachyons to CSS in JS. The package includes Orbit legacy customized version of the Tachyons atomic CSS library and Orbit legacy CSS normalize. For more information, please have a look at the at [the package documentation](https://github.com/gsoft-inc/sg-orbit-tachyons).

### Additions

* `@orbit-ui/css` is a new package which contains ShareGate font and some CSS to bootstrap an app with Orbit.
* `@orbit-ui/components` and `@sharegate/orbit-ui` packages are also new.

> The [installation instructions](https://orbit.sharegate.design/?path=/docs/installation--page) have been updated to reflect all these changes. Please have a look.

> All imports for Orbit components should now be done from `@sharegate/orbit-ui` instead of `@orbit-ui/react-components`.

## Foundation breaking changes

* All scales are now expressed with sequential numbers.
  * Orbit Spacing scale is now expressed with sequential numbers from 1 to 13 instead of Nato phonetic alphabet.
  * Orbit Color scales are now expressed with sequential numbers from 1 to 13 instead of 50, 100, 200, 300, ...
  * Orbit Shadows are now expression with sequential numbers from 1 to 4 instead of 100, 200, 300, 400.
* All Orbit foundation variables have been renamed, please have a look at the following documentation.
* Widths and Heights are now using a new Sizing scale instead of the Spacing scale.

## Components breaking changes

* `@orbit-ui/react-components` have been renamed to `@orbit-ui/components`.
* All components import should now be done from `@sharegate/orbit-ui`.
* The "as" prop have been deprecrated for all components. Use the `as()` function instead. For more information, [have a look at the `as()` function documentation](https://orbit.sharegate.design/?path=/docs/as--page).

### Buttons

* In preparation for the new DA, the buttons components "variant" and "color" props have been merge into a single "variant" prop and. The variations have been reduced to "primary", "secondary", "tertiary" and "danger".
   * "primary" is a solid button with a pill shape and a primary background color
   * "secondary" is an outline button
   * "tertiary" is a ghost button
   * "danger" is a solid button with a pill shape and a red background color
* `<IconButton>` now have a circular shape by default.

### Image

* The `fit` prop have been renamed to `objectFit`.
* The `position` prop have been renamed to `objectPosition`.
* The `size` prop have been removed.

### Illustration

* The `color` prop have been removed. Use the `backgroundColor` prop instead.

### Lozenge

* The `color` prop have been renamed to `variant`.

### TextLink

* The `color` prop have been renamed to `variant`.
  * The "inherit" value is not available anymore. If you need a `<TextLink>` to inherit it's parent color, use `color="inherit"` instead.

### Paragraph

* The `<P>` component is not an alias for `<Paragraph>` anymore. It's now the equivalent of a native HTML P element. Do not use `<P>` as a `<Paragraph>` alias anymore.

### Accordion

* The `<Accordion>` component now accept an `<Heading>` component instead of an `<Header>` component. Provide either a `<H1>`, `<H2>`, `<H3>`, `<H4>`, `<H5>` or `<H6>` components to an `<Accordion>` component.

### Heading

* `<H1>`, `<H2>`, `<H3>`, `<H4>`, `<H5>`, `<H6>` components doesn't have a default size anymore.

### Row

* `<Row>` component doesn't exist anymore. Use an `<Inline>` or `<Grid>` component instead.

## What's new?

### CSS in JS

As stated earlier Tachyons have been deprecated in favor of a CSS in JS approach. Tachyons have been of great services but a few problems were persisting.

* The library was not maintained anymore and new CSS features were not added.
* Tachyons CLI was not maintained anymore and rely on an old version of PostCSS which is incompatible with the new PostCSS stack.
* Tachyons learning curve have always been high for newcomers. Furthermore, it was accentuted everytime we added new custom classes to our customized version of Tachyons.
* Documentation was split on Tachyons original website and Orbit website.

Rewriting Orbit to TypeScript opened the door to CSS in JS. You can now apply style to an element by adding CSS property directly on your React component. All CSS properties are discovererable with TypeScript intellisense. 

That's neat! But what is even neater (is it a thing!?!) is that TypeScript intellisense will also suggest all Orbit CSS foundation values applicable to that CSS property. 

Writing CSS have never been easier.

Here's a few example:

```
<Div backgroundColor="sunray-10">
   Hello world!
</Div>

<Div width={10}>
   Hello world!
</Div>

<Div border="cloud-10">
   Hello world!
</Div>

<Div paddingX={4}>
   Hello world!
</Div>
```

To enable the styling of native HTML elements we added a new set of Orbit components:

* `<A>`
* `<Adress>`
* `<Article>`
* `<Aside>`
* `<Button>`
* `<Div>`
* `<Footer>`
* `<Header>`
* `<Img>`
* `<Input>`
* `<List>`
* `<Main>`
* `<Nav>`
* `<Section>`
* `<Span>`
* `<Table>`

You can find the styled system documentation [HERE].

### CSS Normalize

Orbit legacy CSS normalize have been removed. Still, we do need to normalize our HTML elements. We always felt like globally normalizing ALL the elements was not the right way to do it. Only our OWN elements should be affected by our normalize code. We never did it felt quite to ask developers to manually add a normalizing class to every HTML elements they add. Our new CSS in JS initiative already required to introduce Orbit own's HTML element components. Therefore we rode the bus and also added scoped CSS normalize to these components.

> To benefit from Orbit CSS normalize, make sure you prefer Orbit HTML elements components to native DOM elements.

### Responsive

Our new CSS in JS implementation have unlock the possibility of adding a super intuitive responsive syntax.

All Orbit style props support an alternative responsive syntax to configure up to 5 responsive values per props. For more informations about the available breakpoints and the responsive syntax have a look at [OUR RESPONSIVE DOCUMENTATION].

Here's a quick example:

```
<Div backgroundColor={{ base: "sunray-10", md: "primary-10", xl: "#008080" }}>
  Hello world!
</Div>
```

👉 AND all Orbit components are now responsive by default!

### Layout components

New layout container components have been added to Orbit:

* [Grid](https://orbit.sharegate.design/?path=/docs/grid--areas) for [CSS grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) layout.
* [Flex](https://orbit.sharegate.design/?path=/docs/flex--horizontal) for [CSS flex](https://developer.mozilla.org/en-US/docs/Glossary/Flex_Container) layout.
* [Inline](https://orbit.sharegate.design/?path=/docs/flex--horizontal#inline), for super easy horizontal flex layout.
* [Stack](https://orbit.sharegate.design/?path=/docs/flex--horizontal#stack), for super easy vertical flex layout.

### Sizing scale

Previously all spacing and dimensions properties were using the same [Spacing scale](https://orbit.sharegate.design/?path=/docs/spacing--page). The Spacing scale was never matching ShareGate apps dimensions needs. Therefore, we added a new [Sizing scale](https://orbit.sharegate.design/?path=/docs/sizing--page) which is more appropriate for properties like `width` and `height`.

