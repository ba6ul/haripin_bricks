# auth_ui

Scaffolds the screens, widgets, and router that pair with the
[flutter_auth_kit](https://github.com/ba6ul/flutter_auth_kit) package:
login/signup screens, role selection, profile setup, the auth gate, and
a dashboard router.

This is boilerplate, not a dependency. Run it once, and from that point
the generated files belong to your app - edit them freely. **You're
expected to restyle these** (the hero section, colors, copy, layout,
whatever) to match your app. Changing how a screen looks never touches
`flutter_auth_kit` - the generated code only reaches into the package
through its public export (`package:flutter_auth_kit/flutter_auth_kit.dart`),
never into its internals, so front-end changes here can't break auth
logic and auth-logic changes can't force a rewrite of your screens.

Formerly named `auth_presentation` - renamed because "presentation
layer" in Clean Architecture terms usually includes state management
too, and that part (`AuthBloc`/`AppUserCubit`) deliberately stays in
`flutter_auth_kit`, not here. This brick is the view layer only.

## Prerequisites

Your project needs:

1. `flutter_auth_kit` added as a dependency (path, git, or pub.dev once published)
2. `haripin_core` and `haripin_uikit` generated first - the screens import their output directly:
   - `lib/utils/constants/colors.dart`, `sizes.dart`, `text_strings.dart` (from `haripin_core`)
   - `lib/utils/show_snackbar.dart`, `lib/utils/validators/validators.dart` (from `haripin_core`)
   - `lib/common/widgets/loader.dart` (from `haripin_uikit`)
3. `lib/features/dashboard/dashboard_routes.dart` (a `Map<UserRole, WidgetBuilder>` - see `DashboardRouter`'s doc comment in the generated `dashboard_router.dart`) - this one's always app-specific, no brick for it

If your project has these under different names or paths already,
generate anyway and adjust the import paths afterward - same as any
other scaffolding tool. Nothing here is bundled into the brick itself:
forcing a specific `colors.dart`/theme structure on a project that
already has its own is exactly what `haripin_core`/`haripin_uikit`
being separate, optional bricks avoids.

## Usage

```sh
mason make haripin_core -o .
mason make haripin_uikit -o .
mason make auth_ui -o .
```

Generates into `lib/features/auth/{config,data,presentation}` at your
current directory. Review the diff, wire `dashboard_routes.dart` to
your actual screens, then start restyling.
