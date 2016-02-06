Our game is designed to be played on a computer in a browser. We have a deck button, remove buttons, and a drop down menu style for moving cards to other stacks. Our target user is anyone who wants to have a ton of fun playing this fantastic game! 

Add this to the AcesUp.css file for cool buttons---------------
#remove button{
    font-family: Arial;
    color: #ffffff;
    font-size: 20px;
    background-color: #d93434;
    padding: 10px 20px 10px 20px;
    text-decoration: none;
}

#remove button:hover{
    background-color: #4da352;
    text-decoration: none;
}
----------------------------------------------------

Add the divs around the middle line in AcesUp.html.ftl
-----------------------------------------------------------
<div id="remove">
<BR>Move from column <input type="text" id="from_col"  /> to <input type="text" id="to_col"  /> <button id="moveButton">Move</button>
</div>
--------------------------------------------------------------