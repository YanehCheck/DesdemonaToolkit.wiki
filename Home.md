# FAQ

### Item data fetch doesn't work.
Be patient. If you are fetching data from Fortnite.GG it can take up to a few minutes and there is currently not progress bar present. You can also fetch data from Stable which is much faster, but the item data may be a bit older.

### Item data fetch from Fortnite.GG doesn't fetch all the data.
Fortnite.GG sometimes adds a big empty gap into their item IDs for no apparent reason, which makes the application not scan enough IDs. Please, navigate to `<App>/appsettings.json` and raise the "FortniteGgIdRange" by 2000 to 6000.

### My custom filter doesn't work.
Before submitting an issue, consult [Dtkf documentation](#Custom-filters)

### X is still not working!
[Submit an issue.](https://github.com/YanehCheck/DesdemonaToolkit/issues)

# Custom filters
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

## Whitespace, comment and headers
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
|Strict|true,false|true|See relaxed mode section below|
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
|LastSeend|Date||
|Styles|string[]| Unsupported as of now, always lists out all the styles!|
|Tags|ItemTag[]|

Only values of same type may be used with properties. This however does not apply to `Styles` and `Tags` properties, they still only support basic 'String' and 'ItemTag' values. The only difference is the defined operations.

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
<summary>Any[]</summary>
<br>
<table>
<tr><td style="text-align: center;">{</td><td>Contains</td></tr>
<tr><td style="text-align: center;">!{</td><td>Not contains</td></tr>
</table>
</details>

## Null

All types apart from list or enums can be checked for `null`. For enums, use the "Unknown" value for similar result. Null represents missing, unknown or not applicable value. For example Crew skins have `PriceVbucks` set to `null`, because they cost USD.  

Only valid operators with `null` parameter are `==` equals and `!=` not equals. If property itself is null, all operations apart from null-check are  always evaluated as false!

```
PriceVbucks==null && Description==null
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
Name=="Black Night"                  # Bottom, succeeds only on ONE skin
```

If your filter is somehow still slow, you should also consider:
- The cost of different operations. String operations are generally the most expensive, worst offender probably being checking for a character (`Description{"a"`).
- Not only the number of total items in short-circuit, but how likely are people to have them.

## Relaxed mode
Setting header `Strict` to `false` will allow relaxed mode parsing, which tries to fix common mistakes in the filter on its own.  
**Please note that backwards compatibility of this mode is not guaranteed!**  
- `=` is equal to `==`  
- Allows trailing `,` in lists
- Implied `*` multi-apply operator

## Notes
- If your filter is picking up some unexpected items, try to further restrict some clauses. For example, Fortnite.GG sometimes lists new items as released in Season 1. You can fix this issue by restricting the release date to `Release<2018-01-01`.