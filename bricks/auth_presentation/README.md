# auth_presentation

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

## Prerequisites

Your project needs:

1. `flutter_auth_kit` added as a dependency (path, git, or pub.dev once published)
2. A `user_role.dart`-compatible `UserRole` enum (comes from `flutter_auth_kit`)
3. These files at these paths, since the generated screens import them directly:
   - `lib/utils/constants/colors.dart`
   - `lib/utils/constants/sizes.dart`
   - `lib/utils/constants/text_strings.dart`
   - `lib/utils/show_snackbar.dart`
   - `lib/utils/validators/validators.dart`
   - `lib/common/widgets/loader.dart`
   - `lib/features/dashboard/dashboard_routes.dart` (a `Map<UserRole, WidgetBuilder>` - see `DashboardRouter`'s doc comment in the generated `dashboard_router.dart`)

If your project doesn't have those yet (or has them under different
names), generate anyway and adjust the import paths afterward - same
as any other scaffolding tool. This is intentionally not bundled into
the brick: forcing a specific `colors.dart`/theme structure on a
project that already has its own is exactly the problem this brick
avoids.

## Usage

```sh
mason make auth_presentation -o .
```

Generates into `lib/features/auth/{config,data,presentation}` at your
current directory. Review the diff, wire `dashboard_routes.dart` to
your actual screens, then start restyling.
