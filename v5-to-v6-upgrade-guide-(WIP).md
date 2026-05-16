## Overview
 
CCA@v6 upgrades the library from Angular 14 to Angular 20. Angular 14 is no longer supported, and this release moves Carbon Angular forward with the Angular ecosystem, giving developers greater flexibility and access to modern Angular features.

## General Changes

### Change Detection Strategy
 
All components now use `OnPush` change detection. This aligns with Angulars direction toward signals and the removal of Zone.js.

If your application relies on default change detection, you may need to explicitly trigger change detection `markForCheck` in your own components when state changes occur outside Angular's zone.

### Service Injection via `inject()`

All services inside Carbon Angular components are now injected using Angular's `inject()` function rather than constructor-based dependency injection.

**Backwards compatibility:** If you `extend` a Carbon Angular component, constructor injection will continue to work in v6. However, we recommend migrating your own components to use `inject()` as well, as constructor-based injection in extended components will be removed in a future major version.

**Before (v5):**
```typescript
@Component({ ... })
export class MyComponent extends Accordion {
  constructor(private myService: MyService, changeDetectorRef: ChangeDetectorRef) {
    super(changeDetectorRef);
  }
}
```

**After (v6, recommended):**
```typescript
@Component({ ... })
export class MyComponent extends Accordion {
  private myService = inject(MyService);
  // Can Access `ChangeDetectorRef` via this.changeDetctorRef
}
```

### Standalone Components

All Carbon Angular components are now available as standalone components. NgModule-based imports remain supported for backwards compatibility.

**Using a component as standalone (v6):**
```typescript
import { AccordionModule } from 'carbon-components-angular';

@Component({
  standalone: true,
  imports: [Accordion, AccordionItem], // Can still use AccordionModule
  ...
})
export class MyComponent {}
```

**Using via NgModule (still supported):**
```typescript
import { AccordionModule } from 'carbon-components-angular';

@NgModule({
  imports: [AccordionModule],
  ...
})
export class MyModule {}
```

### Control Flow Syntax

All component templates have been migrated from structural directives (`*ngIf`, `*ngFor`, `*ngSwitch`) to Angular's built-in control flow syntax (`@if`, `@for`, `@switch`). This is now the Angular standard as of Angular 17+ and the legacy directives are deprecated in Angular 20.

## Component Changes

### Date Picker / Date Picker Input
* Now applies wrapper class (`cds--form-item`) directly to the host
* Adds fluid support (Template change may impact styling)

### Select
* Now applies wrapper class (`cds--form-item`/`cds--select--fluid`) directly to the host

### Toggle
The `Toggle` component no longer extends the `Checkbox` component. Starting in v5, `Toggle` uses a `<button>` element internally to manage state rather than a `<checkbox>` input.