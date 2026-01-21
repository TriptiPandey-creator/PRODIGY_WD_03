# PRODIGY_WD_03
A simple and interactive tic-tac-toe game built using HTML, CSS, and JavaScript. It handles player turns, tracks game state, and checks win or draw conditions dynamically.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tic Tac Toe</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f7fb;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    .game {
      text-align: center;
    }

    h1 {
      margin-bottom: 15px;
    }

    .board {
      display: grid;
      grid-template-columns: repeat(3, 100px);
      grid-gap: 8px;
      margin: 20px auto;
    }

    .cell {
      width: 100px;
      height: 100px;
      background: white;
      font-size: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }

    .cell:hover {
      background: #eef1ff;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      border-radius: 6px;
      background: #4a63ff;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #3948cc;
    }

    .status {
      font-size: 18px;
      margin-top: 10px;
    }
  </style>
</head>
<body>

<div class="game">
  <h1>Tic Tac Toe</h1>
  <div class="board" id="board"></div>
  <div class="status" id="status">Player X's turn</div>
  <br>
  <button onclick="resetGame()">Restart</button>
</div>

<script>
  const board = document.getElementById("board");
  const statusText = document.getElementById("status");

  let currentPlayer = "X";
  let gameActive = true;
  let gameState = ["", "", "", "", "", "", "", "", ""];

  const winningCombinations = [
    [0,1,2], [3,4,5], [6,7,8],
    [0,3,6], [1,4,7], [2,5,8],
    [0,4,8], [2,4,6]
  ];

  function createBoard() {
    board.innerHTML = "";
    gameState.forEach((_, index) => {
      const cell = document.createElement("div");
      cell.classList.add("cell");
      cell.addEventListener("click", () => handleClick(index));
      board.appendChild(cell);
    });
  }

  function handleClick(index) {
    if (gameState[index] !== "" || !gameActive) return;

    gameState[index] = currentPlayer;
    board.children[index].textContent = currentPlayer;

    checkResult();
  }

  function checkResult() {
    let win = false;

    for (let combo of winningCombinations) {
      const [a, b, c] = combo;
      if (
        gameState[a] &&
        gameState[a] === gameState[b] &&
        gameState[a] === gameState[c]
      ) {
        win = true;
        break;
      }
    }

    if (win) {
      statusText.textContent = `Player ${currentPlayer} wins 🎉`;
      gameActive = false;
      return;
    }

    if (!gameState.includes("")) {
      statusText.textContent = "It's a draw 😐";
      gameActive = false;
      return;
    }

    currentPlayer = currentPlayer === "X" ? "O" : "X";
    statusText.textContent = `Player ${currentPlayer}'s turn`;
  }

  function resetGame() {
    currentPlayer = "X";
    gameActive = true;
    gameState = ["", "", "", "", "", "", "", "", ""];
    statusText.textContent = "Player X's turn";
    createBoard();
  }

  createBoard();
</script>

</body>
</html>
