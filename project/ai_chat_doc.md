# AI Conversation Documentation

**Project:** Gamified To-Do List Manager (CTI 110)
**Student:** Holly Rudisill
**Date:**  12/01/2026

## LLM and Model

| Item | Details |
|---|---|
| LLM | Claude, made by Anthropic (used through claude.ai in my Project named "CTI - 110") |
| Specific model, Part 2 (gamification conversation) | Claude Sonnet 5.5 |
| Specific model, Part 1 (original to-do list manager conversation) | [Write the model name shown in that chat's model selector] |

Every prompt I sent is copied below exactly as I typed it, including typos and spacing. Claude's replies are summarized in italics, not copied in full.

---

## Part 1: Original To-Do List Manager (earlier conversation)

This is where the project started: the prompt for the to-do list manager, the pseudocode, and the follow-up improvements (saving to a file, due dates, removing items, checking off and unchecking items, weeks running Sunday through Saturday, sorting by due date, no third-party libraries, and the Word document). Paste each prompt below in the order I sent it, exactly as typed. Add as many entries as needed.

**Prompt 1.1**

```text
I have a Python to-do list manager that saves tasks to a file, asks for a due date, lets me remove items, lets me check off and uncheck completed items, and displays tasks grouped by week (Sunday through Saturday) in ascending due-date order. Please update it into a game with these requirements:
1. Use only Python's standard library. The game must import and use the random and time libraries.
2. Include emojis to make the game more visually appealing, and keep them in one dictionary near the top of the file so they are easy to change.
3. When adding a task, ask for its size (Small, Medium, Large, or Boss) in addition to the due date. Small = 10 points, Medium = 20 points, Large = 50 points, Boss = 300 points.
4. Checking off a task adds points to a vault. Unchecking a task takes back exactly those points. Removing a task earns nothing.
5. Add a reward shop where points buy real-life rewards such as watching TV for 2 hours, crocheting for 4 hours, and buying yarn (no more than $20 total). Better rewards cost more points and unlock as I progress.
6. Bigger tasks, such as completing a course for the semester, must earn much bigger rewards.
7. Save all game progress to a file, and show an easy-to-read task list and stats screen at the end of the program.
8. Add comments so a beginning student can follow the code, and build it in small steps.

```

*Claude's reply: [one or two sentences on what Claude produced]*

**Prompt 1.2**

```text
Define what makes a task Small, Medium, Large, or Boss using estimated effort instead of task type. Small is under 30 minutes, Medium is 30 minutes to 2 hours, Large is 2 to 6 hours or spread over several days, and Boss is weeks of work or a major milestone. If a task falls between two sizes, choose the smaller one.
```

*Claude's reply: [one or two sentences on what Claude produced]*

**Prompt 1.3**

```text
Use due dates in the scoring. Finishing a task one or more days early earns a 10% bonus, finishing on the due date earns full points, finishing 1 to 3 days late earns 75%, and finishing 4 or more days late earns 50%. Boss tasks are exempt. Late tasks must never remove points from the vault and must never break a streak.
```
**Prompt 1.4**

```text
Add a streak. A streak week is any 4 days out of the week (Sunday through Saturday) where at least one task is completed, so rest days are built in. A 5th active day earns a flat 25 bonus points. Consecutive streak weeks add a bonus to task points: 2 weeks +5%, 4 weeks +10%, 8 weeks +15%, and 12 or more weeks +20%. Boss tasks are exempt. A week with fewer than 4 active days resets the streak, but points and levels are never lost.
```

**Prompt 1.5**

```text
Add surprise using the random library. Each completed task has a 10% chance of a critical hit that doubles its points. Show a randomly chosen encouragement message after every completed task. Rewards from the same tier should be picked at random when they come from a chest.
```
**Prompt 1.6**

```text
Add levels based on total points earned. Levels never go down and spending points does not lower them. Higher levels unlock better reward tiers. Add cosmetic badges (no points) for achievements such as Early Bird, Four Alive, Five Alive, Lucky Strike, Right on Time, Overachiever, Clean Slate, Comeback Kid, Chest Opener, and Boss Slayer.
```

**Prompt 1.7**

```text
Add mystery chests that are earned by defeating a Boss task or completing the weekly quest. Opening a chest drops a Bronze, Silver, Gold, or Platinum reward using weighted odds that improve at higher levels. Boss chests never drop Bronze. Show the odds before opening. After 5 chests in a row without a Gold or better, the next chest is a guaranteed Gold. Use pauses so opening a chest feels dramatic.
```

**Prompt 1.8**

```text
Make the weekly quest finish 10 tasks, but if fewer than 10 tasks are due that week, scale the quest to the number due. Require at least 3 tasks due to have a quest, and lock the target at the start of the week so removing tasks cannot lower it. Limit yarn to $20 total per week, and save the date every time a reward is used.
```

**Prompt 1.9**

```text
Change task entry to a single line in the form: task name, size of task, due date. Use commas as the separator, but let the task name contain commas by reading the size and due date from the end of the line. Accept small, medium, large, or boss (or s, m, l, b), and dates as YYYY-MM-DD or MM/DD/YYYY. If the line is wrong, say exactly what is wrong and ask again. Keep the Boss confirmation. This will also make it easier to move tasks into a SQL database later.
```

*Claude's reply: A working TO DO list manager but not as effective as I wold like it to be.*

---

## Part 2: Gamifying the To-Do List Manager (planning through the finished game)

### Prompt 2.1

```text
I previously made a To-do list manager with Claude, I would like to update this program and gamify it.  Give me some ideas on how to turn the to-do list manager into a game with rewards and incorporate rewards like watching tv for 2 hours, crocheting for 4 hours, buy new yarn not more than $20 total purchase with the rewards getting better as you complete more task.  Bigger tasks like complete a course for the semester have a bigger rewards. Do not build the program yet just gives ideas following my theme and a few ideas not related to my theme.
```

*Claude's reply: Suggested points and reward tiers, task size multipliers, a reward vault, streaks, levels, a mystery chest, reward guardrails, and weekly quests, plus ideas outside my theme (theme skins, a pet, a focus timer, badges, an accountability partner, penalties).*

### Prompt 2.2

```text
explain how these two features "The game must import and use the `random` and `time` Python libraries." and "The game may include emojis to make it more visually appealing"  might be used in the gamified program
```

*Claude's reply: Explained how `random` could power chests, critical hits, and messages, how `time` could handle pauses, timestamps, and streak dates, and how emojis could mark tiers, task status, and progress bars.*

### Prompt 2.3

```text
yes
```

*Claude's reply: Mapped each game idea onto my existing to-do manager features (adding, due dates, check off, uncheck, remove, saving, weekly display) and listed decisions to make before building.*

### Prompt 2.4

```text
points values small = 10 medium = 20 large = 50 Boss = 300
```

*Claude's reply: Confirmed the values, showed a sample 140-point week, and suggested reward prices (Bronze 30, Silver 80, Gold 150, Platinum 300).*

### Prompt 2.5

```text
define what constitutes a small medium and large task, like is one assignment a small task. or read 10 pages of a book a medium task.  used previous entries as a reference if possible.
```

*Claude's reply: Defined the four sizes by estimated effort, gave examples from my coursework and labs, and added rules such as choosing the lower size when unsure.*

### Prompt 2.6

```text
yes
```

*Claude's reply: Proposed the first version of the streak rules.*

### Prompt 2.7

```text
move on
```

*Claude's reply: Proposed due-date timing adjustments (early bonus, late reduction) that never remove points from the vault.*

### Prompt 2.8

```text
I like this but also add that a streak is getting tasks done any 4 days out of each week.  so that there are rest days built in and a 5th day where tasks are getting completed should give bonus points.
```

*Claude's reply: Redesigned the streak as 4 active days per Sunday-to-Saturday week, with a +25 bonus for a 5th active day and streak bonuses based on consecutive weeks.*

### Prompt 2.9

```text
looks good
```

*Claude's reply: Proposed seven crochet-themed levels and ten cosmetic badges.*

### Prompt 2.10

```text
looks good
```

*Claude's reply: Proposed mystery chest odds that improve with level, a pity timer, and the suspense animation using `time.sleep()`.*

### Prompt 2.11

```text
yes looks good and yes please do
```

*Claude's reply: Wrote the full design summary (points, scoring order, streaks, shop, levels, chests, badges, saved data, menu) and a six-phase build order.*

### Prompt 2.12

```text
scale it to how many tasks are due that week if less than 10 tasks but everything else looks good
```

*Claude's reply: Changed the weekly quest so the target is the smaller of 10 or the tasks due that week, and added safeguards (minimum of 3 tasks, target locked at the start of the week).*

### Prompt 2.13

```text
yes but it in a doc similar to the setup as the one you created for me before and then build the program please
```

*Claude's reply: Built the Python program (gamified_todo.py), tested it with scripted runs, and created a Word document with the main prompt, follow-up prompts, tables, and pseudocode.*

### Prompt 2.14

```text
Continue
```

*Claude's reply: Finished testing (fixed errors in its own test script, reworded the weekly summary messages), checked the finished program end to end, and delivered gamified_todo.py and the Word document.*

### Prompt 2.15

```text
make sure the document and program follow this rubric "This rubric will be strictly followed for grading. Make sure every box below can be checked off before you submit.

Category	Requirement	Points
Game Code
(60 pts)	☐ Program includes a main() function that runs the whole game	10
☐ Program uses at least one additional function beyond main()	10
☐ Main character/object is represented by a Python dictionary	10
☐ Character's key:value pairs change as the game is played	10
☐ Program imports and uses both the random and time libraries	10
☐ Game runs from start to finish without errors, and code is organized/readable with the required title comment block	10
AI Conversation
Documentation
(20 pts)	☐ ai_chat_doc.txt (or .md) includes the LLM name and specific model used, and every prompt sent is included verbatim	10
☐ Documentation begins from the first AI conversation about the project (including planning/brainstorming) and is complete through to the finished game	10
Demo
(20 pts)	☐ Demo shows one complete playthrough of the game	10
☐ Demo is 5 minutes or less	5
☐ Demo completed correctly (in-person demo done live in class, or online video uploaded via Panopto)	5
Total	100'
```

*Claude's reply: Added a title comment block to the program, named the main character dictionary `player` (with name and title keys that change during play), asked for the character's name, re-tested a full start-to-finish playthrough, created this documentation file, and added a demo script to the Word document.*

### Prompt 2.16

```text
is there a way to turn the tasks received into a database so the task stay stored each time the code is accessed and also turn this program into a webpage that is accessible on my cellphone daily?
```

*Claude's reply: Explained that a SQLite database (Python's built-in sqlite3 module) could store the tasks, and described three ways to put the game on a phone (a page published through Claude, a Flask app on a host such as PythonAnywhere, or running it on my own computer). It advised keeping the class version separate.*

