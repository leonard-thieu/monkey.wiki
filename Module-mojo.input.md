The input module allows programs to check for user input from a wide variety of devices such keyboards, mice, joysticks and touchsceens.

## Imports

- <code>[mojo.keycodes](Module-mojo.keycodes)</code>

## Functions

- <code>[AccelX](#AccelX) : [Float](Type-Float) ()</code>
- <code>[AccelY](#AccelY) : [Float](Type-Float) ()</code>
- <code>[AccelZ](#AccelZ) : [Float](Type-Float) ()</code>
- <code>[CountJoysticks](#CountJoysticks) : [Int](Type-Int) ( update:[Bool](Type-Bool) )</code>
- <code>[DisableKeyboard](#DisableKeyboard) : [Int](Type-Int) ()</code>
- <code>[EnableKeyboard](#EnableKeyboard) : [Int](Type-Int) ()</code>
- <code>[GetChar](#GetChar) : [Int](Type-Int) ()</code>
- <code>[JoyDown](#JoyDown) : [Int](Type-Int) ( button:[Int](Type-Int), unit:[Int](Type-Int) )</code>
- <code>[JoyHit](#JoyHit) : [Int](Type-Int) ( button:[Int](Type-Int), unit:[Int](Type-Int) )</code>
- <code>[JoyX](#JoyX) : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>
- <code>[JoyY](#JoyY) : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>
- <code>[JoyZ](#JoyZ) : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>
- <code>[KeyDown](#KeyDown) : [Int](Type-Int) ( key:[Int](Type-Int) )</code>
- <code>[KeyHit](#KeyHit) : [Int](Type-Int) ( key:[Int](Type-Int) )</code>
- <code>[MouseDown](#MouseDown) : [Int](Type-Int) ( button:[Int](Type-Int) )</code>
- <code>[MouseHit](#MouseHit) : [Int](Type-Int) ( button:[Int](Type-Int) )</code>
- <code>[MouseX](#MouseX) : [Float](Type-Float) ()</code>
- <code>[MouseY](#MouseY) : [Float](Type-Float) ()</code>
- <code>[PeekChar](#PeekChar) : [Int](Type-Int) ( index:[Int](Type-Int) )</code>
- <code>[TouchDown](#TouchDown) : [Int](Type-Int) ( index:[Int](Type-Int) )</code>
- <code>[TouchHit](#TouchHit) : [Int](Type-Int) ( index:[Int](Type-Int) )</code>
- <code>[TouchX](#TouchX) : [Float](Type-Float) ( index:[Int](Type-Int) )</code>
- <code>[TouchY](#TouchY) : [Float](Type-Float) ( index:[Int](Type-Int) )</code>

## Detailed Discussion

The input module allows programs to check for user input from a wide variety of devices such keyboards, mice, joysticks and touchsceens.

The input module uses a 'polling' input model, meaning that your program must continually check (or 'poll') the state of input devices. Polling should be performed during the OnUpdate phase of your program.

Please see the [Key codes](Key-codes) page for a full list of keyboard, mouse and joystick constants.

## Function Documentation

<h4 id="AccelX"></h4>

#### <code>Function AccelX : [Float](Type-Float) ()</code>

Returns the x compononent of the acceleration applied to the device, as measured by the device's accelerometer if present.

The value returned is in the range -1 to 1 inclusive.

If the device has no accelerometer, 0 is returned.

Accelerometer functionality is currently only available on the android, html5 and ios targets.

<h4 id="AccelY"></h4>

#### <code>Function AccelY : [Float](Type-Float) ()</code>

Returns the y compononent of the acceleration applied to the device, as measured by the device's accelerometer if present.

The value returned is in the range -1 to 1 inclusive.

If the device has no accelerometer, 0 is returned.

Accelerometer functionality is currently only available on the andriod, html5 and ios targets.

<h4 id="AccelZ"></h4>

#### <code>Function AccelZ : [Float](Type-Float) ()</code>

Returns the z compononent of the acceleration applied to the device, as measured by the device's accelerometer if present.

The value returned is in the range -1 to 1 inclusive.

If the device has no accelerometer, 0 is returned.

Accelerometer functionality is currently only available on the android,html5 and ios targets.

<h4 id="CountJoysticks"></h4>

#### <code>Function CountJoysticks : [Int](Type-Int) ( update:[Bool](Type-Bool) )</code>

Returns the number of connected joysticks.

This function is only currently supported for the glfw3 target. It will return 0 for all other targets.

If **update** is true, then the OS is queried to determine the number of joysticks connected. This can be slow, so should be done sparringly.

If **update** is false, then CountJoysticks() returns the result of the last OS query. The OS is always queried the first time CountJoysticks is called.

<h4 id="DisableKeyboard"></h4>

#### <code>Function DisableKeyboard : [Int](Type-Int) ()</code>

On the android and ios targets, this function disables the native virtual keyboard. On all other targets, both EnableKeyboard and DisableKeyboard have no effect.

#### See also

- [EnableKeyboard](#EnableKeyboard)

<h4 id="EnableKeyboard"></h4>

#### <code>Function EnableKeyboard : [Int](Type-Int) ()</code>

On the android and ios targets, this function enables the native virtual keyboard. On all other targets, both EnableKeyboard and DisableKeyboard have no effect.

A virtual keyboard is a graphical representation of a keyboard overlaid on the display that allows users to enter text by means of touching symbols representing keys.

After enabling the virtual keyboard, you program will be able to use GetChar to receive keystrokes, just as if there were a real keyboard present. It is up to the program to eventually call DisableKeyboard when appropriate, for example, when GetChar returns 13 (ie: the 'Enter' key) or 27 (ie: the 'Esc' key).

On the GLFW, HTML5, Flash and XNA (Windows) targets, keyboard support is always assumed to be available and your program can always use GetChar to receive keystrokes.

On the XNA XBOX and Windows Phone 7 targets, keyboard support is currently unavailable.

#### See also

- [DisableKeyboard](#DisableKeyboard)

<h4 id="GetChar"></h4>

#### <code>Function GetChar : [Int](Type-Int) ()</code>

Returns the character code of the next character in the keyboard character queue, or 0 if no more characters are available. The character is removed from the keyboard character queue.

The keyboard queue contains characters codes as opposed to the key codes used by KeyDown and KeyUp. Character codes differ from key codes in that they are generally printable and may be modified by the shift, control and alt keys. Character codes also 'repeat' at a rate determined by the OS.

The mapping from key codes to character codes is controlled by the underlying OS, but in practice will generally map to ASCII codes.

The input module also provides special character code mappings for a number of unprintable keys:

CHAR_TAB, CHAR_BACKSPACE, CHAR_ENTER, CHAR_ESCAPE, CHAR_PAGEUP, CHAR_PAGEDOWN, CHAR_END, CHAR_HOME, CHAR_LEFT, CHAR_UP, CHAR_RIGHT, CHAR_DOWN, CHAR_INSERT, CHAR_DELETE

```monkey
Import mojo

Class MyApp Extends App

    Field text$="Type something:"

    Method OnCreate()
        SetUpdateRate 30
    End

    Method OnUpdate()
        Repeat
            Local char=GetChar()
            If Not char Exit
            If char>=32
                text+=String.FromChar( char )
            Endif
        Forever
    End

    Method OnRender()
        Cls
        DrawText text,0,0
    End
End

Function Main()
    New MyApp
End
```

<h4 id="JoyDown"></h4>

#### <code>Function JoyDown : [Int](Type-Int) ( button:[Int](Type-Int), unit:[Int](Type-Int) )</code>

Return 1 if the specified joystick button is currently held down, else 0.

The button parameter should be one of the following constants:

| Joystick button | Description |
| --- | --- |
| JOY_A | 'A' on Xbox 360 controller, 'Cross' on PS3 |
| JOY_B | 'B' on Xbox 360 controller, 'Circle' on PS3 |
| JOY_X | 'X' on XBox 360 controller, 'Square' on PS3 |
| JOY_Y | 'Y' on XBox 360 controller, 'Triangle' on PS3 |
| JOY_LB | Left shoulder button |
| JOY_RB | Right Shoulder button |
| JOY_BACK | 'Back' on Xbox 360 controller, 'Select' on PS3 |
| JOY_START | Start button |
| JOY_LEFT | Directional pad Left button |
| JOY_UP | Directional pad Up button |
| JOY_RIGHT | Directional pad Right button |
| JOY_DOWN | Directional pad Down button |
| JOY_LSB | Left stick button |
| JOY_RSB | Right stick button |
| JOY_MENU | Menu button |

#### See also

- [JoyHit](#JoyHit)

<h4 id="JoyHit"></h4>

#### <code>Function JoyHit : [Int](Type-Int) ( button:[Int](Type-Int), unit:[Int](Type-Int) )</code>

Return the number of times the specified joystick button has been pressed since the last OnUpdate.

The button parameter should be one of the following constants:

| Joystick button | Description |
| --- | --- |
| JOY_A | 'A' on Xbox 360 controller, 'Cross' on PS3 |
| JOY_B | 'B' on Xbox 360 controller, 'Circle' on PS3 |
| JOY_X | 'X' on XBox 360 controller, 'Square' on PS3 |
| JOY_Y | 'Y' on XBox 360 controller, 'Triangle' on PS3 |
| JOY_LB | Left shoulder button |
| JOY_RB | Right Shoulder button |
| JOY_BACK | 'Back' on Xbox 360 controller, 'Select' on PS3 |
| JOY_START | Start button |
| JOY_LEFT | Directional pad Left button |
| JOY_UP | Directional pad Up button |
| JOY_RIGHT | Directional pad Right button |
| JOY_DOWN | Directional pad Down button |
| JOY_LSB | Left stick button |
| JOY_RSB | Right stick button |
| JOY_MENU | Menu button |

#### See also

- [JoyDown](#JoyDown)

<h4 id="JoyX"></h4>

#### <code>Function JoyX : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>

Returns the x, or horizontal, state of a joystick.

The return value will be in the range -1 to +1, with -1 representing 'left' and +1 representing 'right'.

In the case of controllers with 2 joysticks, the index parameter should be 0 for the left hand joystick, or 1 for the right hand joystick.

Note: On the XNA target, JoyX, JoyY and JoyZ will all return 0 until a joystick button is pressed. This is to comply with xbox live publishing guidelines that state that it must be possible to use any of the 4 controllers to play a game. Mojo will therefore wait until a button is pressed (usually in response to a 'press button to start' style message on the title page) before deciding which controller is in use.

<h4 id="JoyY"></h4>

#### <code>Function JoyY : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>

Returns the y, or vertical, state of a joystick.

The return value will be in the range -1 to +1, with -1 representing 'down' and +1 representing 'up'.

In the case of controllers with 2 joysticks, the index parameter should be 0 for the left hand joystick, or 1 for the right hand joystick.

Note: On the XNA target, JoyX, JoyY and JoyZ will all return 0 until a joystick button is pressed. This is to comply with xbox live publishing guidelines that state that it must be possible to use any of the 4 controllers to play a game. Mojo will therefore wait until a button is pressed (usually in response to a 'press button to start' style message on the title page) before deciding which controller is in use.

<h4 id="JoyZ"></h4>

#### <code>Function JoyZ : [Float](Type-Float) ( index:[Int](Type-Int), unit:[Int](Type-Int) )</code>

On Playstation/Xbox style controllers, JoyZ returns the state of the analog shoulder controls.

The returned value will be in the range 0 to 1, with 0 indicating 'unpressed' and 1 indicating 'fully pressed'.

The index parameter should be 0 for the left handler shoulder control, or 1 for the right hand shoulder control.

Note: On the XNA target, JoyX, JoyY and JoyZ will all return 0 until a joystick button is pressed. This is to comply with xbox live publishing guidelines that state that it must be possible to use any of the 4 controllers to play a game. Mojo will therefore wait until a controller button is pressed (usually in response to a 'press button to start' style message on the title page) before deciding which controller is in use.

<h4 id="KeyDown"></h4>

#### <code>Function KeyDown : [Int](Type-Int) ( key:[Int](Type-Int) )</code>

Returns 1 if the specified key is currently held down, otherwise 0.

#### See also

- [Key codes](Key-codes)
- [KeyHit](#KeyHit)

<h4 id="KeyHit"></h4>

#### <code>Function KeyHit : [Int](Type-Int) ( key:[Int](Type-Int) )</code>

Returns the number of times the specified key has been hit since the last OnUpdate.

Note that any on/off style 'buttons' on any device can be read using the KeyDown and KeyHit commands. For example, to read the state of the left mouse button you can use KeyDown( KEY_LMB ) in addition to MouseDown( MOUSE_LEFT ).

```monkey
Import mojo

Class MyApp Extends App

    Field lineY

    Method OnCreate()
        lineY=DeviceHeight()/2
        SetUpdateRate 30
    End

    Method OnUpdate()

        Local hit=KeyHit( KEY_LMB )    'Uses KeyHit to check the left mouse button.  You could also use MouseHit( MOUSE_LEFT )

        If hit And MouseY()<lineY
            Print "You clicked above the line."
        Else If hit And MouseY()>=lineY
            Print "You clicked on or below the line."
        End
    End

    Method OnRender()
        Cls
        DrawLine 0,lineY,DeviceWidth(),lineY
    End
End

Function Main()
    New MyApp
End
```

#### See also

- [Key codes](Key-codes)
- [KeyDown](#KeyDown)

<h4 id="MouseDown"></h4>

#### <code>Function MouseDown : [Int](Type-Int) ( button:[Int](Type-Int) )</code>

Returns 1 if the specified mouse button is currently held down, otherwise 0.

The button parameter should be one of:

| Mouse button | Description |
| --- | --- |
| MOUSE_LEFT | Left mouse button |
| MOUSE_RIGHT | Right mouse button |
| MOUSE_MIDDLE | Middle mouse button |

#### See also

- [MouseHit](#MouseHit)

<h4 id="MouseHit"></h4>

#### <code>Function MouseHit : [Int](Type-Int) ( button:[Int](Type-Int) )</code>

Returns the number of times the specified mouse button has been pressed since the last OnUpdate.

The button parameter should be one of:

| Mouse button | Description |
| --- | --- |
| MOUSE_LEFT | Left mouse button |
| MOUSE_RIGHT | Right mouse button |
| MOUSE_MIDDLE | Middle mouse button |

#### See also

- [MouseDown](#MouseDown)

<h4 id="MouseX"></h4>

#### <code>Function MouseX : [Float](Type-Float) ()</code>

Returns the x coordinate of the mouse pointer.

On devices with a touch screen but no mouse, MouseX will instead return TouchX( 0 ).

```monkey
Import mojo

Class MyApp Extends App

    Method OnCreate()
        SetUpdateRate 30
    End

    Method OnUpdate()
    End

    Method OnRender()
        Cls
        DrawText "MouseX="+MouseX+", MouseY="+MouseY,0,0
        DrawCircle MouseX,MouseY,10
    End
End

Function Main()
    New MyApp
End
```

#### See also

- [MouseY](#MouseY)
- [TouchX](#TouchX)

<h4 id="MouseY"></h4>

#### <code>Function MouseY : [Float](Type-Float) ()</code>

Returns the y coordinate of the mouse pointer.

On devices with a touch screen but no mouse, MouseY will instead return TouchY( 0 ).

#### See also

- [MouseX](#MouseX)
- [TouchY](#TouchY)

<h4 id="PeekChar"></h4>

#### <code>Function PeekChar : [Int](Type-Int) ( index:[Int](Type-Int) )</code>

Returns the character of the character at the specified index in the keyboard character queue. The character is NOT removed from the keyboard character queue.

If there is no character at the specified index, 0 is returned.

<h4 id="TouchDown"></h4>

#### <code>Function TouchDown : [Int](Type-Int) ( index:[Int](Type-Int) )</code>

Returns 1 if the finger specified by index is currently touching the touchscreen, otherwise 0.

Note that index refers to the order touches have been made. The first finger to touch the touchscreen will be assigned index 0. If another finger then also touches the touchscreen, it will be assigned index 1 and so on.

If a finger is touching, you can get its x and y coordinates using the TouchX and TouchY commands.

On devices with a mouse but no touch screen, TouchDown( 0 ) will instead return MouseDown( MOUSE_LEFT ).

```monkey
Import mojo

Class MyApp Extends App

    Field touching

    Method OnCreate()
        SetUpdateRate 30
    End

    Method OnUpdate()
        touching=0
        For Local i=0 Until 32
            If TouchDown( i ) touching+=1
        Next
    End

    Method OnRender()
        Cls
        DrawText touching,0,0
    End
End

Function Main()
    New MyApp
End
```

#### See also

- [TouchX](#TouchX)
- [TouchY](#TouchY)
- [TouchHit](#TouchHit)
- [MouseDown](#MouseDown)

<h4 id="TouchHit"></h4>

#### <code>Function TouchHit : [Int](Type-Int) ( index:[Int](Type-Int) )</code>

Returns the number of times the specified finger has made contact with the touchscreen since the last OnUpdate.

Note that index refers to the order touches have been made. The first finger to touch the touchscreen will be assigned index 0. If another finger then also touches the touchscreen, it will be assigned index 1 and so on.

If a finger is touching, you can get its x and y coordinates using the TouchX and TouchY commands.

On devices with a mouse but no touch screen, TouchHit( 0 ) will instead return MouseHit( MOUSE_LEFT ).

#### See also

- [TouchX](#TouchX)
- [TouchY](#TouchY)
- [TouchDown](#TouchDown)
- [MouseHit](#MouseHit)

<h4 id="TouchX"></h4>

#### <code>Function TouchX : [Float](Type-Float) ( index:[Int](Type-Int) )</code>

Returns the x coordinate of the finger on a touch screen device.

Note that index refers to the order touches have been made. The first finger to touch the touchscreen will be assigned index 0. If another finger then also touches the touchscreen, it will be assigned index 1 and so on.

On devices with a mouse but no touch screen, TouchX( 0 ) will instead return MouseX.

#### See also

- [TouchY](#TouchY)
- [TouchHit](#TouchHit)
- [TouchDown](#TouchDown)
- [MouseX](#MouseX)

<h4 id="TouchY"></h4>

#### <code>Function TouchY : [Float](Type-Float) ( index:[Int](Type-Int) )</code>

Returns the y coordinate of the finger on a touch screen device.

Note that index refers to the order touches have been made. The first finger to touch the touchscreen will be assigned index 0. If another finger then also touches the touchscreen, it will be assigned index 1 and so on.

On devices with a mouse but no touch screen, TouchY( 0 ) will instead return MouseY.

#### See also

- [TouchX](#TouchX)
- [TouchDown](#TouchDown)
- [TouchHit](#TouchHit)
- [MouseY](#MouseY)
