# haripin_uikit

Reusable design-system pieces: the light/dark `ThemeData` assembly and
its widget themes (checkbox, elevated button, outlined button, text
theme), plus a `Loader` widget.

This is boilerplate, not a dependency. Run it once; from that point
the generated files belong to your app - restyle freely.

## Prerequisites

Depends on `haripin_core` being generated first (or an equivalent
`HColors`/`HSizes` at `lib/utils/constants/colors.dart` /`sizes.dart`) -
every widget theme here imports those directly.

## Usage

```sh
mason make haripin_core -o .   # first, if not already generated
mason make haripin_uikit -o .
```

Generates into `lib/utils/theme/` and `lib/common/widgets/` at your
current directory.

## What's included

- `lib/utils/theme/theme.dart` - `HAppTheme` (light/dark `ThemeData`)
- `lib/utils/theme/widget_theme/checkbox_theme.dart` - `HCheckboxTheme`
- `lib/utils/theme/widget_theme/elevetad_button.dart` - `HElevatedButtonTheme`
- `lib/utils/theme/widget_theme/outline_button.dart` - `HOutlinedButtonTheme`
- `lib/utils/theme/widget_theme/text_theme.dart` - `HTextTheme`
- `lib/common/widgets/loader.dart` - `Loader`
