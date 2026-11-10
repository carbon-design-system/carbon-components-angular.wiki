## General

CCA@v6 upgrades the library from Angular 14 to Angular 20, and drops support for Angular 14–19. The library now supports Angular 20, 21, and 22. Components are standalone, and most use `OnPush` change detection.

- Peer dependencies have been updated:
	- `@angular/common`, `@angular/core`, `@angular/forms`, `@angular/router`: `^20.0.0 || ^21.0.0 || ^22.0.0`
	- `rxjs`: `^7.4.0`
	- `@carbon/styles`: `^1.97.0`
- Follow the [Angular update guide](https://angular.dev/update-guide) to upgrade your application to Angular 20 before upgrading CCA.

> **Looking ahead to v7:** `@carbon/angular` will cover Carbon 12 and will be a complete rewrite, built on top of [Carbon Web Components](https://web-components.carbondesignsystem.com/). We'll share more details and a migration guide closer to its release.


## Common changes

#### Standalone components
- All components, directives, and pipes are now standalone and can be imported directly.
- Modules (`AccordionModule`, `ButtonModule`, etc.) are still supported, so no change is required.
- If you **declare** a CCA class in your own module (e.g., in a test bed), move it from `declarations` to `imports`.

Old:
```typescript
import { AccordionModule } from "carbon-components-angular";

@NgModule({
	imports: [AccordionModule]
})
export class MyModule {}
```

New:
```typescript
import { Accordion, AccordionItem } from "carbon-components-angular";

@Component({
	imports: [Accordion, AccordionItem], // `AccordionModule` still works too
	...
})
export class MyComponent {}
```

#### Change detection strategy (`OnPush`)
- Most components now use `OnPush` change detection. This aligns with Angular's move toward signals and zoneless apps.
	- Dialog/Overflow menu, File uploader, Label, Modal, Notification, Pagination, Slider, Table, Tabs, and UI Shell **still use the default strategy**.
- Do not mutate arrays or objects you pass to inputs. Pass a new reference instead.
- If you update component state programmatically (e.g., via `@ViewChild` or in dynamic components or tests), call `markForCheck()` or use `ComponentRef.setInput()`.

Old:
```typescript
this.items.push({ content: "New item" });
```

New:
```typescript
this.items = [...this.items, { content: "New item" }];
```

#### Dependency injection (`inject()`)
- All components, directives, and services now use Angular's `inject()` function instead of constructor injection.
- **Backwards compatible:** if you `extend` a CCA component, your existing `super(...)` call will still compile. The arguments are ignored, though, because dependencies are now resolved through `inject()`. Constructor injection in extended components will be removed in a future major version, so we recommend migrating to `inject()`.

Old:
```typescript
@Component({ ... })
export class MyComponent extends Accordion {
	constructor(private myService: MyService, changeDetectorRef: ChangeDetectorRef) {
		super(changeDetectorRef);
	}
}
```

New:
```typescript
@Component({ ... })
export class MyComponent extends Accordion {
	private myService = inject(MyService);
	// `ChangeDetectorRef` is still available via `this.changeDetectorRef`
}
```

#### Root-provided services
- `I18n`, `IconService`, `DocumentService`, and `AnimationFrameServiceSingleton` are now `providedIn: "root"`. Components provide any other services they need, so importing a module just for its providers is no longer necessary.
- These provider constants are deprecated, and you can remove them from your `providers` arrays if you have used them:
	- `I18N_SERVICE_PROVIDER`
	- `ICON_SERVICE_PROVIDER`
	- `DOCUMENT_SERVICE_PROVIDER`
	- `ANIMATION_FRAME_SERVICE_SINGLETON_PROVIDER`

#### Control flow syntax
- Internal templates now use the built-in control flow (`@if`, `@for`, `@switch`) instead of `*ngIf`, `*ngFor`, and `*ngSwitch`. Your own templates don't need to change.

#### Host classes
- Some components now apply their wrapper classes directly to the host element instead of an inner `div`. Update any custom CSS or DOM queries that target the old wrapper.

Old:
```html
<cds-select>
	<div class="cds--form-item">...</div>
</cds-select>
```

New:
```html
<cds-select class="cds--form-item">...</cds-select>
```

- Affected components: Combobox (fluid), Date Picker, Date Picker Input, Select.


## Changelog
Components that aren't listed here only need the [common changes](#common-changes) above.

- #### AI Label
	- `autoAlign` now defaults to `true`.

- #### Combobox
	- `cds--list-box__wrapper--fluid` is applied to the host when `fluid` is `true`.

- #### Context Menu
	- `cds-context-menu-group` now wraps its items in a `<ul role="group">` instead of setting `role="group"` on the host.

- #### Date Picker / Date Picker Input
	- `cds--form-item` is applied directly to the host.

- #### Dropdown
	- New `isOpen` input to control the open state.
	- `menuIsClosed` has been marked as deprecated. Use `isOpen` instead.

- #### Icon
	- `IconService` now registers the default icons itself, so `IconDirective` works without importing `IconModule`.

- #### Select
	- `cds--form-item` and `cds--select--fluid` are applied directly to the host.

- #### Toggle (breaking change)
	- `Toggle` no longer extends the `Checkbox` component. It has used a `<button role="switch">` internally since v5, not a checkbox input, so inheriting Checkbox's API no longer made sense.
	- The `ToggleState` enum is gone. Use a `boolean` instead.
	- The inputs and outputs it inherited from Checkbox are removed (`name`, `value`, `required`, `readOnly`, `indeterminate`, `helperText`, `invalid`, `warn`, `click`, etc.). Use `checked` / `checkedChange`, `ngModel`, or reactive forms.

	Old:
	```html
	<cds-toggle name="toggle" (click)="onClick()"></cds-toggle>
	```

	New:
	```html
	<cds-toggle [(checked)]="enabled" (checkedChange)="onChange($event)" />
	```

- #### UI Shell
	- `RouterLinkExtendedDirective` now extends `RouterLink` instead of `RouterLinkWithHref`, which was removed in Angular 16.


If you run into any issues with the migration, let us know on Slack.
