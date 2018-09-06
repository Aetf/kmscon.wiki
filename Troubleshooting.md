# Troubleshooting

## TOC
* [Unicode Fonts](#unicode-fonts)  
  * [Some symbols are internally rendered bigger and then some small part of that rendered glyph is displayed](#some-symbols-are-internally-rendered-bigger-and-then-some-small-part-of-that-rendered-glyph-is-displayed)

## Unicode Fonts

### Some symbols are internally rendered bigger and then some small part of that rendered glyph is displayed
Detailed in [#11](/Aetf/kmscon/issues/11)
> So "new" bitmap-fonts -- those that might have "CBDT Data Tables" in them -- and their scaling seems to be the culprit.

> Temporary "workaround" but with some bugs in character width too: use Symbola Font.
The Symbola Font is a more "normal" font and has exotic symbols and emojis like 🦖
but the Symbola raptor is incomplete too on : only the left half of the glyph is displayed.