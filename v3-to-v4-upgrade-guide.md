# Additions
#### `open` input in modal

The `ibm-modal` now requires an `open` attribute. This attribute allows for better control over the visibility of the modal. If you're using a modal component that extends `BaseModal` all you need to do is add `[open]="open"` to the `ibm-modal` component in your template.

Old:
```html
<ibm-modal>
    <!-- snip -->
</modal>
```

New:
```html
<ibm-modal [open]="open">
    <!-- snip -->
</ibm-modal>
```

#### Simpler modal usage option
The `ibm-modal` component can now be used in a standard component template, and does not required the use of the `ModalService` or extending `BaseModal`. `ModalService` is still available and recommended as an easy way to encapsulate your modal code, or open our data driven modals such as the `AlertModal`.

Example:
```
<!-- component template -->
<ibm-modal [open]="showModal">
    <!-- modal contents -->
</ibm-modal>
<!-- component template -->
```

#### `open` input in overflow menu
The `ibm-overflow-menu` component now supports an `open` input to allow for programmatic control over the open/closed state of the menu.

Example:
```
<ibm-overflow-menu [open]="menuOpen">
    <!-- menu items here -->
</ibm-overflow-menu>
```

#### `isOpen` input in dialog (Tooltip an Overflow menu directives)
Example:
```
```

# Deprecations
- thing

# Changes
#### `DialogService` refactor
- thing

# Removals
- thing