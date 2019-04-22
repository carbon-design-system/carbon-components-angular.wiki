**Take a look at our [carbon-angular-starter](https://github.com/carbon-design-system/carbon-angular-starter) for a quickstart on v3**

# Additions
- `carbon-components` ^10.0.0
- `@carbon/icons-angular` ^10.1.0 is now a peer dependency

# Changes
- Default header styles are no longer supported, you must define you own heading/body styles using [typesets](https://www.carbondesignsystem.com/guidelines/typography/productive)
```scss
// Example
h1 {
    @include type-style('productive-heading-05');
}
```

# Removals
- Remove the experimental feature flag