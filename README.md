# Rock-Paper-Scessor-Game
import random

def get_user_choice():
    choices = ['rock', 'paper', 'scissors']
    user_input = input("\nEnter your choice (rock, paper, or scissors): ").lower()
    while user_input not in choices:
        print("Invalid choice. Please choose from rock, paper, or scissors.")
        user_input = input("Enter your choice: ").lower()
    return user_input

def get_computer_choice():
    return random.choice(['rock', 'paper', 'scissors'])

def determine_winner(user, computer):
    if user == computer:
        return "tie"
    elif (user == 'rock' and computer == 'scissors') or \
         (user == 'paper' and computer == 'rock') or \
         (user == 'scissors' and computer == 'paper'):
        return "user"
    else:
        return "computer"

def display_result(user, computer, winner):
    print(f"\nYou chose: {user}")
    print(f"Computer chose: {computer}")
    if winner == "user":
        print("🎉 You win this round!")
    elif winner == "computer":
        print("😞 You lose this round!")
    else:
        print("🤝 It's a tie.")

def main():
    user_score = 0
    computer_score = 0

    print("🎮 Welcome to Rock-Paper-Scissors!")
    
    while True:
        user_choice = get_user_choice()
        computer_choice = get_computer_choice()
        winner = determine_winner(user_choice, computer_choice)
        
        display_result(user_choice, computer_choice, winner)
        
        if winner == "user":
            user_score += 1
        elif winner == "computer":
            computer_score += 1

        print(f"\n📊 Current Score --> You: {user_score} | Computer: {computer_score}")
        
        play_again =
        
