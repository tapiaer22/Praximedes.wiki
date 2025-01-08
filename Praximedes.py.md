This module contains the voice assistant code. It is meant to combine [LED_Source.py](https://github.com/tapiaer22/Praximedes/blob/main/src/LED_source.py) and [Spotify_Controller.py](https://github.com/tapiaer22/Praximedes/blob/main/src/Spotify_Controller.py) to perform customized actions while speaking.

File of code here: [Praximedes.py](https://github.com/tapiaer22/Praximedes/blob/main/src/Praximedes.py)

> Note: This code requires you to import the files Spotify_Controller.py and LED_Source.py

<br><br><br>





### Initialization
```python
prax = Praximedes(logs=True, print_speech=True, confirmation_message="Hell yeah boss...")   # Initializae class with default settings
```
Parameters:
- `logs`: output logs on a file (optional)
- `print_speech`: print what is being spoken by the PC to the console (optional)
- `confirmation_message`: message for PC to say after executing a method. You can personalize this (optional)

<br><br><br>




### Methods

#### `speak(message)`
  <br>A message for the PC to say
```python 
prax = Praximedes()   # Initialize class
prax.speak("Hello World!") # PC will say "Hello World!"
```
<br>

#### `confirm_command_message(command)`
  <br>This is a decorator that is not meant to be used outside the class. It is a wrapper that says the `confirmation_message` when executing a method within the class. It should be used if you want to add more methods to the class and you want a message to be said when calling it.
```python
class Praximedes:
   __init__(...)
   ...
   #Your customized function
   @confirm_command_message
   def welcome_user(self):
      # Your code for this method
      # ---code--------
      # ...
      # ---more code---
```
<br>

#### `set_voice_settings(voice,rate,volume)`
  <br> This are the voice setting for the PC.

   Parameteres:
  - `voice`: could be 'male' or 'female'. Default is 'female'. (optional)
  - `rate`: rate of speech at 'words per minute', within 60-300 words per minute inclusive. Default is 180. (optional)
  - `volume`: volume of PC when speaking, between 0 - 1.0: `0` being mute and `1.0` being the loudest. Default is `1.0`. (optional)
```python
prax.set_voice_settings('male',120,0.5)     # Change voice to male, at 120 wpm, and volume at 50%
prax.speak("This is a new voice setting")   # Will speak with new voice settings
```
<br>

#### `transcribe_action(language='en')`
  <br>This function captures audio from the microphone and returns a transcription of what was said. It uses the specified language for transcription; in this case, it will listen in english: `'en'`
  
  Parameters:
  - `language`: the language for transcription. (optional)
  
  Returns:
  -  `query`: A string of the transcribed text of the audio captured
```python
# Transcribe message in English
transcription_en = prax.transcribe_action()
print(transcription_en)

# Transcribe message in Spanish
transcription_es = prax.transcribe_action('es')
print(transcription_es)
```
<br>

#### `LED_turnOn()`
  <br>(async) Turn on LED lights while getting PC confirmation message
```python
# Make the function awaitable
await prax.LED_turnOn()   # Turn on lights

# or, explicitly run the awaitable
asyncio.run(prax.LED_turnOn())
```
<br>

#### `LED_turnOff()`
  <br>(async) Turns off LED lights while getting PC confirmation message
```python
# Make the function awaitable
await prax.LED_turnOff()   # Turn off lights

# or, explicitly run the awaitable
asyncio.run(prax.LED_turnOff())
```

#### `engage_chillmode()`
  <br>(async) Customized function made by developer. Turns LED lights on, changes the color to a chill environment, and plays a chill spotify playlist 🤙🏾
```python
# Make the function awaitable
await prax.engage_chillmode()   # Chill mode: ON

# or, explicitly run the awaitable
asyncio.run(prax.engage_chillmode())
```

<br><br><br>
  








### Examples

A simple scenario to turn on led lights while the PC says "turning on LED lights":
```python
#Assuming that Praximedes.py was imported
import asyncio

prax = Praximedes()   # Initialize praximedes with default settings
asyncio.run(prax.LED_turnOn())
```

<br><br>

A scenario where commands are executed based on user voice input:
```python
#Assuming that Praximedes.py was imported
import asyncio

prax = Praximedes()   # Initialize praximedes with default settings
action = prax.transcribe_action()   # Transcribe in english language

if 'turn on lights' in action:
    asyncio.run(prax.LED_turnOn())    # Turn on LED lights
elif 'turn off lights' in action:
    asyncio.run(prax.LED_turnOff())   # Turn off LED lights
else:
    prax.speak("You did not mention something I could do... :(")
```

<br><br>

A scenario where user suggests a LED color to change to:
```python
#Assuming that Praximedes.py was imported
import asyncio

prax = Praximedes()   # Initialize praximedes with default settings
action = prax.transcribe_action()   # Transcribe in english language

if 'change color' in action:
    prax.speak("What color would you like to see?")
    color = prax.transcribe_action()    # Save color that is requested by user
    asyncio.run(prax.LED_changeColor(color))     # Change LED lights to user specified color
else:
    prax.speak("You did not mention something I could do... :(")
```

<br><br>
