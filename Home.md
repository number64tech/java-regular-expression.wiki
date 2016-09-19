#Regex  

## expressions  
### *BoundaryMatchers*  
### *CharacterClass*  
### *Characters*  
### *JavaCharacterClasses*  
### *PosixCharacterClasses*  
### *PredefinedCharacterClasses*  

## matcher sample  
### *Extraction*  
### *Replacement*  

## quantifiers  
### *GreedyQuantifiers*  
### *PossessiveQuantifiers*  
### *ReluctantQuantifiers*  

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


