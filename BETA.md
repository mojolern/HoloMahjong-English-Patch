# Lightweight Translator Beta

This branch replaces XUnity AutoTranslator with a HoloMahjong-specific BepInEx plugin.
Stable remains the default channel.

## Select a channel

Open `BepInEx/config/mojolern.holomahjong.autoupdater.cfg` and set:

```ini
Channel = Beta
```

Use `Channel = Stable` to return to XUnity on the next launch. The updater toggles the
translation-engine entry points without deleting either installation, so switching is reversible.

The beta keeps BepInEx, the responsive UI plugin, numbered tiles, existing manual translations,
rich-text tags, and explicit dialogue line breaks. Unseen text is not sent to Google during this
initial beta; it remains Japanese until added to the reviewed translation files.
