# Angular Responsive Navbar Example

This folder contains a drop-in Angular component that implements a responsive five-tab navigation bar (`Home`, `About Us`, `Services`, `Policy`, and `Contact Us`). It uses only Angular core + the router, so it works in any CLI-generated project without additional libraries.

## How to use

1. Copy `src/app/navbar` into your existing Angular project's `src/app/` folder.
2. Declare (or standalone import) `NavbarComponent` in your module, or register it in a standalone component's `imports`.
3. Replace your current shell markup (typically in `app.component.html`) with the snippet in `src/app/app.component.html`, or simply drop `<app-navbar></app-navbar>` wherever you need the navigation.
4. Wire the `path` entries in `navbar.component.ts` to the actual routes defined in your app's router configuration.
5. Ensure `RouterModule` is imported in the module hosting the navbar so `routerLink` and `routerLinkActive` work.

The accompanying SCSS (`navbar.component.scss`) provides a desktop layout with inline tabs and collapses into a hamburger-driven accordion menu below 768px. Update the CSS variables at the top of the stylesheet to align colors and spacing with your brand system.

If you are starting from scratch, this folder also includes minimal `app.component.*`, `app.module.ts`, and `main.ts` files so you can run the example via the standard Angular CLI commands:

```bash
npm install
ng serve
```

> **Note:** Routes in `app.module.ts` are left empty (`RouterModule.forRoot([])`). Populate them with your real route definitions to activate navigation targets.
