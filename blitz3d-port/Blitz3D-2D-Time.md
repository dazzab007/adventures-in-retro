# Blitz3D 2D commands: Time

The original Blitz3D command reference for this group, with the status in this port. Types: `%` integer, `#` float, `$` string.

## Millisecs

`Millisecs()`  


**Parameters**

- None

This command will return to you the system timer value in milliseconds.






This is incredibly useful for precision timing of events. By reading this value  into a variable, and checking it against the CURRENT time in milliseconds, you  can perform 'waits' or check time lapses with a high degree of accuracy. A common  use of this command is to seed the random number generator with the SeedRnd command.

```blitzbasic
; This prints STILL WAITING! for three seconds then ends.


oldTime=MilliSecs()


While MilliSecs() < oldTime + 3000


Print "Still waiting!"


Wend
```

## Delay

`Delay milliseconds`  


**Parameters**

- milliseconds = the amount of milliseconds to delay. 1000=1 second

This command stops all program execution for the designated time period.  All execution stops. If you need program execution to continue, consider trapping  time elapsed with a custom timer function using Millisecs().

```blitzbasic
; Delay for 5 seconds





Delay 5000
```

## CurrentDate

`CurrentDate$()`  


**Parameters**

- None

Returns the current date in the format: DD MON YYYY (i.e. 10 DEC 2000).

```blitzbasic
; Print the current date to the screen





Print "The date is:" + CurrentDate$()
```

## CurrentTime

`CurrentTime$()`  


**Parameters**

- None

Returns the current time in the format: HH:MM:SS (i.e. 14:31:57).

```blitzbasic
; Print the current time to the screen





Print "The Time is:" + CurrentTime$()
```

## CreateTimer

`CreateTimer (frequency)`  


**Parameters**

- frequency = usually a framerate like 50 or 60

Use this command in conjunction with the WaitTimer command to control the  speed of program execution (fps). You will use this in your main screen redraw  loop to control the playback speed to match the proper speed. This will prevent  your games from playing back too fast on computers faster than yours. Use of  this system is VERY GOOD practice, as your game will be played on a variety  of computers.

```blitzbasic
; Create the timer to track speed


frameTimer=CreateTimer(60)





; Your main screen draw loop


While Not KeyHit(1)


WaitTimer(frameTimer) ; Pause until the timer reaches 60


Cls


; Draw your screen stuff


Flip


Wend
```

## FreeTimer

`FreeTimer (timer_variable)`  


**Parameters**

- timer = any valid timer variable created with the CreateTimer command.

This command will destroy a timer variable created with the with the CreateTimer command and free the memory it was  using. It is a good practice to destroy elements in your game you are no longer  using.

```blitzbasic
; Create the timer to track speed


frameTimer=CreateTimer(60)





; Your main screen draw loop


While Not KeyHit(1)


WaitTimer(frameTimer) ; Pause until the timer reaches 60


Cls


; Draw your screen stuff


Flip


Wend





; Kill the timer


FreeTimer(frameTimer)
```

## WaitTimer

`WaitTimer (timer_variable)`  


**Parameters**

- timer = any valid timer variable created with the CreateTimer command.

Use this in conjunction with the CreateTimer  command. This command will halt execution until the timer reaches its value.  This is useful to control the execution speed of your program. Check out the CreateTimer command for more.

```blitzbasic
; Create the timer to track speed


frameTimer=CreateTimer(60)





; Your main screen draw loop


While Not KeyHit(1)


WaitTimer(frameTimer) ; Pause until the timer reaches 60


Cls


; Draw your screen stuff


Flip


Wend
```
