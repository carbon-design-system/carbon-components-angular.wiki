**Take a look at our [carbon-angular-starter](https://github.com/carbon-design-system/carbon-angular-starter) for a quick start on v3**

# Additions
- `@carbon/icons-angular` ^10.1.0 is now a peer dependency
- `carbon-components` ^10.0.0

# Deprecations
- Search size `lg` has been deprecated and replaced by `xl`
- The `isExperimental` function will also be deprecated

# Changes
- `@carbon/icons-angular` now uses specific import paths for icons
```typescript
// Example... Replace
import { IconModule } from "@carbon/icons-angular";
// with the specific icon you are using
import { ChevronDown16Module } from "@carbon/icons-angular/lib/chevron--down/16";
```

- Default header styles are no longer supported, you must define your own heading/body styles using [typesets](https://www.carbondesignsystem.com/guidelines/typography/productive)
```scss
// Example
h1 {
    @include type-style('productive-heading-05');
}
```
- Banner has been replaced
  - NotificationModule replaces BannerModule
  - NotificationContent replaces BannerContent
  - Notification replaces Banner
  - Toast stays the same
- Switch has been replaced
  - ToggleModule replaces SwitchModule
  - ToggleChange replaces SwitchChange
  - ToggleState replaces SwitchState

# Removals
- Remove the `components-x` feature flag