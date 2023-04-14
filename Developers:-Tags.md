# Item Tags
For compatible crafting with other mods, some common items are saved in Forge item tags. 
This folder can be seen in `resources/data/forge/tags/items/`. In recipes for MineCafe, these tags are used instead of referring to specific items, if applicable.


### Example: Blueberry Pie Slice Recipe

This recipe Json file below uses `"tag": "forge:crops/blueberry` rather than `"item": "minecafe:blueberry"`. 

This is for if a user is playing with another mod that adds a blueberry crop, and that other mod added their blueberry item to the proper forge tag of `crops/blueberry`, then the recipe can be used with either blueberry item.

```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "key": {
    "A": { "tag": "forge:crops/blueberry" },
    "S": { "tag": "forge:sugar" },
    "R": { "item": "minecafe:pie_crust" }
  },
  "pattern": [
    "ASA",
    "AAA",
    " R "
  ],
  "result": {
    "item": "minecafe:blueberry_pie_slice",
    "count": 4
  }
}
```
 
This is better for the end user, as they won't have to find a *specific* blueberry crop for a specific mod if they already have a blueberry crop, and they won't have to maintain multiple crops of the same item. 

But, this *relies* on **Mod Developers adding their common items to the proper forge tags!**

## MineCafe Item Tag Structure

MineCafe follows the folder structure below, as seen in several other food mods. This is to increase recipe compatibility between food mods. 

```
my-app/
├─ butter/
│  ├─ butter.json
├─ chocolate/
│  ├─ chocolate.json
├─ cream/
│  ├─ cream.json
├─ crops/
│  ├─ acai.json
│  ├─ avocado.json
│  ├─ banana.json
│  ├─ blueberry.json
│  ├─ ...
├─ butter.json
├─ caramel.json
├─ chocolate.json
├─ cream.json
├─ crops.json
├─ fruits.json
```
In the `crops` folder, each fruit has a tag. 
These are all then added into the `crops.json` file for the "crops" tag. The `butter.json` file holds the "butter" tag items, same with `caramel.json`, `chocolate.json`, and `cream.json`.