### Prompt 2.17

```text
for option 3, could i run it using my cell phone data each time?
```

*Claude's reply: Explained that a home computer can't be reached over cellular data by default, described Tailscale as a private way in, warned against router port forwarding, and noted the computer would need to stay on.*

### Prompt 2.18

```text
let's hold on this issue for now.  can you change the code to have the input for the task to be a single line delimited by commas or another character that makes since.  The input would be as follows "task, size of task, due date".  This might make it easier to put this into a sql database.  what do you think about this idea?
```

*Claude's reply: Gave its opinion on the idea, changed the program so each task is entered on one comma-separated line (read from the right so task names can contain commas), tested it, and updated the Word document and this file.*

### Prompt 2.19

```text
add in prompts from gamified todo manager to ai chat doc to complete the file
```

*Claude's reply: Confirmed that Part 2 already contains every prompt from this conversation, added this prompt, and explained that Part 1 (the earlier to-do manager conversation) still needs my original prompts pasted in because Claude cannot see that earlier chat.*

---

## Finished Game Files

| File | What it is |
|---|---|
| gamified_todo.py | The finished game: main() runs the whole game, the `player` dictionary is the main character, and the program uses `random` and `time`. |
| Gamified_ToDo_Manager_Design.docx | Word document with the main prompt, follow-up prompts shown as improvements, reference tables, and pseudocode. |
| ai_chat_doc.md | This file. |

*Any prompts I send after Prompt 2.19 should be added to the end of Part 2 before I submit.*