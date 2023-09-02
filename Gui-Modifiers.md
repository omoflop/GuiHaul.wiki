# Slots

**Id**: `slots`
```
{
  "any integer (1, 2, 3, etc...) also ranges (2-50, 4-16 etc..)" = (required) {
    "enabled" = boolean,
    "size" = int,
    "backgroundSprite" = String,
    "highlightSprite" = String,
    "highlightColor" = int,
    "x" = int,
    "y" = int,
    "absolute" = boolean
  }
}
```

# Paper Doll

**Id**: `paper_doll`
```
{
  "size" = int,
  "enabled" = boolean,
  "x" = int,
  "y" = int,
  "absolute" = boolean
}
```

# Gui Texture

**Id**: `gui_texture`
```
{
  "alignment" = dev.omo.guihaul.util.GuiAlignment,
  "shiftForRecipeBook" = boolean,
  "width" = int,
  "height" = int,
  "textureWidth" = int,
  "textureHeight" = int,
  "u" = int,
  "v" = int,
  "texture" = String,
  "enabled" = boolean,
  "x" = int,
  "y" = int,
  "absolute" = boolean
}
```

# Recipe Book

**Id**: `recipe_book`
```
{
  "width" = int,
  "height" = int,
  "textureWidth" = int,
  "textureHeight" = int,
  "u" = int,
  "v" = int,
  "texture" = String,
  "enabled" = boolean,
  "x" = int,
  "y" = int,
  "absolute" = boolean
}
```