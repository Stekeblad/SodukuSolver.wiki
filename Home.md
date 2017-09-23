Welcome to the SodukuSolver wiki!
The wiki is based on release version 1.0.0

## Understanding the UI
![The UI at launch](https://drive.google.com/file/d/0Bw3YhbiZ0I3nUk9BVnpLN2xGeWs/preview)
Then you first launch SodukuSolver there is not much you can do, the first thing you need to do is to press the "Start/Restart" button.

![UI after Start/Restart is pressed](https://drive.google.com/file/d/0Bw3YhbiZ0I3nb2pEMlpUcG16WHc/view?usp=sharing)
Then Start/Restart (1) is pressed all the cells for numbers on the top part of the window (7) is created, the presets list is populated (3) and the other buttons is enabled. If (1) is pressed again then all cells and text fields are cleared.

The presets in the list (3) are manly for testing purpose and is hard-coded soduku boards that can be loaded to the cells above by clicking on one of them and then clicking the "load a default" button (4).

After loading a board or manually entering numbers you can press the "Solve" (2) button to tell the program to attempt solving it. Before the solving actually starts all cells are checked to see if they contain valid characters or is empty. All valid characters is: a single space and the numbers 0 to 9. Any other character or if a cell contains more than one character it is considered invalid content and the position of that cell is displayed in text field (6). Another error at this point is that one number is found to occur more than once in a row, column or square, this will also appear in (6).

The cell the error was found in has two digits, the first tells the row (starting at 0 in the top left corner going down) and the second is the column (starting at 0 in the top left corner going right).

If the test is successful the actual solving begins and a timer is started. The output in text field (6) will now state if the solve was successful or not and text field (5) will tell how many microseconds the solve attempt took.

## Little about the solving algorithm

The solving function does not 'guess', if it is not sure that a certain number should go in a specific cell it will not place a number in it.

To figure out what to place in a cell the function has two algorithms it is using. Here is a very short description of how they work, for more details check the code ([Code starts here](https://github.com/Stekeblad/SodukuSolver/blob/87170bb56215a46b57da4263c1c84f3c10131a3a/src/sample/SodukuSolver.java#L59)).

The first algorithm only places a number in a cell if that number is the only number that can be placed there based on what numbers already exists in that row, column and square.

The second algorithm only places a number in a cell if that is the only cell that number can be placed in that row, column or square.

They sound similar but they are not, you may need to read it again a few times. Maybe I will add a more detailed description in the future that will be easier to understand and not as complicated as trying to understand the code.