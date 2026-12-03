"""
PROJECT: Number Guessing Game & Word Counter
LANGUAGE: Python 3
LEVEL: Beginner to Intermediate
"""

import random
import os
from datetime import datetime



high_scores = []



def get_integer(message, minimum=None, maximum=None):

    while True:
        try:
            number = int(input(message))

            if minimum is not None and number < minimum:
                print(f"Enter a number greater than or equal to {minimum}.")
                continue

            if maximum is not None and number > maximum:
                print(f"Enter a number less than or equal to {maximum}.")
                continue

            return number

        except ValueError:
            print("Invalid input! Please enter a whole number.")


def number_guessing_game():

    print("\n========== NUMBER GUESSING GAME ==========")

    print("Select Difficulty:")
    print("1. Easy (1-50, 10 attempts)")
    print("2. Medium (1-100, 7 attempts)")
    print("3. Hard (1-200, 5 attempts)")

    difficulty = get_integer("Choose difficulty (1-3): ", 1, 3)

    if difficulty == 1:
        maximum = 50
        attempts_allowed = 10

    elif difficulty == 2:
        maximum = 100
        attempts_allowed = 7

    else:
        maximum = 200
        attempts_allowed = 5

    secret_number = random.randint(1, maximum)

    attempts = 0
    won = False

    print(f"\nGuess a number between 1 and {maximum}.")
    print(f"You have {attempts_allowed} attempts.")

    while attempts < attempts_allowed:

        guess = get_integer(
            f"\nAttempt {attempts + 1}: Enter your guess: ",
            1,
            maximum
        )

        attempts += 1

        if guess == secret_number:

            print("\nCongratulations! You guessed correctly.")
            print("Attempts used:", attempts)

            won = True

            score = (attempts_allowed - attempts + 1) * 10

            print("Your score:", score)

            high_scores.append({
                "score": score,
                "attempts": attempts,
                "date": datetime.now().strftime("%d-%m-%Y %H:%M:%S")
            })

            break

        elif guess < secret_number:
            print("Too Low! Try a higher number.")

        else:
            print("Too High! Try a lower number.")

        remaining = attempts_allowed - attempts
        print("Remaining attempts:", remaining)

    if not won:
        print("\nGame Over!")
        print("The correct number was:", secret_number)


def analyze_text(text):

    words = text.split()

    characters = len(text)

    characters_without_spaces = len(text.replace(" ", "").replace("\n", "").replace("\t", ""))

    lines = len(text.splitlines())

    sentences = sum(
        text.count(symbol)
        for symbol in [".", "!", "?"]
    )

    return {
        "words": len(words),
        "characters": characters,
        "characters_without_spaces": characters_without_spaces,
        "lines": lines,
        "sentences": sentences
    }



def display_statistics(statistics):

    print("\n========== TEXT STATISTICS ==========")

    print("Total Words:", statistics["words"])

    print("Total Characters:", statistics["characters"])

    print(
        "Characters Without Spaces:",
        statistics["characters_without_spaces"]
    )

    print("Total Lines:", statistics["lines"])

    print("Total Sentences:", statistics["sentences"])

    print("=====================================")



def word_counter():

    print("\n========== FILE-BASED WORD COUNTER ==========")

    print("1. Enter text manually")
    print("2. Read text from a file")

    choice = get_integer("Choose option (1-2): ", 1, 2)

    if choice == 1:

        print("\nEnter your text below.")
        print("Type END on a new line to finish.")

        text_lines = []

        while True:

            line = input()

            if line.strip().upper() == "END":
                break

            text_lines.append(line)

        text = "\n".join(text_lines)

    else:

        filename = input("Enter text file path: ").strip()

        if not os.path.isfile(filename):
            print("Error: File not found.")
            return

        try:
            with open(filename, "r", encoding="utf-8") as file:
                text = file.read()

        except (OSError, UnicodeError) as error:
            print("Unable to read file:", error)
            return

    if not text.strip():
        print("The file or text is empty.")
        return

    statistics = analyze_text(text)

    display_statistics(statistics)

    save = input("\nSave report to a file? (yes/no): ").strip().lower()

    if save == "yes":

        report_name = "word_count_report.txt"

        try:
            with open(report_name, "w", encoding="utf-8") as report:

                report.write("WORD COUNTER REPORT\n")
                report.write("===================\n\n")

                for key, value in statistics.items():
                    report.write(f"{key.replace('_', ' ').title()}: {value}\n")

            print("Report saved successfully:", report_name)

        except OSError as error:
            print("Unable to save report:", error)




def show_high_scores():

    print("\n========== HIGH SCORE HISTORY ==========")

    if not high_scores:
        print("No game scores available.")
        return

    for index, record in enumerate(high_scores, start=1):

        print(f"\nGame {index}")
        print("Score:", record["score"])
        print("Attempts:", record["attempts"])
        print("Date:", record["date"])


def main():

    print("\n==========================================")
    print("   NUMBER GUESSING GAME & WORD COUNTER")
    print("==========================================")

    while True:

        print("\n=============== MAIN MENU ===============")
        print("1. Play Number Guessing Game")
        print("2. Word Counter")
        print("3. View High Scores")
        print("4. Exit")
        print("=========================================")

        choice = get_integer("Enter your choice (1-4): ", 1, 4)

        if choice == 1:

            number_guessing_game()

        elif choice == 2:

            word_counter()

        elif choice == 3:

            show_high_scores()

        elif choice == 4:

            print("\nThank you for using this application!")
            print("Program closed successfully.")
            break



if __name__ == "__main__":
    main()
