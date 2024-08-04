# WIP
## Custom filters in Dtkf (upcoming experimental 0.1.0 feature)
Users are able to write their own filters using a custom light-weight filter language Dtkf.  
Dtkf code is structed as multiple simple conditions in DNF form.  
  
```
### Name=Example filter

# Only show legendary skins from chapter 1, season 2 or those worth more than 20 USD.
Season=="c1s2" && Rarity==Legendary
||
PriceUsd > 20.00
```

### Whitespace, comment and headers
Comments are denoted by '#' character. All following text before first new line character will be ignored when evaluating.
The only exception are headers, which are denoted by three '#' characters and provide metadata about the filter. They must appear before any other semantically significant construct.

`### Name=Value`

|Name|Value|Default|Explanation|
|----|------|-------|-----------|
|Version|Positive Integer|1|Reserved for future incase of breaking changes.|
|Name|Anything|Untitled Filter|Displayed name of the filter|
|Description|Anything|||
|Author|Anything|Unknown||
|Optimization|0,1,2|0|Level of optimizations done by the interpretter. 0 => None. 1 => Reordering. 2 => Changing|
