// Online C++ compiler to run C++ program online
#include <iostream>
#include <cstdlib>   // For rand() and srand()
#include <ctime>     // For time()
using namespace std;

void guess_the_number() {
    srand(time(0));  // Seed the random number generator
    int number_to_guess = rand() % 100 + 1; // Random number between 1 and 100
    int guess = 0;
    int attempts = 0;

    cout << "I'm thinking of a number between 1 and 100." << endl;
    cout << "Can you guess what it is?" << endl;

    while (guess != number_to_guess) {
        cout << "Enter your guess: ";
        cin >> guess;

        // Check for invalid input (e.g., non-integer)
        if (cin.fail()) {
            cin.clear(); // Clear error state
            cin.ignore(1000, '\n'); // Discard invalid input
            cout << "Please enter a valid integer." << endl;
            continue;
        }

        attempts++;

        if (guess < number_to_guess) {
            cout << "Too low. Try again." << endl;
        } else if (guess > number_to_guess) {
            cout << "Too high. Try again." << endl;
        } else {
            cout << "Congratulations! You guessed the number in " << attempts << " attempts." << endl;
        }
    }
}

int main() {
    guess_the_number();
    return 0;
}
