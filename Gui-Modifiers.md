# Builtin
## Slot Range

**Description**: Similar to [[Slot|Gui Modifiers#Slot]], but applies to a range of slots instead

**Id**: `builtin:slot_range`

**Arguments**:

* `boolean` absolute 
* `int` height 
* `IntegerRange` *[[?|Property Types#IntegerRange]]* range **(required)**
* `int` width 
* `int` x 
* `int` y 
## Slot

**Description**: Modifies the properties of a specified slot

**Id**: `builtin:slot`

**Arguments**:

* `boolean` absolute 
* `int` height 
* `int` slot_id **(required)**
* `int` width 
* `int` x 
* `int` y 
## Slot Batch

**Description**: Similar to [[Slot|Gui Modifiers#Slot]], but automagically arranges the slots in a specified pattern, optionally with spacing

**Id**: `builtin:slot_batch`

**Arguments**:

* `boolean` absolute 
* `int` height 
* `IntegerRange` *[[?|Property Types#IntegerRange]]* range **(required)**
* `int` slots_per_row 
* `int` width 
* `int` x 
* `int` x_spacing 
* `int` y 
* `int` y_spacing 
## Recipe Book Button

**Description**: Modifies properties of the recipe book button

**Id**: `builtin:recipe_book_button`

**Arguments**:

* `boolean` absolute 
* `int` height 
* `int` hovered_v_offset 
* `Identifier` *[[?|Property Types#Identifier]]* texture 
* `int` u 
* `int` v 
* `boolean` visible 
* `int` width 
* `int` x 
* `int` y 
## Paper Doll

**Description**: Modifies the position, size, and visibility of the paper doll seen in the inventory

**Id**: `builtin:paper_doll`

**Arguments**:

* `boolean` absolute 
* `int` size 
* `boolean` visible 
* `int` x 
* `int` y 
