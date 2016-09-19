#Regex  

--  

## matcher sample  

#### repetition  
+ `\w+`  

#### scheme & domain from URL (reinventing the wheel).  
+ `?<scheme>http[s]?|ftp|ws[s])://(?<domain>[\p{ASCII}&&[^./:]]+(\.[\p{ASCII}&&[^./:]]+)+)(:(?<port>\d+))?`  

#### find end of a sentence without two-space-chars  
+ `(?<!  )$`  


--  

## expressions  

### *BoundaryMatchers*  

#### `^` The beginning of a line (starts-with)  
+ `^NUMBER64`  

#### `$` The end of a line (ends-with)  
+ `NUMBER64$`  

#### partial matching (standard)  
+ `NUMBER64`  

#### perfect matching (starts-with & ends-with)  
+ `^NUMBER64$`  

#### `\A` The beginning of the input  
+ `\ANUMBER64`  

#### `\Z` The end of the input but for the final terminator, if any  
+ `NUMBER64\Z`  

#### `\z` The end of the input (new-line charactors are not excepted)  
+ `NUMBER64\z`  

#### the end of the previous match (This expression is not important at Java... ?)  
+ `\G`  

#### `\b` A word boundary  
+ `\bNUMBER64\b`  

#### `\b` A word boundary (multibyte sample)  
+ `\b` + `\u8f5f\u5927\u8f14` + `\b`  

#### `\B` A non-word boundary  
+ `\BNUMBER64\B`  

### *CharacterClass*  

#### `[abc]` a, b, or c (simple class)   
+ `[nN][uU]MBER64`  

#### `[^abc]` Any character except a, b, or c (negation)   
+ `[^nN][^uU]MBER64`  

#### `[a-zA-Z]` a through z or A through Z, inclusive (range)   
+ `[a-z][A-Z]MBER[0-9][4-6]`  

#### `[a-d[m-p]]` a through d, or m through p: a-dm-p  
+ `[[n-z][A-N]]UMBER[[0-1][3-4][679]]4`  

#### `[a-z&&[def]]` d, e, or f (intersection)  
+ `[a-q&&[m-n]]UMBER64`  

#### `[a-z&&[^bc]]` a through z, except for b and c: ad-z  
+ `[a-z&&[^abcdefghijklmopqrstuvwxyz]]UMBER64`  

#### `[a-z&&[^m-p]]` a through z, and not m through p: a-lq-z  
+ `[[[A-E]&&[^B-D]][F-N]]UMBER64`  

### *Characters*  

#### `\0n` The character with octal value 0n (0 <= n <= 7)  
+ `\07`  

#### `\0nn` The character with octal value 0nn (0 <= n <= 7)  `060==48==0x30 "0"`  
+ `\060`  

#### `\0mnn` The character with octal value 0mnn (0 <= m <= 3, 0 <= n <= 7) `0141==97==0x61 "a"`  
+ `\0141`  

#### `\xhh` The character with hexadecimal value `0xhh` `0x41==65 "A"`  
+ `\x41`  

#### `\uhhhh` The character with hexadecimal value `0xhhhh` `\u3042`  
+ `\u3042`  

#### `\x{h...h}` The character with hexadecimal value 0xh...h (Character.MIN_CODE_POINT <= 0xh...h <= Character.MAX_CODE_POINT)   
+ `\x{20B9F}`  

#### `\t` The tab character ('\u0009')   
+ `\t`  

#### `\n` The newline (line feed) character ('\u000A')   
+ `\n`  

#### `\r` The carriage-return character ('\u000D')   
+ `\r`  

#### `\R` Any Unicode linebreak sequence, is equivalent to `\u000D\u000A|[\u000A\u000B\u000C\u000D\u0085\u2028\u2029]`  
+ `\R`  

### *JavaCharacterClasses*  

#### `\p{javaLowerCase}` Equivalent to java.lang.Character.isLowerCase()  
+ `\p{javaLowerCase}`  

#### `\p{javaUpperCase}` Equivalent to java.lang.Character.isUpperCase()  
+ `\p{javaUpperCase}`  

#### `\p{javaWhitespace}` Equivalent to java.lang.Character.isWhitespace()  
+ `\p{javaWhitespace}`  

#### `\p{javaMirrored}` Equivalent to java.lang.Character.isMirrored()  
+ `\p{javaMirrored}`  

### *PosixCharacterClasses*  

#### `\p{Lower}` A lower-case alphabetic character: `[a-z]`  
+ `\p{Lower}`  

#### `\p{Upper}` An upper-case alphabetic character: `[A-Z]`  
+ `\p{Upper}`  

#### `\p{ASCII}` All ASCII:`[\x00-\x7F]`  
+ `\p{ASCII}`  

#### `\p{Alpha}` An alphabetic character:`[\p{Lower}\p{Upper}]`  
+ `\p{Alpha}`  

