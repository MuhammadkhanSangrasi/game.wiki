from flask import Flask, render_template, request

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/game', methods=['GET', 'POST'])
def game():
    if request.method == 'POST':
        # Handle form submission
        guess = int(request.form['guess'])
        result = check_guess(guess)
        return render_template('game.html', result=result)
    else:
        # Show the game page
        return render_template('game.html')

def check_guess(guess):
    # Your game logic goes here
    # This is just an example
    answer = 42
    if guess < answer:
        return "Too low!"
    elif guess > answer:
        return "Too high!"
    else:
        return "Congratulations! You guessed the number."

if __name__ == '__main__':
    app.run(debug=True)
