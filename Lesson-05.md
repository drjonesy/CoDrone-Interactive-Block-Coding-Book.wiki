<h1 id="lesson">What is Roll?</h1>

[Lesson 5](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<p>For Lesson 5 we will be learning about <strong>Roll</strong>.</p>
<h3>So what is Roll?</h3>
<p>Instead of saying Roll, think step to the left or step to the right. Imagine you are in a snowball fight. Someone throws a snowball at you and you step to the left. Or imagine you throwing water balloons with friends. Someone throws a water balloon at you and you dodge it by stepping to the right. This is what we mean by roll. But since the drone doesn't have any feet it slightly leans to right like it is going to roll and then moves right.</p>

<p>Take a look at the example below to visually understand <strong>Roll</strong>.</p>

<img src="images/00_reused/drone-roll.png" />

<h3>Let's begin the lesson</h3>

1. We are going to learn about a new block in this lesson called **roll[ ]**.
2. Open: **Lesson 4 - Wait then Pitch**
3. Now in the <u>File Menu</u> select **Save As** and rename this project to **Lesson 5 - Roll Around**
4. Create a block that pauses the drone in it's current position and set the key to letter **"p"** for <u>pause</u>. Use [Lesson 4 Challenge 1](../wiki/Lesson-04) if you need help.
5. Your current blocks should look like the following...

<img src="images/07_Lesson_05/01-starting-blocks-v3.png">

6. Make sure you are in the <u>Control Library</u>

<img src="images/00_reused/library-control.png" />

7. Drag onto the stage a **when [ ] key pressed** block.
8. Set the key to the letter **[ h ]**
9. Now switch over the <u>Codrone Library</u>

<img src="images/00_reused/library-codrone.png" />

10. Drag and snap a **roll [ ]** block under the **when [ h ] key pressed** block.
11. Then drag and snap a **send Command** block under the **roll [ ]** block.
12. Set the value of the **roll [ ]** block to **roll [ -30 ]**.

<img src="images/07_Lesson_05/02-roll-left-30.png" />

13. Make a copy of this new set of blocks.
14. In the new block **when [ h ] key pressed** change to **when [ k ] key pressed**
15. In the new block **roll [ -30 ]** change to **roll [ 30 ]**.

<img src="images/07_Lesson_05/03-roll-right-30.png" />

16. We need to modify one last block. Unders the **thottle [ 0 ]** block add a **roll[ 0 ]**
17. You need this so the drone will stop rolling when you press the letter **"p"** 
18. The completed blocks should similar to the picture below...

<img src="images/07_Lesson_05/04-completed-v3.png" />

<h1 id="c1">Challenge 1: Be a Square</h1>

[Lesson 5](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c1.png" />

<p>For this challenge you will use <strong>Throttle, Pitch, and Roll</strong> to fly in a square pattern.</p>

<blockquote><em>Note #1: Since we haven't learned how to turn the face of the drone left or right yet. You will need to Roll LEFT and RIGHT and Pitch Forward and Backward!</em></blockquote>

<p>Your challenge is mimic the image below...follow the steps below for assistance.</p>

<img src="images/07_Lesson_05/05-challenge-1.png" />

* Take off
* Fly Forward
* Pause
* Fly Right
* Pause
* Fly Backward
* Pause
* Fly Left
* Pause
* Land

<img src="images/00_reused/block-pause-think.png" />

<p>So what did you thinks about this challenge? Did you think is was easy or hard? It should have been easy because we told you steps to fly. It's important to know when to use the pause block and when not too! Do you feel like you're beginning to understand how a drone flys in the air?</p>

<h1 id="c2">Challenge 2: The Maze</h1>

[Lesson 4](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c2.png" />

<p>Using boxes, chairs, stools, tables, and other items. Make path for your drone to fly through and then try to fly through it without touching anything. Make it as simple or complex as you like.</p>

Below is an example using boxes.

<img src="images/07_Lesson_05/06-challenge-2.png" />

<blockquote><em>Note: Remember to use the pause ability to stop your drone from moving any direction!</em></blockquote>

<img src="images/00_reused/block-pause-think.png" />

<p>Were you able to make it around the obsticles the 1st time without touching anything and successfully landing? If not, it's OK. If you want a harder challenge then set up your obsticles and fly from one location to another, land, take off, turn around and fly back through to the start.</p>

<h1 id="c3">Challenge 3: Can't Stop!</h1>

[Lesson 4](#lesson)    |    [Challenge 1](#c1)    |    [Challenge 2](#c2)    |    [Challenge 3](#c3)

<img src="images/00_reused/block-c3.png" />

<p>For this challenge we will do the same as challenge 2 but this time you can't use the pause key. You must fly through and around all obsticles while constantly moving. Do you think you can do it?</p>

<img src="images/07_Lesson_05/07-challenge-3.png" />

<img src="images/00_reused/block-pause-think.png" />

<p>Did you complete the task without pausing? Did you do it on the 1st or 2nd try? If so, you're awesome. If not, then keep on practicing your flying skills and create new obsticles. If you are in a group of two or more than see who can fly the course the fastest.</p>