#### `\p{Digit}` A decimal digit: `[0-9]`  
+ `\p{Digit}`  

#### `\p{Alnum}` An alphanumeric character: `[\p{Alpha}\p{Digit}]`  
+ `\p{Alnum}`  

#### `\p{Punct}` Punctuation: `One of !"#$%&'()*+,-./:;<=>?@[]^_```{|}~`  
+ `\p{Punct}`  

#### `\p{Graph}` A visible character: `[\p{Alnum}\p{Punct}]`  
+ `\p{Graph}`  

#### `\p{Print}` A printable character: `[\p{Graph}\x20]`  
+ `\p{Print}`  

#### `\p{Blank}` A space or a tab: `[ \t]`  
+ `\p{Blank}`  

#### `\p{Cntrl}` A control character: `[\x00-\x1F\x7F]`  
+ `\p{Cntrl}`  

#### `\p{XDigit}` A hexadecimal digit: `[0-9a-fA-F]`  
+ `\p{XDigit}`  

#### `\p{Space}` A whitespace character: `[ \t\n\x0B\f\r]`  
+ `\p{Space}`  

### *PredefinedCharacterClasses*  

#### `.` Any character (may or may not match line terminators)  
+ `^.UMBER64`  

#### `\d` A digit: `[0-9]`  
+ `\d`  

#### `\D` A non-digit: `[^0-9]`  
+ `\D64`  

#### `\h` A horizontal whitespace character: `[ \t\xA0\u1680\u180e\u2000-\u200a\u202f\u205f\u3000]`  
+ `\h`  

#### `\H` A non-horizontal whitespace character: `[^\h]`  
+ `\H`  

#### `\s` A whitespace character: `[ \t\n\x0B\f\r]`  
+ `\s`  

#### `\S` A non-whitespace character: `[^\s]`  
+ `\S`  

#### `\v` A vertical whitespace character: `[\n\x0B\f\r\x85\u2028\u2029]`  
+ `\v`  

#### `\V` A non-vertical whitespace character: `[^\v]`  
+ `\V`  

#### `\w` A word character: `[a-zA-Z_0-9]`  
+ `\w`  

#### `\W` A non-word character: `[^\w]`  
+ `\W`  

--  

## quantifiers  

### *GreedyQuantifiers*  

#### `X?` X, once or not at all  
+ `N?U?M?B?E?R?64`  

#### `X*` X, zero or more times  
+ `NUMBER64*`  

#### `X+` X, one or more times  
+ `NUMBER64+`  

#### `X+` X, one or more times  
+ `\u8f5f+`  

#### `X{n}` X, exactly n times  
+ `NUMBER64{2}`  

#### `X{n,}` X, at least n times  
+ `NUMBER64{3,}`  

#### `X{n,m}` X, at least n but not more than m times ... of 1  
+ `NUMBER64{1,3}`  

#### `X{n,m}` X, at least n but not more than m times ... of 2  
+ `NUMBER6{0,2}4`  

### *PossessiveQuantifiers*  

#### `X?+` X, once or not at all  
+ `[a-z]?+[a-z]?+[a-z]?+[a-z]{3}`  

#### `X?+` X, once or not at all  
+ `[a-z]?+[a-z]?+[a-z]?+[0-9]{3}`  

#### `X*+` X, zero or more times  
+ `[A-Z]*+BER`  

#### `X*+` X, zero or more times  
+ `NUMBER[0-9]*+`  

#### `X++` X, one or more times  
+ `NUMBER[0-9]++`  

#### `X{n}+` X, exactly n times  
+ `[A-Z]{3}+BER`  

#### `X{n,}+` X, at least n times  
+ `NU[A-Z]{3,}+64`  

#### `X{n,m}+` X, at least n but not more than m times  
+ `NU[A-Z]{1,3}+[A-Z0-9]`  

#### `X{n,m}+` X, at least n but not more than m times  
+ `NU[A-Z]{0,2}+[A-Z0-9]`  

### *ReluctantQuantifiers*  

#### `X??` X, once or not at all  
+ `[a-z]??[a-z]??[a-z]??[a-z]{3}`  

#### `X*?` X, zero or more times  
+ `[A-Z]*?[0-9][0-9]`  

#### `X+?` X, one or more times  
+ `[A-Z]+?[A-Z][A-Z]`  

#### `X{n}?` X, exactly n times  
+ `[A-Z]{6}?64`  

#### `X{n,}?` X, at least n times  
+ `NU[A-Z]{3,}?64`  

#### `X{n,m}?` X, at least n but not more than m times  
+ `NU[A-Z]{1,3}?64`  

#### `X{n,m}?` X, at least n but not more than m times  
+ `NU[A-Z]{0,2}?64`  

--  
## special construct  
### *CapturingGroup*  

#### `(?X)` X, as a named-capturing group  
+ `(?<grp1>[A-Z]{3})(?<grp2>[A-Z]{3})(?<grp3>[0-9]+)`  

