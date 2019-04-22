**Take a look at our [carbon-angular-starter](https://github.com/carbon-design-system/carbon-angular-starter) for a quickstart on v3**

# Additions
- `@carbon/icons-angular` ^10.1.0 is now a peer dependency
- `carbon-components` ^10.0.0

# Changes
- Default header styles are no longer supported, you must define you own heading/body styles using [typesets](https://www.carbondesignsystem.com/guidelines/typography/productive)
```scss
// Example
h1 {
    @include type-style('productive-heading-05');
}
```

# Removals
- Remove the `components-x` feature flag