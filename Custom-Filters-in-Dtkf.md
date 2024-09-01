
Users are able to write their own filters using a custom light-weight filter language Dtkf. The application provides multiple pre-written custom filters serve as example.

Custom filters are placed in `<App>/data/filters` directory under the `*.dtkf` extension and automatically loaded on start-up. The directory is also accessible from the Home screen.
  
```
### Name=Example filter
### Description=Only shows legendary skins from chapter 1, season 2; those worth more than 20 USD or those from fortnite crew.

Season=="c1s2" && Rarity==Legendary
||
PriceUsd > 20.00
||
Tags{Enlightened
```

## Whitespace, comment, headers and clause headers
Comments are denoted by `#` character. All following text before the next new line character will not be evaluated.
The only exception are headers, which are denoted by three consecutive `#` characters and provide metadata about the filter itself. They must appear before any other semantically significant construct. All other whitespace is insignificant.

`### Name=Value`

|Name|Value|Default|Note|
|----|------|-------|-----------|
|Version|Positive Integer|1|Reserved for future incase of breaking changes.|
|Name|Anything|Untitled Filter|Displayed name of the filter|
|Description|Anything|||
|Author|Anything|Unknown||
|Optimization|0,1,2|0|Level of optimizations done by the interpreter. 0 => None. 1 => Reordering 2 => Advanced.|
|Strict|true,false|false|See relaxed mode section below|

