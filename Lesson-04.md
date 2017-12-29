<h1 id="lesson">What is Pitch?</h1>

[Lesson 4](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<p>In the last lesson we learned to fly our drone up and down. We even created a kill switch in case our drone wasn't listening to our commands.</p>
<p>For Lesson 4 we will be learning about <strong>Pitch</strong>.</p>
<h3>So what is Pitch?</h3>
<p>Pitch allows us to fly forward and backward. If you've ever played baseball, watched a baseball game, or thrown a ball. You might have heard of someone called the <u>Pitcher</u> and the Pitcher throws the ball to catcher. When the Pitcher throws the ball it is called pitching. So when you move the drone forward or backward in a certain direction it is called Pitch!</p>

<p>Take a look at the example below to visually understand pitch.</p>

<img src="images/00_reused/drone-pitch.png" />

<h3>Let's begin the lesson</h3>

1. We are going to learn about a new block in this lesson called **pitch [ ]**.
2. Create a new Project
3. Next in the <u>File Menu</u> select **Save As** and rename this project to **Lesson 4 - Wait then Pitch**
4. Now create the following blocks and assign the keys to your keyboard.

<img src="images/06_Lesson_04/01-starting-blocks.png" />

5. Make sure you are in the <u>Control Library</u>

<img src="images/00_reused/library-control.png" />

6. Drag onto the stage a **when [ ] key pressed** block.
7. Set the key to the letter **[ u ]**
8. Now switch over the <u>Codrone Library</u>

<img src="images/00_reused/library-codrone.png" />

9. Drag and snap a **pitch [ ]** block under the **when [ u ] key pressed** block.

<img src="images/06_Lesson_04/02-block-pitch.png" />

10. Set the **pitch** value to **30**
11. Drag and snap a **send Command** block under the **pitch** block.

<p>At this point your code should look like the image below...</p>

<img src="images/06_Lesson_04/03-pitch-forward-blocks.png" />

12. Next, copy the entire set blocks above. (Remember shortcut from Lesson 3)
13. In the copied set of blocks change the **when [ u ] key pressed** to the letter **"j"**
14. Then change the value of **pitch** to **-30**
15. Make sure you save the project. See the completed code blocks below... 

<img src="images/06_Lesson_04/04-pitch-complete.png" />

<p>The picture below shows what keys we are using on the keyboard for our controller.</p>

<img src="images/06_Lesson_04/05-keyboard-active.png" />

16. You've succussfully added the ability to fly forward and backwards. Go ahead and test it out. Try taking off and then pressing the letter **u** to fly forward and then press the letter **j** to fly backward. Try flying forward and up or down and backwards.

<h1 id="c1">Challenge 1: Stop in Mid-flight</h1>

[Lesson 4](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c1.png" />

<p>This is your first challenge. Only use the blocks we've used so far. Don't add anything new.</p>

<p>Currently we can make our drone fly up, fly down, fly forward, fly backward, take off, land, and cancel(kill) all commands. We've done this using the the following blocks...</p>

<img src="images/00_reused/block-key-pressed.png" width="220" />
<img src="images/00_reused/block-flight-event.png" width="140" />
<img src="images/00_reused/block-throttle.png" width="115" />
<img src="images/00_reused/block-pitch.png" width="90" />
<img src="images/00_reused/block-send-command.png" width="150" />

1. For this challenge, you must create a set of blocks that stops the drone in place and hovers. The drone should not fly forward or backward, up or down, and is should not land.

<blockquote><em>Hint #1: To move the drone with throttle or pitch we add either positive or negative numbers. In this challenge we want the drone to stop moving!</em></blockquote>

2. Are you still having trouble and you need a little help? Just like commands in the Lessons, you need to start with a **when [ ] key pressed** block. We used the letter **"G"** but any letter will work.

<blockquote><em>Hint #2: After we take off. The drone floats in the air and doesn't move. When we press our keys for throttle we either add or subtract 50. Same for pitch. We add or subtract 30.</em></blockquote>

3. Still confused? Did you know that when the drone takes off it throttles up and then resets its value to **0** (zero). So when it isn't moving there is no throttle or anything. It's like it was in landing position....

<img src="images/00_reused/block-pause-think.png" />

<p>Did you get it? If not ask someone around you. If there is no one around then we will help a little more. You only need 4 blocks total for this action. Take a look at the blocks below. Can you guess what the values should be for throttle and pitch?If you are in a class or group talk about what you learned. Are you beginning to understand how a drone works?</p>

<img src="images/06_Lesson_04/06-challenge-1.png" width="300"/>