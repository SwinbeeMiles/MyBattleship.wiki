Documented by: Tan Woon Jie

# Battleship Bug

## Planning Phase
1.
![](https://user-images.githubusercontent.com/48273525/55283914-5533e000-5321-11e9-8729-0869f844eb8a.PNG)

At first when the game first loaded, the placement of the ship is vertical,but if the player select to place the ship horizontally, the player cannot switch back to vertical placement of the ship as the vertical button (the button in image above that is in the red circle) is not clickable.

2.
![](https://user-images.githubusercontent.com/48273525/55283916-5f55de80-5321-11e9-9412-01267cd6280e.PNG)

The placement of the ship does not follow the user mouse click. In the image above, the red circle is the box (coordinate 0,0) in the grid where the player clicking at to place his ship but instead the ship is placed at the area highlighted by the lime green circle (coordinate: (3,0) to (3,4)).

3. 
![](https://user-images.githubusercontent.com/48273525/55284112-e8224980-5324-11e9-8bca-05c7e71726e8.PNG)

The button in the red circle in the image above look like a redo button, but it randomise the placement of the ship instead. Spamming the button also sometime make an error sound that only happen when you try place a ship at the position that is already taken by other ship.

4.
![](https://user-images.githubusercontent.com/48273525/55284262-ca0a1880-5327-11e9-8f6b-5db40a252f09.PNG)

Also, the code grid does not match the grid in the game, the bottom 3 rows coordinate:(0,7) to (0,9)  cannot be click (highlighted by the lime green circle in the image above). The place on top of the grid highlighted by red circle can be click to place the ships. **The coordinate shown in the game when placing a ship in a position taken by other ship seem to be in (Y,X) format instead of (X,Y)**.

## Missing sound file after game load
1. 
![](https://user-images.githubusercontent.com/48273525/55283924-71d01800-5321-11e9-8f8b-6e600947bcad.PNG)

This error is found in the git cmd when game is launch and load into main menu.

## Score not saving
1. 
![](https://user-images.githubusercontent.com/48273525/55283929-80b6ca80-5321-11e9-967f-a5a7d47a5271.png)

The image above is an example of my score being saved after winning the game. My score "k75" is circled by the red circle.

![](https://user-images.githubusercontent.com/48273525/55283931-814f6100-5321-11e9-9e40-f140eb60c2c1.png)

The image above is after restarting the game, my score "k75" disappear and "HHH" is saved at that position instead. The game is missing some code to write the new score into the text file to override the old score at specific position.