From version 0.2.0, clause headers are also supported. They are syntactically identical, but appear before a clause (specifically after logical OR (`||`) operator or normal headers).
|Name|Value|Default|Note|
|----|------|-------|-----------|
|Remark<sup id="fnremarkB">[[1]](#fnremark)|Anything||Adds text to items captured by this clause. Useful for signifying styles or item sources in image export.|

<b id="fnremark">[1]</b>: Remark also support property interpolation for all properties with the exception of style or list properties. Properties to be interpolated are signified by braces - "This was seen long ago: {LastSeen}". Invalid properties are left as is and null values result in the whole remark being empty so make sure to check for them if you are doing something complex. [↩](#fnremarkB)
## Conditions

The simplest working filter can be just one condition in the following form. Possible values and constraint are discussed below.  
`Property Operator Value`  
Conditions can be chained using the logical AND (`&&`) and logical OR (`||`) operators. The AND operator has higher precedence than the OR operator, so filters can only be written in DNF form (the OR of ANDs) for now.
The recommended syntax is showcased in the first example - e.g. one clause per line, separated by OR operator on its own line.

## Data Types
The following simple types are supported.
|Type|Example value|Note|
|----|------|----|
|String|"message"||
|Int|123|Positive sequence of numbers|
|Date|2022-12-31|YYYY-MM-DD|
|Decimal|25.50|Positive sequence of numbers separated by a dot.||

There also 4 types of enums defined, which behave similarly to integers. They follow Pascal case and are indexed from 0.
<details>
<summary>ItemSource</summary>
<br>
Unknown

Shop  
Battle Pass  
Crew  
Challenges  
Exclusives  
Packs  
</details>
<details>
<summary>ItemRarity</summary>
<br>
Unknown
 
Common  
Uncommon  
Rare  
Epic  
Legendary  
StarWarsSeries  
SlurpSeries  
ShadowSeries  
MarvelSeries  
LavaSeries  
IconSeries  
GamingSeries  
FrozenSeries  
DcSeries  
DarkSeries  
McLaren  
Nissan  
Tesla  
Lamborghini  
AlanWalker
Bmw
</details>
<details>
<summary>ItemType</summary>
<br>
Unknown

Outfit  
Backpack  
Wrap  
Pickaxe  
Bundle  
Emote  
Glider  
Loading Screen  
Music  
Contrail  
Spray  
Emoji  
Toy  
Banner  
Build  
Decor  
Car  
Decal  
Wheels  
Trail  
Boost  
Jamtrack  
Guitar  
Bass  
Drums  
Keytar  
Microphone  
Aura  
</details>
<details>
<summary>ItemTag</summary>
<br>
Forged  

Styles  
Reactive  
Traversal  
Built-in  
Synced  
Animated  
Transformation  
Enlightened  
</details>

## Properties
The following item properties are supported. [See this JSON for example of values](https://raw.githubusercontent.com/YanehCheck/fortnite-cosmetic-list/main/items.json).
|Name|Data Type|Note|
|----|---------|----|
|FortniteId|String|Official item ID|
|FortniteGgId|String|From Fortnite.GG site|
|Name|String||
|Description|String||
|PriceVbucks|Int||
|PriceUsd|Int||
|Season|String|Format is (c[0-9]s([0-9]\|X\|OG)|
|Source|ItemSource||
|SourceDescription|string|Extra information about source of the item|
|Rarity|ItemRarity||
|Type|ItemType||
|Set|String||
|Release|Date||
|LastSeen|Date||
|Styles|string[]|This is ONLY a list of all style names!|
|OwnedStylesRaw|string[]|See [Styles](#Styles).|
|OwnedStyles|string[]|See [Styles](#Styles).|
|Tags|ItemTag[]||

Only values of same type may be used with properties. If property is an array `Type[]` it supports values of `Type` and also `Int` values for count operators. 

Please be aware of confusion around list properties and [Multi-apply](#Multi-apply) discussed below. They are unrelated concepts. Only thing that property being a list property changes is the defined operations, multi-apply still works identically as with normal properties.

## Operations
Operations are defined per property type. For example `Tags` property only supports operators defined for `ItemTag[]` type.
<details>
<summary>String</summary>
<br>
<table>
<tr><th style="text-align: center;">Symbol</th><th>Meaning</th></tr>
<tr><td style="text-align: center;">==</td><td>Lexicographic incase-sensitive equal</td></tr>
<tr><td style="text-align: center;">!=</td><td>Lexicographic incase-sensitive not equal</td></tr>
<tr><td style="text-align: center;">></td><td>Lexicographic greater than</td></tr>
<tr><td style="text-align: center;">>=</td><td>Lexicographic greater or equal</td></tr>
<tr><td style="text-align: center;"><</td><td>Lexicographic less than</td></tr>
<tr><td style="text-align: center;"><=</td><td>Lexicographic less or equal</td></tr>
<tr><td style="text-align: center;">===</td><td>Lexicographic case-sensitive equal</td></tr>
<tr><td style="text-align: center;">!==</td><td>Lexicographic case-sensitive equal</td></tr>
<tr><td style="text-align: center;">{</td><td>Incase-sensitive contains</td></tr>
<tr><td style="text-align: center;">!{</td><td>Incase-sensitive not contains</td></tr>
</table>
</details>
<details>
<summary>Int</summary>
<br>
<table>
<tr><th style="text-align: center;">Symbol</th><th>Meaning</th></tr>
<tr><td style="text-align: center;">==</td><td>Equal</td></tr>
<tr><td style="text-align: center;">!=</td><td>Not equal</td></tr>
<tr><td style="text-align: center;">></td><td>Greater than</td></tr>
<tr><td style="text-align: center;">>=</td><td>Greater or equal</td></tr>
<tr><td style="text-align: center;"><</td><td>Less than</td></tr>
<tr><td style="text-align: center;"><=</td><td>Less or equal</td></tr>
</table>
</details>
<details>
<summary>Double</summary>
<br>
<table>
<tr><th style="text-align: center;">Symbol</th><th>Meaning</th></tr>
<tr><td style="text-align: center;">==</td><td>Equal with tolerance</td></tr>
<tr><td style="text-align: center;">!=</td><td>Not equal with tolerance</td></tr>
<tr><td style="text-align: center;">></td><td>Greater than</td></tr>
<tr><td style="text-align: center;">>=</td><td>Greater or equal</td></tr>
<tr><td style="text-align: center;"><</td><td>Less than</td></tr>
<tr><td style="text-align: center;"><=</td><td>Less or equal</td></tr>
<tr><td style="text-align: center;">===</td><td>Equal</td></tr>
<tr><td style="text-align: center;">!==</td><td>Not equal</td></tr>
</table>
</details>
<details>
<summary>Date</summary>
<br>
<table>
<tr><th style="text-align: center;">Symbol</th><th>Meaning</th></tr>
<tr><td style="text-align: center;">==</td><td>Equal</td></tr>
<tr><td style="text-align: center;">!=</td><td>Not equal</td></tr>
<tr><td style="text-align: center;">></td><td>Greater than</td></tr>
<tr><td style="text-align: center;">>=</td><td>Greater or equal</td></tr>
<tr><td style="text-align: center;"><</td><td>Less than</td></tr>
<tr><td style="text-align: center;"><=</td><td>Less or equal</td></tr>
</table>
</details>
<details>
<summary>Any enum</summary>
<br>
<table>
<tr><th style="text-align: center;">Symbol</th><th>Meaning</th></tr>
<tr><td style="text-align: center;">==</td><td>Equal</td></tr>
<tr><td style="text-align: center;">!=</td><td>Not equal</td></tr>
<tr><td style="text-align: center;">></td><td>Greater than</td></tr>
<tr><td style="text-align: center;">>=</td><td>Greater or equal</td></tr>
<tr><td style="text-align: center;"><</td><td>Less than</td></tr>
<tr><td style="text-align: center;"><=</td><td>Less or equal</td></tr>
</table>
</details>
<details>
<summary>Any []</summary>
<br>
<table>
<tr><td style="text-align: center;">{</td><td>Contains</td></tr>
<tr><td style="text-align: center;">!{</td><td>Not contains</td></tr>
<tr><td style="text-align: center;">?==</td><td>Number of elements equal</td></tr>
<tr><td style="text-align: center;">?!=</td><td>Number of elements not equal</td></tr>
<tr><td style="text-align: center;">?></td><td>Number of elements greater than</td></tr>
<tr><td style="text-align: center;">?>={</td><td>Number of elements greater or equal</td></tr>
<tr><td style="text-align: center;">?<</td><td>Number of elements less than</td></tr>
<tr><td style="text-align: center;">?<=</td><td>Number of elements less than or equal</td></tr>
</table>
</details>
<details>
<summary>string[]</summary>
<br>
<table>
<tr><td style="text-align: center;">{{</td><td>Contains a string containing a value</td></tr>
<tr><td style="text-align: center;">!{{</td><td>Not contains a string containing a value</td></tr>
</table>
</details>

## Null

All types apart from list or enums can be checked for `null`. For enums, use the "Unknown" value for similar result. Null represents missing, unknown or not applicable value. For example Crew skins have `PriceVbucks` set to `null`, because they cost USD.  

Only valid operators with `null` parameter are `==` equals and `!=` not equals. If property itself is null, all operations apart from null-check are  always evaluated as false!

```
PriceVbucks==null && Description==null
```

## Styles

From version 0.2.0, full support for style-ownership-based filtering is available, but due to the dynamic nature of data, doing it fool-proof can be a bit complicated. Keep in mind that the following section applies only to unlockable styles.

### OwnedStyles property

This property behaves like a normal list of string, but it holds 3 distinct values for each style.
- Style name
- Style fortnite ID
- VariantChannel:VariantNameTag

Name is probably the most user friendly, but also the most error prone. Some styles do not have a name defined (e.g. all vehicle colors) and the format can be quite diverse. Unless you are 100% sure what the style is actually called in the game files, I recommend using the `ContainsContains` operator (`{{`).

Fortnite ID must be written without the "CosmeticVariantToken:" prefix, but otherwise it is a solid choice. You can get it from game files or let me do the work and find it in the app folder in the `<ApplicationFolder>/data/builtin/bundled_styles.json` file.

VariantChannel:VariantNameTag is also a really solid choice and also can be find it the aforementioned folder. VariantChannel represents a group of some mutually exclusive style options and VariantNameTag is the specific option. Let me illustrate on the [MEGALO DON](https://fortnite.gg/cosmetics?id=12401) outfit:
```
Progressive:   // Style (VariantChannel)
Stage1         // MEGALO DON (VariantNameTag)
Stage2         // NITRO FUSION MEGALO DON

Material:      // Color
Mat1           // MEGALO DON
Mat2           // OASIS MEGALO DON

Emissive:      // Super level
               //
Emissive2      // COLD FUSION MEGALO DON
Emissive3      // NEON HAZARD MEGALO DON
Emissive4      // DIGITAL GHOST MEGALO DON
```
As you can see, the default style can still be listed as unlockable, even though it is impossible to not have it due to MEGALO DON being a level 100 BP outfit.

The string should have "VariantChannel:VariantNameTag" format without the common prefix, like these examples:
```
- Progressive:Stage4
- Material:Mat1
- Parts:Stage1
- Emissive:Emmissive3 
- Vehicle.Painted:Vehicle.Painted.Cobalt
```

Keep in mind that unlike Fortnite ID these are not unique to the specific style and many cosmetics use the specific pairs.

### OwnedStylesRaw property

This property is really similar to the `OwnedStyles` property, but only has the VariantChannel:VariantNameTag value. What makes it valuable is the fact that it does not depend on users downloaded style data and is therefore the recommended way to check for styles!

If user has no style data downloaded, this property will still be populated because the information is provided by the Epic Games API itself.

### Usage examples

```
# Drift with max stage style.
###Remark=Maxed
Type==Outfit && Name=="Drift" && OwnedStylesRaw{"Progressive:Stage5"

|| # You can also add clause which captures the same item, this time without styles and remark
Type==Outfit && Name=="Drift"
```

```
# All car related items with gold style.
###Remark=Gold style
OwnedStyles{"Vehicle.Painted:Vehicle.Painted.Gold"
```

```
# Purple skull trooper
###Remark=VERY RARE!!!!
OwnedStyles{"VTID_052_Skull_Trooper_RedFlames"
```

```
# Cosmetics which have styles with Stage 5 in name (except Blackheart, he has more)
###Remark=Max stage
OwnedStyles{{"Stage 5" && OwnedStyles!{{"Blackheart"
```

## Multi-apply
Writing each condition separately can be cumbersome. You can use multi-apply syntax sugar for an easier time.  
Consider the two following and functionally equal filters.
```
Season=="c1s1" && Rarity=Legendary 
||
Season=="c1s2" && Rarity=Legendary 
||
Season=="c1s3" && Rarity=Legendary 
||
Season=="c1s4" && Rarity=Legendary 
```
```
Season*==["c1s1", "c1s2", "c1s3", "c1s4"]  && Rarity=Legendary 
```
All you need to do is list multiple possible values in the condition and insert a multi-operator after the property name.  
The multi-operator `*` in example above means ANY. Specifically, it compares `Season` property with each value and succeeds if ANY of them succeed.  
```
[Property] [Multi-operator] [Operator] [List of Values] 
```
Supported multi-operators are:
|Symbol|Meaning|
|:-:|-|
|*|Any|
|!*|None (Not any)|
|@|All|
|!@|Not all|

Here are some more examples:

```
# Not from chapter 1 or 2:
Season !* { ["c1", "c2"]
```

```
# Has both Styles and Reactive tags:
Tag @ { [Styles, Reactive]
```

```
# Exclude outfits that are BOTH reactive and have styles
Tag !@ { [Styles, Reactive]
```

## Optimizations
Bigger filters can get quite slow. Thankfully, you are able to get them to run even multiple times faster thanks to [short-circuit evaluation](https://en.wikipedia.org/wiki/Short-circuit_evaluation).  

### Short-circuit and likeliness

In short, short-circuit evaluation is based around finishing the filtering as soon as we can. Consider following example:  
```
Name=="Black Knight" && Rarity=Legendary && Season="c1s2"
```
Any item that is not named "Black Knight" will be rejected by the filter right after the first condition. There is no point in checking further, because all the conditions need to satisfied anyway. 

Similarly:
```
Rarity=Legendary && Source=BattlePass
||
Name=="Black Knight"
```
Any item that is Legendary and from BattlePass will be accepted by the filter right after the first clause, because all it takes to be accepted is just one satisfied clause.

That means we want clauses ordered from most likely to succeed to least likely to succeed, so the filter can exit as soon as it can. Similarly, all conditions in one clause should be ordered from the least likely to succeed to the most likely to succeed, so we can continue to another clause as soon as possible if we can't satisfy all the conditions. 

#### Example

Consider following filter:  

```
Name=="Black Night"
||
Source==Shop && Name{"Slurp"
||
Season*{["c3", "c4"] && Tags{Styles
```
After applying the rules above, the optimized version will look like this.
```
Tags{Styles && Season*{["c3", "c4"]  # Switch and top; having styles condition is more specific than being from c3/c4 (1500 vs 3000); and the whole clause is most likely to succeed for a random item from all the clauses
||
Name{"Slurp" && Source==Shop         # Switch, Slurp in name condition is much more specific than being from the shop
||
Name=="Black Knight"                  # Bottom, succeeds only on ONE skin
```

If your filter is somehow still slow, you should also consider:
- The cost of different operations. String operations are generally the most expensive, worst offender probably being checking for a character (`Description{"a"`).
- Not only the number of total items in short-circuit, but how likely are people to have the specific item.

## Relaxed mode
Setting header `Strict` to `false` (default from 0.2.0) will allow relaxed mode parsing, which tries to fix common mistakes in the filter on its own. 
I recommend to keep this on, as some early decisions led to DTKF language being too verbose with no benefit. 

- `=` is equal to `==`  
- Allows trailing `,` in lists
- Implied `*` multi-apply operator
- `||` operator can be omitted

## Notes
- If your filter is picking up some unexpected items, try to further restrict some clauses. For example, Fortnite.GG sometimes lists new items as released in Season 1. You can fix this issue by restricting the release date to `Release<2018-01-01`.