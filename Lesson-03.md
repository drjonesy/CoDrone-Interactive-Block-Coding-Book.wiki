<h1 id="lesson">What is Throttle?</h1>

[Lesson 3](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)


<p>Before we begin our lesson let's learn how to save, rename, and open a past project.</p>

1. Open the Robolink Snap Block Application.
2. When the popup loads, click: **Go to Snap**
3. For this lesson we don't need add any blocks yet.
4. Find the <u>File Menu</u> icon and click it to open the drop-down menu.

<img src="images/03_Lesson_01/04-file-menu.png" />

5. In the drop-down menu select: **Save As**!
6. This will open a popup window that will allow you rename and save the project.

<img src="images/05_Lesson_03/01-popup-save-as.png" />

7. Rename the project: **Lesson 3 Throttle** and click the **Save** link.

<blockquote>Be aware that currently you can only save to the program. You cannot save outside of the program. Hopefully in the future this will be fixed!</blockquote>

8. Now close the application.
9. Open the application back up.
10. Click on the <u>File Menu</u> icon again and select: **Open** 

<img src="images/05_Lesson_03/02-popup-open-project.png" /> 

11. Congradulations!!! You've successfully Saved, Renamed, and Opened a project.

<p>As you continue reading, This book will say: "Start a New Project and Name it..."</p>
<blockquote>What this means is for you to: Click on the File Menu Icon, Select New, Click the Save As, Rename the file, and click the Save link in the popup window.</blockquote>

<h2>Throttle</h2>
<p>Take a look at the picture below. It shows arrows going up and down. These arrows represent the throttle block.</p>

<img src="images/00_reused/drone-throttle.png" />

<p>Using throttle we can fly up and we can fly down. We can also define how fast we fly up and how fast we fly down. - In Lesson 2 you used the <strong>flight event</strong> command <strong>TAKE_OFF</strong>. This is a custom block that uses throttle!</p>

1. Start a new Project and Name it: **Lesson 3 - Throttle Speed**
2. Let's build the starting blocks. Build the blocks below...

<img src="images/05_Lesson_03/03-starting-blocks.png" />

3. This time we set the key **L** for the landing.
4. Drag onto the stage another **when [] key pressed** and set it to the **w** key

<img src="images/05_Lesson_03/04-key-press-w.png" />

5. Next in the <u>Codrone Library</u> find the **throttle** block.

<img src="images/05_Lesson_03/05-block-throttle.png" />

6. Drag a **throttle** block onto the stage and snap it under the **when [ w ] key pressed** block.

7. Drag and Snap another **send Command** block under the **throttle** block.
8. Change the **throttle** block value **0** to **50**.
9. In the <u>File Menu</u> drop-down click the **Save** link to save your current project.

<blockquote>It is very important to constantly save while developing code. Sometimes the computer will encounter an error while you are working and shut down your application or the entire computer will restart. If you forgot to save, then you would have to go back retype (build) your code again. Six blocks isn't that bad but do you think you could remember 100 lines of code? -- Make Saving a Habit!</blockquote>

10. Our new **throttle** command blocks should look like the following...

<img src="images/05_Lesson_03/06-throttle-up-blocks.png" />

11. Duplicate this code and change the **throttle** value to equal **-50**
12. Then change the **when [ w ] key pressed** to the letter **s** 

13. You should now have four key commands for the drone: TAKE_OFF, LANDING, throttle [50], and throttle [-50].

<img src="images/05_Lesson_03/07-complete-blocks.png" />

14. Let's test this out:
    1. **Take Off**
    2. **throttle** down by -50
    3. **throttle** up by 50
    4. **Land**

<img src="images/00_reused/block-pause-think.png" />
<p>Did you notice that when you <strong>throttled down</strong> the drone didn't land but stayed at least half an inch above the ground. Do you know why this happend? Discuss this concept with others. Show them what happens when you <strong>throttle</strong> down. Ask another person if they know why it doesn't just land...?</p>

<h1 id="c1">Challenge 1: Emergency Stop</h1>

[Lesson 3](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c1.png" />

<p>Have you tried to run your code blocks and the drone didn't listen or it went out of control? Well, if you haven't that's great. But we've experienced the problem and had to replace a prop.</p>

<p>In this challenge you will learn about a new feature on the <strong>flight event</strong> block called <u>STOP</u>.</p>

<p>The <strong>STOP</strong> event complete stops all commands and stops the drone from flying. It is a safety precaution. Just in case you need it.</p>

1. Open the: **Lesson 3 - Throttle Speed** project.
2. Make a copy of one of the **when [ ] key pressed** group of blocks.
3. Change the key to the number **0** (zero).
4. Change the **flight event** to **STOP**
5. Save your project as: **Kill Switch - Option**

<p>Your completed code should look similar to the image below...</p>

<img src="images/05_Lesson_03/08-challenge-1-v2.png" />

6. Test your code blocks out. Try pressing the **0** key while the drone is flying up, down, and landing.




<h1 id="c2">Challenge 2: Copy Blocks (Shortcut)</h1>

[Lesson 3](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c2.png" />

<p>Since you are still getting use to programming the CoDrone we are still fully explaing the challenges and showing code.</p>

<p>In this challenge/lesson you learn a few new shortcuts that will speed up your development</p>

1. Open the: **Lesson 3 - Throttle Speed** project.
2. Find the set of blocks for **TAKE_OFF**

<img src="images/05_Lesson_03/09-blocks-take-off.png" />

3. Right-click or control-click (mac) on the **when [ space ] key pressed** block
4. A popup will appear. Click the **duplicate** link.
5. This will make a copy of the block and all blocks attached under it.

<img src="images/05_Lesson_03/10-copy-blocks.png" />

6. This shorcut will help speed up your development when creating similar code blocks.


<h1 id="c3">Challenge 3: Deleting Blocks</h1>

[Lesson 3](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c3.png" />

1. Open the: **Lesson 3 - Throttle Speed** project.
2. Just like copying blocks we can use the same popup to delete blocks.

<blockquote>remember if there any blocks attached below the selected block they will be included in your choice</blockquote>

<h3>(Option 1)</h3>

3. Right-click on a block. Mac/Apple users might have to hold down the control key and click.
4. When you see the popup select: **delete**. 
5. Your blocks will delete.

<img src="images/05_Lesson_03/11-delete-blocks-right-click.png" />

<h3>(Option 2)</h3>

3. Using your mouse. Click and hold down the left-mouse button.
4. Drag the block(s) you've selected in the left-box to delete.

<img src="images/05_Lesson_03/12-delete-blocks-drag.png" />
