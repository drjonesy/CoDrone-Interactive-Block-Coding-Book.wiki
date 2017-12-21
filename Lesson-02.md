<h1 id="lesson">Taking Off and Landing</h1>

[Lesson 2](#lesson)    |    [Challenge 1](#c1) 


<p>We will be introducing you to three new blocks and we will be working with two libraries.</p>

1. On the left <u>side panel</u> click on the <strong>Control Library</strong>.

<img src="images/04_Lesson_02/01-library-control.png" />

2. In the <u>Control Library</u> find the block called: <strong>when [space] key pressed</strong>

<img src="images/04_Lesson_02/03-block-when-key-pressed.png" />

3. Now select the <u>Codrone Library</u>

<img src="images/04_Lesson_02/04-select-codrone-library.png" />

4. In the <u>Codrone Library</u> find the block: <strong>flight event</strong>. 

<img src="images/04_Lesson_02/05-block-flight-event.png" />

5. Drag this block onto the stage and snap it under the <strong>when [space] key pressed</strong> block.

<img src="images/04_Lesson_02/06-drag-and-snap-flight-event-block.png" />

6. Next click on the empty drop-down arrow field in the <strong>flight event</strong> block and select the words: <strong>TAKE_OFF</strong>

<img src="images/04_Lesson_02/07-block-flight-event-take-off.png" />

7. Let's make sure the code/command is sent to the drone. In the <u>Codrone Library</u> find the block <strong>send Command</strong>. Snap this block under the <strong>flight event</strong> block.

<img src="images/04_Lesson_02/08-block-send-command.png" />

<blockquote>We're almost done!</blockquote>

8. Repeat the process we just did by adding another <strong>when [space] key pressed</strong> block with a <strong>flight event</strong>block and a <strong>send Command</strong> block. You should have two code blocks now!

<img src="images/04_Lesson_02/09-copy-blocks.png" />

9. In the second code block you just made, change the <strong>flight event</strong> block from <u>TAKE_OFF</u> to <u>LANDING</u>.

<img src="images/04_Lesson_02/10-block-flight-event-landing.png" />

10. Then on the <strong>when [space] key pressed</strong> block click on the black drop-down arrow and select the number <strong>0</strong> (zero). 

<img src="images/04_Lesson_02/11-block-when-key-pressed-0.png" />

<h4>Last step!</h4>
<p>We need to make sure the drone is paired.</p>
<p>Make sure your BLE board is connected to your computer and a charged battery is plugged into your CoDrone.</p>

11. In the <u>Codrone Library</u> click on the block: <strong>Pair with a CoDrone</strong>. This will popup the drone pairing window. Select your drone and click the <strong>Pair</strong> button.

<img src="images/04_Lesson_02/12-block-pair-with-a-codrone.png" />

<img src="images/04_Lesson_02/13-pair-drone-window.png" />

12. Lesson Complete. Let's test it out. Put your drone on the ground or open area and press the space bar on your keyboard. It should take off. To land the drone click the number 0 (zero) on your keyboard.

<img src="images/04_Lesson_02/14-completed-code.png" />


<h1 id="c1">Challenge 1: Rotate 180° (degrees)</h1>

[Lesson 2](#lesson)    |    [Challenge 1](#c1) 


<img src="images/00_reused/block-challenge-1.png" />

<p>In this challenge we will make the drone turn 180° (degrees).</p>

1. You can either use the code from Lesson 2 or create a new project.

2. Just like Lesson 2, create both the <strong>TAKE_OFF</strong> and <strong>LANDING</strong> blocks like this example.

<img src="images/04_Lesson_02/14-completed-code.png" />

3. Now just like the <strong>TAKE_OFF</strong> and <strong>LANDING</strong> blocks of code. Create a new set of blocks with the <strong>flight event</strong> set to <strong>ROTATE_180</strong>.

4. Now let's assign the keys for each command. In many video game for the computer the games can be controlled with keys: W, A, D, S.

5. Let's imagine we've made a drone game. Let's assign <strong>TAKE_OFF</strong> to the key <strong>W</strong>. 

6. Assign the <strong>LANDING</strong> key to <strong>S</strong>.

7. Assign the <strong>ROTATE_180</strong> key to <strong>D</strong>.

8. Pair the drone. And test your code. You should be able to take off, rotate 180° (degrees), and land.

<img src="images/00_reused/block-pause-think.png" />

<p>Did you know you just coded a drone? Oh and did you know you just learned to code if you didn't already know how too? Congradulations! Go tell someone that you wrote your first program that controls a drone. I bet they'll be impressed.</p>


