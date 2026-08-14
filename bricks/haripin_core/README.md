# haripin_core

App-wide foundations - the stuff almost every app needs and shouldn't
be rewritten from scratch each time: colors, sizes, text strings,
form validators, small helpers, and an API-key/config loading pattern.

This is boilerplate, not a dependency. Run it once; from that point
the generated files belong to your app. Edit the color values, add
your own text strings, extend the validators - that's the point.

**No UI components and no auth logic here.** Reusable widgets belong
in `haripin_uikit` (which depends on this brick's colors/sizes). Auth
belongs in the separate `flutter_auth_kit` package + `auth_ui` brick.

## Usage

```sh
mason make haripin_core -o .
```

Generates into `lib/core/config/` and `lib/utils/{constants,validators,helper}/`
at your current directory.

## What's included

- `lib/utils/constants/colors.dart` - `HColors`
- `lib/utils/constants/sizes.dart` - `HSizes`
- `lib/utils/constants/text_strings.dart` - `HTexts`
- `lib/utils/validators/validators.dart` - `HValidator`
- `lib/utils/helper/helper_funtion.dart` - `HHelperFunctions`
- `lib/utils/show_snackbar.dart` - `showSnackBar(context, message)`
- `lib/core/config/api_keys.dart` - `ApiKeys`, loads from `.env` via `flutter_dotenv`
  (currently shaped around `SUPABASE_URL`/`SUPABASE_ANON_KEY` - adjust
  for your own project's env vars after generating)
