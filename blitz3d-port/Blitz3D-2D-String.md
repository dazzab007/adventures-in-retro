# Blitz3D 2D commands: String

The original Blitz3D command reference for this group, with the status in this port. Types: `%` integer, `#` float, `$` string.

## Str

`Str variable/value`  


**Parameters**

- variable/value = numeric value or variable

Use this command to transform an numeric value to a string value for use  with string commands. Blitz prints numeric values just fine, but should you  want to do functions like LEFT$, you'll need to convert  your numeric variable to a string variable. Note: during the conversion, all  6 decimal places will be represented on floating point number conversions.






If you wish to convert from a string to a number, there is no equivalent Val command.  Instead, simply assign the string variable into a numeric variable, and Blitz will implicitly convert it.

```blitzbasic
; STR example





num#=2.5


mynum$=str num#





Print mynum$
```

## Left

`Left$ (string$, length)`  


**Parameters**

- string$ = any valid string variable
- length = a valid integer value up to the length of the string.

Use this command to get a certain number of the leftmost letters of a string.  You will use this to truncate strings to make them fit somewhere, or to control  the number of characters input.

```blitzbasic
name$="Shane Monroe"


Print "The left 3 letters of your name are: " + Left$(name$,3)
```

## Right

`Right$ (string$, length)`  


**Parameters**

- string$ = any valid string variable
- length = the number of characters on the right to return

You can retrieve a certain number of characters from the rightmost side  of a string. See the example.

```blitzbasic
name$="Bill Wallace"


Print "The last 4 letters of your name are: " + Right$(name$,4)
```

## Mid

`Mid$ (string$, offset, characters)`  


**Parameters**

- string$ = any valid string
- offset = location within the string to start reading
- characters = how many characters to read frm the offset point

Use this command to grab a set of characters from within a string. You can  choose WHERE to start in the string, and how many characters to pick. You'll  probably use this to 'decode' or 'walk through' a string to get each character  out of it for conversion or validation. See the Example.

```blitzbasic
name$="Shane Monroe"


For T = 1 To Len(name$)


Print Mid$(name$,t,1)


Next
```

## Replace

`Replace$ (string$, find$, replace$)`  


**Parameters**

- string$ = any valid string variable
- find$ = any valid string
- replace$ = any valid string

This command will allow you to replace characters within a string with another.  Use this to strip or convert letters out of your strings (like removing spaces  or turning them into underscores). Pretty straight forward.

```blitzbasic
name$="Bill Wallace"


Print "Your name before replacing: " + name$


Print "Your name with L changed to B: " + Replace$(name$,"l","b")
```

## Instr

`Instr (string1$, string2$, offset)`  


**Parameters**

- string1$ = the string you wish to search
- string2$ = the string to find
- offset = valid integer starting position to being search (optional)

This command will allow you to search for an occurance of a string within  another string. The command returns the location (number of characters from  the left) of the string you are looking for. Command returns a Zero if no matches  are found.

```blitzbasic
name$="Shane R. Monroe"


location = Instr( name$,"R.",1)


Print "Your string contains 'R.' at position number " + location + "!"
```

## Upper

`Upper$ (string$)`  


**Parameters**

- string$ = any valid string or string variable

This command takes the given string and converts it entirely to upper case.

```blitzbasic
name$="Shane R. Monroe"


print "Your name all in upper case is: " + upper$(name$)
```

## Lower

`Lower$ (string$)`  


**Parameters**

- string$ = any valid string variable

This will take a string and convert it all to lower case letters. Pretty  straight forward.

```blitzbasic
name$="ShAnE MoNrOe"


Print "The original name is: " + name$


Print "In lower case it is: " + Lower$(name$)
```

## Trim

`Trim$( string$ )`  


**Parameters**

- string$ - any valid string

This function removes leading and trailing spaces from the specified string.

```blitzbasic
Graphics 640,480,0,2





a$ = "  Weeeeee  "





Text 0,0,a$


Text 0,20,Trim$(a$)





WaitKey()
```

## LSet

`LSet$ (string$, length)`  


**Parameters**

- string$ = any valid string or string variable
- length = how long you want the new string to be (including padding)

If you have a string that is say, 10 letters long, but you want to make  it a full 25 letters, padding the rest of the string with spaces, this command  will do so, leaving the original string value left justified.

```blitzbasic
name$="Shane R. Monroe"


Print "New Padded Name: '" + LSet$(name$,40) + "'"
```

## RSet

`RSet$ (string$, length)`  


**Parameters**

- string$ = any valid string or string variable
- length = how long you want the new string to be (including padding)

If you have a string that is say, 10 letters long, but you want to make  it a full 25 letters, padding the rest of the string with spaces, this command  will do so, leaving the original string value right justified. You could use  this to pad your high score names to make sure all are the same width in characters.

```blitzbasic
name$="Shane R. Monroe"


Print "New Padded Name: '" + RSet$(name$,40) + "'"
```

## Chr

`Chr$ (integer)`  


**Parameters**

- integer = valid ASCII code integer value

Use this command to convert a known ASCII code (for example 65) to its character  string equivelant (i.e. the letter "A").

```blitzbasic
Print " The character for ASCII value 65 is: " + Chr$(65)
```

## Asc

`Asc (string$)`  


**Parameters**

- string$ = any valid string variable (only the first character's ASCII value  will be returned).

This will return the ASCII value of the first letter of a string.

```blitzbasic
a$=Input$("Enter a letter:")


Print "The ASCII value of the letter is:" + Asc(a$)
```

## Len

`Len (string$)`  


**Parameters**

- string$ = any valid string variable

This will let you determine the length (number of letters, spaces, characters,  numbers, etc) inside a string. You can use this to ensure the player enters  the right number of letters (like 3 letters for a high score table). Quite useful  for 'string parsing' with other commands.

```blitzbasic
name$="Shane Monroe"


Print "There are " + Len(name$) + " characters in your name!"
```

## Hex

`Hex$ (integer)`  


**Parameters**

- integer = any valid integer or integer variable

Converts integer values into hexidecimal values. If you don't know what  hex is, you don't need to know this command :)

```blitzbasic
intValue="64738"


Print "The hexidecimal value of "+intValue+" is: " + hex$(intValue)
```

## Bin

`Bin$ (integer)`  


**Parameters**

- integer = any valid integer or integer variable

Converts integer values into binary values. If you don't know what binary  is, you don't need to know this command :)

```blitzbasic
intValue="64738"


Print "The binary value of "+intValue+" is: " + bin$(intValue)
```

## String

`String$ (string$, integer)`  


**Parameters**

- string$ = any valid string or string variable
- integer = the number of times to repeat the string

This makes a string filled with the specified occurances of the designated  string. In other words, you could use this command to write the same string  over and over again. See the example.

```blitzbasic
name$="Shane"


' Write the name string 10 times


Print String$(name$,10)
```
