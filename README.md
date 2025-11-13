# AI Mood Predictor
import random

print("Welcome to AI Mood Predictor!")
name = input("What's your name? ")

moods = ["Happy 😄", "Sad 😢", "Excited 🤩", "Relaxed 😌", "Angry 😠"]

print(f"{name}, your predicted mood today is: {random.choice(moods)}")
