<h1>ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game</h1> 
<h3>Name: ETHICVARAN S       </h3>
<h3>Register Number : 212224230072           </h3>
<H3>Aim:</H3>
<p>
Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game
</p>
<h1>GOALS of Alpha-Beta Pruning in MiniMax Search Algorithm</h1>

<h3>Improve the decision-making efficiency of the computer player by reducing the number of evaluated nodes in the game tree.</h3>
<h3>Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning and the Minimax algorithm with Python Code.</h3>
<h1>IMPLEMENTATION</h1>

The project involves developing a Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning with the Minimax algorithm. Using this algorithm, the computer player analyzes the game state, evaluates possible moves, and selects the optimal action based on the anticipated outcomes.

<h1>The Minimax algorithm</h1>

recursively evaluates all possible moves and their potential outcomes, creating a game tree.

<h1>Alpha-Beta pruning</h1>

Alpha–Beta (𝛼−𝛽) algorithm is actually an improved minimax using a heuristic. It stops evaluating a move when it makes sure that it’s worse than a previously examined move. Such moves need not to be evaluated further.

When added to a simple minimax algorithm, it gives the same output but cuts off certain branches that can’t possibly affect the final decision — dramatically improving the performance
<hr>
<h2>Sample Input and Output:</h2>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8d5e329a-9aff-41a6-bcf0-46efa10e1b92)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/438b242d-54ba-443e-b040-a936e6ae3b55)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/99a33390-fa11-4ade-a19f-e93bcd7aaec9)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/440797bd-53cb-49c1-b18d-89776864c3e7)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/81575a16-26b2-46f1-a8ac-27c9ed0a0fe5)

## Program:
```

import math

# Initialize the board
board = [" " for _ in range(9)]

HUMAN = "X"
COMPUTER = "O"

# Winning combinations
WINNING_POSITIONS = [
    (0, 1, 2), (3, 4, 5), (6, 7, 8),
    (0, 3, 6), (1, 4, 7), (2, 5, 8),
    (0, 4, 8), (2, 4, 6)
]

nodes_evaluated = 0


# Display the board
def display_board():
    print()
    for i in range(0, 9, 3):
        print(" | ".join(board[i:i+3]))
        if i < 6:
            print("--+---+--")
    print()


# Check winner
def check_winner(player):
    for a, b, c in WINNING_POSITIONS:
        if board[a] == board[b] == board[c] == player:
            return True
    return False


# Check game over
def is_game_over():
    return (check_winner(HUMAN) or
            check_winner(COMPUTER) or
            " " not in board)


# Minimax with Alpha-Beta Pruning
def minimax(is_maximizing, alpha, beta):

    global nodes_evaluated
    nodes_evaluated += 1

    if check_winner(COMPUTER):
        return 10

    if check_winner(HUMAN):
        return -10

    if " " not in board:
        return 0

    if is_maximizing:
        best_score = -math.inf

        for i in range(9):
            if board[i] == " ":
                board[i] = COMPUTER

                score = minimax(False, alpha, beta)

                board[i] = " "

                best_score = max(best_score, score)
                alpha = max(alpha, best_score)

                # Alpha-Beta pruning
                if beta <= alpha:
                    break

        return best_score

    else:
        best_score = math.inf

        for i in range(9):
            if board[i] == " ":
                board[i] = HUMAN

                score = minimax(True, alpha, beta)

                board[i] = " "

                best_score = min(best_score, score)
                beta = min(beta, best_score)

                # Alpha-Beta pruning
                if beta <= alpha:
                    break

        return best_score


# Find the computer's best move
def best_move():

    global nodes_evaluated

    best_score = -math.inf
    move = None
    alpha = -math.inf
    beta = math.inf

    nodes_evaluated = 0

    for i in range(9):
        if board[i] == " ":
            board[i] = COMPUTER

            score = minimax(False, alpha, beta)

            board[i] = " "

            if score > best_score:
                best_score = score
                move = i

            alpha = max(alpha, best_score)

    print("Nodes evaluated:", nodes_evaluated)

    return move


# Main game
def play_game():

    print("TIC-TAC-TOE USING ALPHA-BETA PRUNING")
    print("Human Player: X")
    print("Computer Player: O")

    display_board()

    while not is_game_over():

        # Human turn
        try:
            row = int(input("Enter row (0-2): "))
            col = int(input("Enter column (0-2): "))

            if row not in range(3) or col not in range(3):
                print("Invalid position! Try again.")
                continue

            position = row * 3 + col

            if board[position] != " ":
                print("Position already occupied! Try again.")
                continue

        except ValueError:
            print("Enter valid numbers!")
            continue

        board[position] = HUMAN
        display_board()

        if check_winner(HUMAN):
            print("Human wins!")
            break

        if " " not in board:
            print("It's a tie!")
            break

        # Computer turn
        print("Computer is thinking...")

        position = best_move()
        board[position] = COMPUTER

        print("Computer selected row:", position // 3)
        print("Computer selected column:", position % 3)

        display_board()

        if check_winner(COMPUTER):
            print("Computer wins!")
            break

        if " " not in board:
            print("It's a tie!")
            break


# Start the game
play_game()
```

## Output:

<img width="1132" height="747" alt="image" src="https://github.com/user-attachments/assets/a395ef80-0cce-4ec4-ad35-4296462bd110" />
<img width="928" height="757" alt="image" src="https://github.com/user-attachments/assets/693e1e9c-defc-42d1-9510-e56b06f3b68f" />

## Result :
Thus, the Alpha-Beta Pruning of the Minimax Search Algorithm was successfully implemented using Python for a simple Tic-Tac-Toe game. The algorithm reduces unnecessary node evaluations by pruning branches that cannot affect the final decision, improving the efficiency of the search.