#### `(?:X)` X, as a non-capturing group  
+ `(NUM)(?:BER)(64)`  

#### `(?>X)` X, as an independent, non-capturing group  
+ `(NUMBER)(?>R+)(64)`  

#### `\n` Whatever the nth capturing group matched  
+ `([A-Z]+(64)) (\1)(\2)`  

#### `\k` Whatever the named-capturing group "name" matched  
+ `(?<grp1>[A-Z]{3})(?<grp2>[A-Z]{3})(?<grp3>[0-9]+) (\k<grp3>)(\k<grp2>)(\k<grp1>)`  


### *InlineSwitch*  

#### This pattern-text contains regex meta characters.  
+ `NUM*(BER)=6*4`  

#### `\Q` Nothing, but quotes all characters until `\E`. `\E` Nothing, but ends quoting started by `\Q`.  
note: This switch is useful for 'dynamic and plain' pattern, if it (may) contains regex meta characters.  
+ `\Q` + PATTERN_TEXT + `\E`  

    /** (?i) CASE_INSENSITIVE : Enables case-insensitive matching <br>  
     * By default, case-insensitive matching assumes that only characters in the US-ASCII charset are being matched.<br>
     * Unicode-aware case-insensitive matching can be enabled by specifying the UNICODE_CASE flag in conjunction with this flag. <br>
     * Specifying this flag may impose a performance penalty.  */
    public static final String EXP_MATCH_FLAG_I = "NU(?i)MBE(?-i)R64";

    /** (?d) UNIX_LINES : Unix lines mode. <br>
     * In this mode, only the <code>'\n'</code> line terminator is recognized in the behavior of ., ^, and $. */
    public static final String EXP_MATCH_FLAG_D = "(?d)NUM$|num.(?-d)|ber$";

    /** (?m) MULTILINE : Enables multiline mode. <br>
     * In multiline mode the expressions ^ and $ match just after or just before, respectively, a line terminator or
     * the end of the input sequence. <br>
     * By default these expressions only match at the beginning and the end of the entire input sequence. */
    public static final String EXP_MATCH_FLAG_M = "(?m)BER$(?-m)|ber$";

    /** (?s) DOTALL : Enables dotall mode. <br>
     * In dotall mode, the expression . matches any character, including a line terminator. <br>
     * By default this expression does not match line terminators. */
    public static final String EXP_MATCH_FLAG_S = "(?s)NUM.(?-s)|num.";

    /** (?u) UNICODE_CASE : Enables Unicode-aware case folding. <br>
     * When this flag is specified then case-insensitive matching, when enabled by the CASE_INSENSITIVE flag, <br>
     * is done in a manner consistent with the Unicode Standard. <br>
     * By default, case-insensitive matching assumes that only characters in the US-ASCII charset are being matched. <br>
     * Specifying this flag may impose a performance penalty.  */
    public static final String EXP_MATCH_FLAG_U = "(?ui)NUM|\u03a3(?-u)|\u0393";

    /** (?x) COMMENTS : Permits whitespace and comments in pattern. <br>
     * In this mode, whitespace is ignored, and embedded comments starting with # are ignored until the end of a line. */
    public static final String EXP_MATCH_FLAG_X = "NUM(?x)BER 64 # comment |num(?-x)|NUM";

    /** (?U) UNICODE_CHARACTER_CLASS : Enables the Unicode version of Predefined character classes and POSIX character classes. <br>
     * When this flag is specified then the (US-ASCII only) Predefined character classes and POSIX character classes are <br>
     * in conformance with Unicode Technical Standard #18: Unicode Regular Expression Annex C: Compatibility Properties. <br>
     * The flag implies UNICODE_CASE, that is, it enables Unicode-aware case folding. <br>
     * Specifying this flag may impose a performance penalty. <br>Since : 1.7 <br>*/
    public static final String EXP_MATCH_FLAG_UPPER_U = "(?U)";

    /** (?idmsux-idmsux:X) X, as a non-capturing group with the given flags i d m s u x on - off */
    public static final String EXP_NON_CAPTURING_MATCH_FLAGS = "(?i:num)(?i)(ber)(?-i)(64)";



### *LookAround*  

#### `(?=X)` X, via zero-width positive lookahead  
+ `NUM(?=BER)`  

#### `(?!X)` X, via zero-width negative lookahead  
+ `NUM(?!BER)`  

#### `(?<=X)` X, via zero-width positive lookbehind  
+ `(?<=NUM)BER`  

#### `(?< !X)` X, via zero-width negative lookbehind  
+ `(?<!NUM)BER`  

#### combination-A: positive lookbehind + positive lookahead  
+ `(?<=NUM)(?=BER)`  

#### combination-B  
+ `(?<!NUM)-(?!BER)`  

#### find with excluding-condition  
+ `^(?!.*64)(?=.*NUM)`  

