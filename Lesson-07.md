<h1 id="lesson">What is a Variable?</h1>

[Lesson 7](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)  |    [Challenge 3](#c3)    

<p>OK. So you've built a controller for the drone using a keyboard. Cool! Now we're going to begin autonomous development / flying without a controller.</p>
<h3>Let's work Variables to understand them...</h3>

1. In Snap create a New Project and Save it as **Lesson 7 - Variables**.
2. Create the following blocks...

<img src="images/09_Lesson_07/01-starting-blocks.png" />

3. Now change the the <u>Variables Library</u>

<img src="images/00_reused/library-variables.png" />

4. Click the button ... **Make a variable**

<img src="images/00_reused/variable-make.png" />

5. You will see a popup window asking you to name the variable.
6. Name it: **var50**
7. Then click on the words **for this sprite only**
8. Click **OK**

<img src="images/09_Lesson_07/03-for-this-sprite-only.png" />

9. In the left-hand column you should now see the a new block called: **var50**


<img src="images/09_Lesson_07/04-var50-created.png" />

<blockquote><em>Note: You cannot start a variable name with a number. It is best to start all variables with letters.</em></blockquote>

10. Click, Drag, and Snap the variable **var50** over and into the **pitch [ 0 ]** field replacing the number <u>0</u> with the <u>var50</u> variable.

<img src="images/09_Lesson_07/05-drag-and-snap-variable.png" />

11. Next find the **set [ ] to [ 0 ]** block.
12. Drag and Snap this block between **when [ t ] key press** and **flight event [ TAKE_OFF ]**

<img src="images/09_Lesson_07/06-set-var50-value.png" />

13. Just like the picture above... Change the value from <u>0</u> to <u>50</u>. And Click on the drop-down arrow to select <u>var50</u>
14. You just created a variable and assigned it a value. So when ever we press the "t" letter to take off. The variable **var50** will equal **50**. When we press the letter <u>u</u> our pitch speed will be set to <u>50</u>. 

<p>As you can see variable is a placeholder for a value. If we had just that in the beginning some of you might have been a little confused, plus it's a lot more fun in a hands-on environment!</p>

<h1 id="c1">Challenge 1: Practice with Variables</h1>

[Lesson 7](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    

<img src="images/00_reused/block-c1.png" />

<p>OK. So we know how to create/make and assign a value to variable. We also know how to use that variable to replace static values like we did with pitch.</p>

<p>For this challenge make 4 variables and set their values as follows:</p>

- plus50 = 50
- min50 = -50
- plus30 = 30
- min30 = -30

1. Open the completed **Lesson 6 - Yaw Left and Yaw Right**.
2. Just like in **Lesson 7** insert the 4 variable blocks and set their values using the **set [ ] to [ ]** block between **when [ t ] key pressed** block and **flight event [ TAKE_OFF ]** block.
3. Replace the values for throttle, pitch, roll, and yaw.
4. Test out your code to make sure the variable assignment is working when you TAKE_OFF.

<img src="images/00_reused/block-pause-think.png" />

<p>Did you understand the challenge? If not, go back and look at Lesson 7. Remember you need to first make the variable, then replace the static values like the number 50 with the newly created variable block, and finally you need to "set" the value of the variable when you take off.</p>

<h1 id="c2">Challenge 1: Practice with Variables</h1>

[Lesson 7](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    

<img src="images/00_reused/block-c2.png" />

1. Create a New Project
2. Save as: **UAV Variables**
3. From now own, every project needs to have the following set of blocks which we will refer to as the **"Kill Switch"**...which you now know cancels any code currently running and stops all processes.

<img src="images/00_reused/blocks-kill-switch.png" />

4. Using the 



<img src="images/00_reused/block-pause-think.png" />

<p>•••</p>