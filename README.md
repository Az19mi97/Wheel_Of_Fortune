# Project - The Wheel of Fortune

## Project Origin and Context
- Project retrieved from my GitHub account created with my student email, due to loss of access.
- Originally completed as part of the course during the 3rd semester in 2022.
- Re-uploaded to this GitHub repository for reference and portfolio purposes.
  
## Wheel of Fortune
The application is about clicking a button that simulates a wheel of fortune, which then gives a certain number of points.  
The main goal of the game is to guess the word before you lose all 5 lives or before time runs out.

### Prototype
![Screenshot](prototype.png)

### Instructions
- Start the program.  
- Click 'Spin' to take your first turn.  
- You start with 5 lives.  
- Guess the letters of the word.  
- Have an idea what it could be? – Then type it by pressing 'Guess Word'.  
- After the 5th life, the final result will appear.  

### ORDS
WordGenerator.kt
```kotlin
private val availableWords: List<String> = listOf("Android Studio", "IntelliJ Ultimate", "Machine Code", "Compiler Construction", "Innovation Pilot")
