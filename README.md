# TIK-tak-toe-Game
Play and enjoy !!!!



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="sytle.css">
</head>
<body>
    <div class="msg-container hide">
        <p id="msg">Winner</p>
        <button id="new-button"> New Game</button>
    </div>
    <main>
        <h1>Tic Tac Toe</h1>
        <div class="container">
            <div class="game">
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>
            <button class="box"></button>

        </div>
        </div>
        <button class="reset-button">Reset button </button>
    </main>
</body>
<script src="game.js"></script>
</html>



*{
    margin: 0;
    padding: 0;
}
body{
    background-color: #878754ec;
    text-align: center;
    font-size: 2rem;
    color: black;
}
.container{
    height: 70%vh;
    display: flex;
    justify-content: center;
    align-content: center;
    gap: 1.5vmin;
    margin-top: 20px;
}
.game{
    height: 60vmin;
    width: 60vmin;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-content: center;
    gap: 1.5vmin;
  

}
.box{
    height: 18vmin;
    width: 18vmin;
    border-radius: 1rem;
    border: none;
    box-shadow: 0 0 16px rgba(0, 0, 0, 0.1);
    font-size: 8vmin;
    background-color: rgba(234, 130, 238, 0.951);
    color: red;
    cursor: pointer;
}
.reset-button{
    background-color: black;
    color: white;
    border-radius: 0.8rem;
    height: 60px;
    width: 130px;
    font-size: 20px;
    margin-top: 15px;
    border: none;
    cursor: pointer;
}
#new-button{
    background-color: black;
    color: white;
    border-radius: 0.8rem;
    height: 60px;
    width: 130px;
    font-size: 20px;
    margin-top: 15px;
    border: none;
    cursor: pointer;
}
#msg{
    margin-top: 40vmin;
    color: #ffffc7;
    font-size: 5vmin;
}
.msg-container{
    height: 100vmin;
}
.hide{
    display: none;
}



let boxes=document.querySelectorAll(".box");
let resetbtn=document.querySelector(".reset-button");
let newgamebtn=document.querySelector("#new-button");
let msgcontainer=document.querySelector(".msg-container");
let msg=document.querySelector("#msg");

let turnO = true;//player turn

const winpattern = [
    [0,1,2],
    [0,3,6],
    [0,4,8],
    [1,4,7],
    [2,5,8],
    [3,4,5],
    [6,7,8],
    [2,4,6]
];
const resetgame=() => {
    turnO=true;
    enableboxes();
    msgcontainer.classList.add("hide");
}

boxes.forEach((box) =>{
    box.addEventListener("click",() =>{
        if(turnO){
            box.innerText ="O";
            turnO=false;

        }
        else{
            box.innerText ="X";
            turnO=true;
        }
        box.disabled = true;

        checkWinner();
    });
});
const enableboxes =()=>{
    for (let box of boxes) {
        box.disabled = false;
        box.innerText="";
    }
}
const disableboxes =()=>{
    for (let box of boxes) {
        box.disabled = true;
    }
}
const showWinner = (winner) => {
msg.innerText = `Congratulations,Winner is ${winner}`;
msgcontainer.classList.remove("hide");
disableboxes();
}
const checkWinner = () => {
    for(pattern of winpattern){
        let pos1val = boxes[pattern[0]].innerText;
        let pos2val = boxes[pattern[1]].innerText;
        let pos3val = boxes[pattern[2]].innerText;

        if (pos1val != "" && pos2val != "" && pos3val !="") {
            if (pos1val === pos2val && pos2val === pos3val) {
                console.log("Winner =",pos1val);
                showWinner(pos1val);
            }
        }
    }
};
 newgamebtn.addEventListener("click",resetgame);
 resetbtn.addEventListener("click",resetgame);

 


