# 0.1.0

Renamed from `auth_presentation` to `auth_ui` - "presentation layer"
implied state management too, which stays in `flutter_auth_kit`; this
brick is the view layer only.

Initial release - straight copy of the presentation layer validated
against [multi-role-flutter-auth](https://github.com/ba6ul/multi-role-flutter-auth):
auth gate, login/signup screens, role selection, profile setup,
dashboard router, and the shared auth widgets (hero section, auth
fields, social buttons, sign-out button, account section).
