# BH 1.9.9 Pre-release Notes

## New Features

### Item Descriptions

Item descriptions allow users to add custom descriptions to items. For example, we can set a line describing how to make a Hoto runeword with an eligible flail (below).

![](https://cdn.discordapp.com/attachments/524426475957387264/700332221252501604/unknown.png)

Item descriptions are added using curly braces `{}`. The above description was created with the following line.
```
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: {%WHITE%Heart of the Oak: %ORANGE%KoVexPulThul}
```
It is also valid to set the description in the same line as the item name or item `MAP` actions. For example:
```
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: %NAME%%MAP%{%WHITE%Heart of the Oak: %ORANGE%KoVexPulThul}
```
Descriptions are processed separately from name and map actions, so a line with only a description will not set an ignore rule. For example, the following would still result in the item being visible in game.
```
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: {%WHITE%Heart of the Oak: %ORANGE%KoVexPulThul}
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: %NAME%
```
Descriptions do not white list items. So an item with only a description can still be hidden. For example:
```
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: {%WHITE%Heart of the Oak: %ORANGE%KoVexPulThul}
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]:
```
Descriptions support any keywords that the normal item name does with the exception of `%CONTINUE%`. The `%CONTINUE%` keyword is not valid inside curly braces, but it can still be used outside curly braces to further modify descriptions. For example:
```
ItemDisplay[NMAG !RW (fla OR 9fl OR 7fl) SOCK=4]: {%WHITE%Heart of the Oak: %ORANGE%KoVexPulThul}%CONTINUE%
ItemDisplay[NMAG !RW ETH fla SOCK=4]: {%NAME% (best base)}
```
Above, the description will be "Heart of the Oak: KoVexPulThul (best base)" for an eth 4 socket flail. The `%NAME%` keyword becomes a replacement token for the description up to that point.

### Native ilvl display

The item level is now displayed within the item properties. Similarly, affix level is shown for magic, rare, and crafted quality items. Affix level is only shown if it is different than item level. Additionally, the user must set "Advanced Item Display" and "Show iLvl" for these features to be active. Below shows some rare gloves with item level and affix level display.

![image](https://user-images.githubusercontent.com/39288882/77383136-54b90400-6d3f-11ea-91d8-554a44c610a3.png)

### In-game item filter modes

This release adds support in game filter modes. The in-game menu supports four options for "Filter Level": None, Minimal, Moderate, and Aggressive. It is up to the BH.cfg to set the behavior for the filter modes. There is a new keyword `FILTLVL` to support these modes. The modes described previously correspond to `FILTLVL` 0, 1, 2, and 3, respectively.

Here's an example of what can be done using the "Filter Level":

![image](https://user-images.githubusercontent.com/39288882/79245509-0aeaa780-7e2d-11ea-889a-d3ee75073c5a.png)

The skull cap is blocked when the filter level is set to moderate but not when it is set to None. This is because of the `FILTLVL>0` condition in the blocking line. A setting of `None` corresponds to 0, `Moderate` to 1, and `Aggressive` to 2.


### In-game configurable ping levels

The "Ping Level" allows the user to control which lines in the config will ping and be drawn on the map. There is a new keyword, `TIER-x` that supports this. For example:

![image](https://user-images.githubusercontent.com/39288882/79245919-a24ffa80-7e2d-11ea-968a-e620e0972b7c.png)

![image](https://user-images.githubusercontent.com/39288882/79245934-a9770880-7e2d-11ea-84fc-7297a43ca512.png)

If no TIER level is specified, it defaults to TIER-0.

## New Behavior
