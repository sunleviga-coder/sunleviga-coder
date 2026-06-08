## Hi there 👋 I'm sunleviga! 🐍

Technical AI Specialist & Multilingual QA Linguist based in Düsseldorf, Germany. 
I passionately bridge the gap between human language, computational logic, and AI safety.

---

- 🔭 I’m currently working on: Advanced AI Red Teaming, adversarial prompt injections, and domain-specific quality rubrics.
- 🌱 I’m currently learning: Python for automation and text parsing (proudly enthusiastic beginner!).
- 👯 I’m looking to collaborate on: Innovative localization projects, conversational AI formatting, and text-to-speech (TTS) data evaluation.
- 🤔 I’m looking for help with: Building simple Python-based games (like Pacman!) and getting my automation scripts to run without throwing syntax errors on the first try.
- 💬 Ask me about: Prompt engineering, linguistic quality assurance, or how to systematically stress-test conversational models.
- 📫 How to reach me: at sunleviga@gmail.com.
- 😄 Pronouns: She / Her
- ⚡ Fun fact: I am a total tech-and-language nerd at heart! I balance my inner geek as a passionate yoga practitioner. 🧘‍♀️💻

---

### 📊 Tech Stack & Toolkit
* **Hardware:** macOS (MacBook Air M4 Environment)
* **Suites:** Google Workspace, Advanced MS Office Suite
* **AI Environments:** LLM Playgrounds, TTS Frameworks, Automated Annotation Systems



### 🎮 My First Python Script: The "Guess the Number" Mini-Game
*Here is a simple, text-based script I wrote to practice logic flows, loops, and user input handling in Python. Feel free to copy and run it in your terminal!*

```python
import random

def guess_the_number():
    secret_number = random.randint(1, 100)
    attempts = 0
    print("🎮 Welcome to the Number Guessing Game!")
    print("I'm thinking of a number between 1 and 100. Can you find it?")

    while True:
        try:
            guess = int(input("🔢 Enter your guess: "))
            attempts += 1
            
            if guess < secret_number:
                print("📈 Too low! Try a higher number.")
            elif guess > secret_number:
                print("📉 Too high! Try a lower number.")
            else:
                print(f"🎉 Awesome! You guessed it in {attempts} attempts!")
                break
        except ValueError:
            print("❌ Invalid input. Please enter a valid number.")

if __name__ == "__main__":
    guess_the_number()
