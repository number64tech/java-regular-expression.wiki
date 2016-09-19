#Regex  

--  

## matcher sample  

### *Extraction*  

#### `repetition`  
+ `\\w+`  

#### `scheme & domain from URL (reinventing the wheel).`  
+ `?<scheme>http[s]?|ftp|ws[s])://(?<domain>[\\p{ASCII}&&[^./:]]+(\\.[\\p{ASCII}&&[^./:]]+)+)(:(?<port>\\d+))?`  

### *Replacement*  

#### `find end of a sentence without two-space-chars`
+ `(?<!  )$`

#### `TAB separated, check input`  
+ `[^\\p{Alnum}]`  

#### `find insertion point from the first char`  
+ `(?<=^(\\p{Alnum}{3})+)(?=\\p{Alnum})`  

#### `find insertion point from the end char`  
+ `(?<=\\p{Alnum})(?=(\\p{Alnum}{3})+$)`  

--  

## expressions  
### *BoundaryMatchers*  
### *CharacterClass*  
### *Characters*  
### *JavaCharacterClasses*  
### *PosixCharacterClasses*  
### *PredefinedCharacterClasses*  

--  

## quantifiers  

### *GreedyQuantifiers*  

#### `X? X, once or not at all`  
+ `N?U?M?B?E?R?64`  

#### `X* X, zero or more times`  
+ `NUMBER64*`  

#### `X+ X, one or more times`  
+ `NUMBER64+`  

#### `X+ X, one or more times`  
+ `\u8f5f+`  

#### `X{n} X, exactly n times`  
+ `NUMBER64{2}`  

#### `X{n,} X, at least n times`  
+ `NUMBER64{3,}`  

#### `X{n,m} X, at least n but not more than m times ... of 1`  
+ `NUMBER64{1,3}`  

#### `X{n,m} X, at least n but not more than m times ... of 2`  
+ `NUMBER6{0,2}4`  

### *PossessiveQuantifiers*  

#### `X?+ X, once or not at all`  
+ `[a-z]?+[a-z]?+[a-z]?+[a-z]{3}`  

#### `X?+ X, once or not at all`  
+ `[a-z]?+[a-z]?+[a-z]?+[0-9]{3}`  

#### `X*+ X, zero or more times`  
+ `[A-Z]*+BER`  

#### `X*+ X, zero or more times`  
+ `NUMBER[0-9]*+`  

#### `X++ X, one or more times`  
+ `NUMBER[0-9]++`  

#### `X{n}+ X, exactly n times`  
+ `[A-Z]{3}+BER`  

#### `X{n,}+ X, at least n times`  
+ `NU[A-Z]{3,}+64`  

#### `X{n,m}+ X, at least n but not more than m times`  
+ `NU[A-Z]{1,3}+[A-Z0-9]`  

#### `X{n,m}+ X, at least n but not more than m times`  
+ `NU[A-Z]{0,2}+[A-Z0-9]`  

### *ReluctantQuantifiers*  

#### `X?? X, once or not at all`  
+ `[a-z]??[a-z]??[a-z]??[a-z]{3}`  

#### `X*? X, zero or more times`  
+ `[A-Z]*?[0-9][0-9]`  

#### `X+? X, one or more times`  
+ `[A-Z]+?[A-Z][A-Z]`  

#### `X{n}? X, exactly n times`  
+ `[A-Z]{6}?64`  

#### `X{n,}? X, at least n times`  
+ `NU[A-Z]{3,}?64`  

#### `X{n,m}? X, at least n but not more than m times`  
+ `NU[A-Z]{1,3}?64`  

#### `X{n,m}? X, at least n but not more than m times`  
+ `NU[A-Z]{0,2}?64`  

--  
## special construct  
### *CapturingGroup*  
### *InlineSwitch*  

### *LookAround*  

#### `(?=X) X, via zero-width positive lookahead`  
+ `NUM(?=BER)`  

#### `(?!X) X, via zero-width negative lookahead`  
+ `NUM(?!BER)`  

#### `(?<=X) X, via zero-width positive lookbehind`  
+ `(?<=NUM)BER`  

#### `(?< !X) X, via zero-width negative lookbehind`  
+ `(?<!NUM)BER`  

#### `combination-A: positive lookbehind + positive lookahead`  
+ `(?<=NUM)(?=BER)`  

#### `combination-B`  
+ `(?<!NUM)-(?!BER)`  

#### `find with excluding-condition`  
+ `^(?!.*64)(?=.*NUM)`  
