# AI Reflection Tool

**Latest mockups:** [Yichen's Project](https://www.figma.com/design/SNMPC9HrIMjS0UH0I9JDuw/Yichen-Xiang_LandingPage?node-id=0-1&t=PwpFvl7QvtSgscJT-1)

**Live site:** https://yx3969.github.io/f26-nyu-project-Xiang-Yichen/

## Project Log

### Week 11 — November 23 - 29, 2026

**Main user story:** As a college student, I want to know whether I really understand an AI-generated answer, so that I can learn from it instead of simply relying on it.

**Live page:** https://github.com/yx3969/f26-nyu-project-Xiang-Yichen

**Punch list results**
**Must-ship items finished:** 

- Improved the visibility of the Hint button by adding a text label, background color, border, and different visual states.

- Fixed the issue where unsaved reflection text disappeared when users clicked other buttons.

- Improved the Step 5 input validation and response-saving process.

- Allowed users to undo completed steps while keeping the completion status and progress count consistent.

- Added functionality to the Complete My Check button so that users receive appropriate feedback before and after completing the reflection activity.

**Nice-to-have items finished:**

- Replaced the original Mark Complete buttons with visual checkboxes using CSS.

- Added a dynamic progress bar and percentage indicator.

- Improved the visual design of the Step 5 textarea, label, Save Response button, and Edit Response button.

- Allowed users to edit and save their reflections again after submitting them.

**Items I cut, and why:**

- Full Back navigation: Since my current project focuses on the reflection activity rather than a complete AI chat platform, I changed the Back link into a non-clickable placeholder labeled "Coming soon."

**What my user test showed:**

During the user test, the tester completed most of the tasks without difficulty. However, he could not find the Hint button within 30 seconds. This was surprising to me because the function itself worked correctly, but the user could not easily discover it.

Based on this feedback, I added a visible text label, a background color, and a border to the Hint button. I also kept the lightbulb's color change and added different button states to make the interaction clearer.

This test helped me realize that having a working function does not necessarily mean that users know how to find or use it.

**What changed since my Week 4 mockup, and why (if anything):**

The overall layout, color scheme, and purpose of my project remain consistent with my Week 4 mockup. However, I expanded the original three reflection steps into five steps to provide a more complete reflection process.

I also added more interactive features, including a Hint button with different visual states, completion checkboxes, a dynamic progress bar, an editable reflection response, and final completion feedback. These changes make the page more interactive and help users better understand their progress throughout the reflection activity.

**The hardest problem this semester, and how I solved it:**

The hardest problem for me this semester was understanding the difference between patching and rendering. For example, in Week 8, I directly added or removed the CSS class of the Hint message inside the event handler to control its visibility.

When I started using the `render()` function in Week 9, I was confused about which code should be placed inside `render()` and which code should remain inside event handlers.

To solve this problem, I broke the code into smaller parts, tested different interactions, and used AI to help me understand the relationship between state, event handlers, and `render()`. I gradually understood that event handlers should focus on updating state, while `render()` should update the interface based on the current state.

Understanding this structure helped me implement more complex features in later weeks, such as undoing completed steps, editing saved responses, and updating the dynamic progress bar.

**What I'd build next if I had more time:**

If I had more time, I would connect this reflection tool to an actual AI chat platform so that users could reflect on different AI-generated answers instead of only one example.

I would also allow users to write their own responses for every reflection step and save their reflection history. This would allow users to review their previous reflections and better understand how their learning develops over time.

**AI use:**

For the additional content or visual effects added this week, I made a bit more use of AI to assist. Identify where to add or modify code, and explain how different functions and CSS properties work.

I also used AI to help implement the undo completion function, the Edit Response function, the final completion validation, and the dynamic progress bar. AI assisted me with improving the visual styles and accessibility of the Hint button, completion checkboxes, and response buttons.

During this process, I tested the changes and made additional adjustments based on the actual behavior of my webpage. For example, I reduced the size of the completion checkboxes and removed an expanded clickable area after discovering that it caused the wrong step to be marked as complete.

————————————————————————————————————————————————————————————————

**What the audit showed:**

- The entire audit process went smoothly, and the testers were able to complete the interaction of most tasks and functions. However, there are still some problems where the buttons cannot be found.

**The most surprising thing from your user test:**

- The tester couldn't find the prompt button and failed to turn on this prompt. This will result in users being unable to know why they need to carry out this reflection activity (the purpose of the entire user story).

**USER STORY AUDIT**

**MAIN STORY**: As a college student, I want to know whether I really understand an AI-generated answer, so that I can learn from it instead of simply relying on it.

**Criterion 1:**
  Status (✅)
  Notes: The tester completed it quickly.

**Criterion 2:**
  Status (🟡)
  Notes: The tester did not find the position of the button.

**Criterion 3:**
  Status (✅):
  Notes: The tester completed it quickly.

**USER TEST NOTES**

Maker: Yichen Xiang

Tester: Shikuan Zhu

**Who the user is (one sentence):** A college student who uses generative AI for coursework but wants to make sure they are still actively thinking and learning from the AI answers they receive.

**Task 1 (full main story):** You have received the concept explanation of "self-regulated learning" generated by AI. Use this page to check if you have truly understood the answer and completed the reflection process.

  - **Completed?**  Yes
  
  - **Where they hesitated or got stuck:** N/A
  
  - **What they said they expected:** The entire webpage has a clear purpose and a well-defined process, enabling users to effectively understand the purpose of the webpage. And through interaction, there are no issues in terms of functionality. It can also well correspond to the purpose in the user's story.

**Task 2:** You're not sure why you should think about the answers generated by AI. Find something on the page that can help remind you why you need to complete this task.
  
  - **Completed?**  With trouble (Now Completed)
  
  - **Where they hesitated or got stuck:** The prompt button in the upper right corner of the web page is not easy to be noticed, which may cause users to ignore this prompt information. The tester failed to find the corresponding button within 30 seconds. And no corresponding prompt was received.
  
  - **What they said they expected:** He hopes that the button will become clearer and that users will click it with a more definite purpose.

**Task 3 (optional):** Add your own reflection about something you still do not understand, save it, and check that the page records your response.
  
  - **Completed?**  Yes
  
  - **Where they hesitated or got stuck:** N/A
  
  - **What they said they expected:** This function is very effective. Users can input their own answers and save them. Then, for completed tasks, they can also be marked to represent "completed".

**Tester's one-line takeaway (ask them at the end):**
"The most important thing is to ensure that the prompt buttons become clearer so that users can see and click them."

**PUNCH LIST**

MUST SHIP (aim for 3–5 items; note where each came from: story audit or user test)
- ✅ Confirm that the reflection process can be completed from beginning to end without errors. — story audit
- ✅ Make sure Step 5 user input, empty-input validation, and saved response all work reliably. — story audit
- ✅ Make sure completed-step status and the progress count always agree with each other. — story audit
- ✅ Make sure the Hint button is clearly visible and its purpose is easy to understand. — User test
- ✅ Fix the issue where unsaved reflection text disappears when other buttons are clicked. — Instructor feedback
- ✅ Make the Complete My Check button functional and provide appropriate completion feedback. — Final page audit

NICE TO HAVE
- ✅ Replace the current Mark Complete button with a more visual completion control.
- ✅ Refine the styling of the progress message and add a dynamic progress bar.
- ✅ Continue polishing the Step 5 textarea, label, and Save Response button.
- ✅ Allow users to edit a reflection after it has already been saved.
- ✅ Allow users to undo the completion status of a reflection step.
- ✅ Remove unnecessary spaces at the beginning and end of a saved reflection using trim().

CUT (item, then why)
- Full Back navigation — I decided not to build a complete AI chat platform this semester because the main purpose of this project is to demonstrate the reflection activity. The Back element is now clearly labeled as "Coming soon" and is not clickable.


### Week 10 — November 22, 2026
**Event Plan**
- **User story:** As a college student, I hope to be able to write and submit my own reflections, thereby recording the active thinking of knowledge points that I have not yet understood, instead of only reading an example answer.

- **The event:** I will use a `submit` event on the Step 5 reflection form. This fits the interaction because the user types their own reflection and then submits it when they are ready.

- **State:** The page will remember the user's Step 5 reflection response in a `userReflection` variable. It starts as an empty string.

- **My function:** The function will answer whether the user has entered a meaningful reflection response. It will take the reflection text as a parameter and return `true` if there is text after removing extra spaces, or `false` if the response is empty.


**What changed:** This week, I changed Step 5 from a card that only showed an example answer into a reflection area where users can write and save their own response. I added a form, a textarea, a submit event, and a new state to remember the user's reflection. I also added an empty-input message so users know they need to write something before saving.

**Why redraw on every event:** When the user submits a reflection, the event handler updates the state and then calls `render()` instead of directly changing the page. This keeps the displayed Step 5 content connected to the current state, so `render()` decides whether the user should see the input form, an error message, or their saved reflection.

**What was hard, and what I tried:** The hardest part for me was understanding how to use a `submit` event with the reflection input in my own project. The assignment introduced `input` and `submit` events, but I still needed to figure out how to connect the Step 5 form, the user's typed response, the new state, and `render()` together. I tested the event in the Console first, then checked that I could read the user's response before saving it to `userReflection`. I also worked through how to handle empty responses and how to display the saved reflection correctly after the page was rendered again.

**What happened when I tried to break it:** I tested the form with a normal response, an empty response, and a response containing only spaces. A normal response was saved and displayed correctly. Empty or space-only responses were not saved and instead showed the message, “Please write a reflection before saving.” I also checked that the Hint interaction and the completed-step progress still worked after submitting the reflection.

**What I learned or changed my mind about:** This week, I better understood how a form submission can become part of the same state-and-render structure I used before. At first, I was not clear about where the user's typed response was stored or how the `submit` event could pass that information into my page. After testing the event object and the textarea value in the Console, I understood that the event gives me access to what the user submitted, then I can save that value in state and let `render()` decide what appears next. I also learned why a separate function like `hasReflection(text)` is useful: it can answer one specific question, such as whether the response is empty, and `render()` can use that result to decide whether to show the input form, an error message, or the saved response.

**Question for Joey:** There are no special issues this week.

**Next week's goal:** Next week, I want to continue refining the visual design and interaction details of the reflection section. One idea is to replace the current completion button with an image-based control. Before a step is completed, the user would see an unfinished icon, and after clicking it, the icon would change to a completed version. I also want to continue adjusting the CSS so the completion state feels more consistent with the rest of the interface.

**AI use:** AI helped me understand how to store the user's response in a new `userReflection` state, how to structure the submit event so it reads from the event object and then calls `render()`, and how to handle empty responses. I also used AI guidance to design the `hasReflection(text)` helper function. This function was not provided directly by the instructor. It was created to adapt the assignment requirement of using a function with a parameter and return value to my reflection-input feature. I reviewed and adjusted the suggested code to fit my existing project structure.

### Week 9 — November 15, 2026
**State Plan**
- **User story:** As a college student, I want to see which reflection steps I have completed so that I can track my progress through the reflection process.

- **State:** The page remembers which reflection steps have been completed. It starts with no steps completed.

- **What changes it?** Clicking the completion button on a reflection step adds that step to the completed steps.

- **What render() draws:** `render()` rebuilds the reflection-step cards using my `reflectionSteps` array.

- **The if inside the loop:** For each reflection step, the `if` checks whether that step has been completed. If it has, the card shows a completed state.

- **What else render() works out:** `render()` calculates how many reflection steps are complete and displays a progress message such as “4 of 5 complete.”


**What changed:** This week, I changed the reflection section so that the page can update based on the current state. I added a `render()` function, a `completedSteps` state, completion buttons for each reflection step, and a progress message that shows how many steps have been completed.

**Patching vs. rendering:** Before this week, my reflection cards were generated from the array, but their content did not change based on a shared completion state. This week, I moved the card-building process into `render()`, so the page now checks the current state each time it draws the reflection steps. This also keeps the completed cards and the progress message consistent with each other.

**What was hard, and what I tried:** The hardest part for me was understanding how the `completedSteps` state, the reflection cards, and the progress message should work together inside `render()`. At first, I was not sure where to calculate the completed count or how to make each card check its own completion state. I reorganized the code so that `render()` clears the old cards, loops through the reflection-step array, checks each step with an `if`, and then updates the progress message after the loop.

**What happened when I tried to break it:** I tested the page by clicking the completion buttons in different orders. The progress message continued to match the number of completed reflection steps, and completed cards stayed in the correct state. I also checked that the Hint could still open and close normally after the page was re-rendered.

**What I learned or changed my mind about:** This week, I started to understand how the data array, state, and `render()` work together instead of thinking of them as separate parts. The array stores the reflection-step content, the state remembers which steps are completed, and `render()` uses both of them to decide what should appear on the page. This made the overall JavaScript structure much clearer to me.

**Question for Joey:** There are no special issues this week.

**Next week's goal:** Next week, I want to improve the visual design of the “Mark Complete” button and the “0 of 5 complete” progress message so they fit the rest of the interface better. I may also try changing the completion interaction into a small checkbox that users can click to mark a step as finished. After that, I want to make the reflection section more interactive by allowing users to type their own responses instead of only viewing example answers.

**AI use:** I used AI to help me understand how to reorganize my existing Assignment 6 loop into a `render()` function and how the click handlers should change state before calling `render()`. I also asked for help connecting my `completedSteps` state to the reflection cards and creating a progress message from that state. I reviewed and adjusted the code based on my own project structure.

### Week 8 — November 7, 2026

**State Plan**
- **User story:** As a college student, I hope that after receiving the answers generated by ai, there will be a reminder for me to stop and check my understanding, so that I can continue to learn from the answers instead of simply using them.

- **What does the page remember?** The page remembers whether the hint is currently open or closed.

- **What does it start at?** It starts with the hint closed, so the reminder is hidden when the page first loads.

- **What changes it?** Clicking the Hint button changes the state between open and closed.

- **What does the user see?** When the hint is open, the user sees the reminder: “AI can help you work faster, but getting an answer is not the same as understanding it.” When the hint is closed, the reminder is hidden.

- **What does the `if/else` decide?** The `if/else` checks whether the hint is open or closed and decides whether the reminder should be shown or hidden.


**What changed:** I added the "Hint" interactive function to the page. When the user clicks the "Hint" button, the prompt box and the text within it will be displayed. When the user clicks the button again, the prompt box will be hidden. I used a `let` variable to store the state and an `if/else` statement to decide whether the hint should be visible.

**What was hard, and what I tried:** One problem I encountered is that I only hid the text but not the prompt box. I hope to hide or show both the text and the prompt box as a whole. At first, I added the `is-hidden` class to the paragraph element inside the prompt box. As a result, only the text disappeared while the prompt box remained visible. I solved this problem by moving the `id` and `is-hidden` classes to the outer `<aside>` element, so that the entire prompt area could be displayed or hidden synchronously.

**What happened when I tried to break it:** I clicked the "Hint" button several times in a row to test this interactive function. The status can accurately switch between "open" and "closed", and the display and hiding of the prompt box are also very normal. There is no situation of content repetition or program error reporting.

**What I learned or changed my mind about:** I have learned that modifying JavaScript variables does not automatically change the displayed content on a web page, the variables merely record the current state. I still need to manipulate HTML elements through the `if/else` logic (such as adding or removing CSS classes) so that users can truly see the change results.

**Question for Joey:** There are no special issues this week.

**Next week's goal:** Next week, I plan to enhance the interactivity of the "Reflection" section, allowing users to input or complete their own responses instead of just viewing sample answers. And try replacing the "Hint" button with a clickable image.

**AI use:** I used AI to assist in understanding the working principle of boolean state variables, learned how `addEventListener()` changes its state when the "Hint" button is clicked, and how to add or remove CSS classes through `if/else` statements to achieve the display or hiding of elements. I also used artificial intelligence to assist in troubleshooting and figured out why only the prompt text disappeared while the entire prompt box remained.

## **Instructions**

### **Step-by-Step: Getting Set Up**


**1\. Click the green "Use this template" button**

This creates a brand new repository under your own GitHub account, pre-loaded with the starting files.

**2\. Name your repository**

Use this naming convention:

`nyu-f26-lastname-firstname`

**3\. Click "Create repository from template"**

GitHub copies the files and takes you to your new repo page.

**4\. Click the green "Code" button → "Create Codespace"**

**5\. Wait about 15 minutes while it boots up**

This is normal. Codespaces is spinning up a virtual computer for you in the cloud, installing dependencies, and opening VS Code in your browser. Grab a sip of water while it loads.

**6\. You're ready**

When the browser tab opens to VS Code, open the `style.css` file in the file explorer on the left. The base styles are already written for you, and each rule has **STEP** comments showing where the grid properties go. That's your starting point — we'll type the grid code together in class, one step at a time.

---

## **GitHub Codespaces — A Brief Guide**

### **What Is It?**

Codespaces is a development environment that runs entirely in your browser. Instead of installing software on your own computer, you get a virtual computer in the cloud — pre-configured and ready to code — that you access through a web browser. Microsoft (which owns GitHub) hosts it.

### **What It Saves Us From**

Normally, getting a development environment set up requires installing and configuring a bunch of tools:

* A code editor (VS Code)  
* A terminal (command line)  
* Git (version control)  
* Node.js, Python, or whatever runtime the project needs  
* Extensions, themes, settings

Each one of these can break in unique ways depending on your operating system, your computer's permissions, or just bad luck. **Codespaces eliminates all of that.** You click one button and you're in a fully working environment. No "it works on my machine" problems.

### **How It Works (High Level)**

1. A project lives in a GitHub repository.  
2. You click the green **Code** button and select **Open with Codespaces**.  
3. GitHub spins up a lightweight virtual machine running Linux, installs the project's dependencies automatically, and opens a browser-based version of VS Code.  
4. You code, save, and commit just like you would on your local machine.  
5. When you're done, you stop the Codespace. Next time you come back, everything is exactly where you left it.

The environment is defined by a file called `devcontainer.json` (or `.devcontainer/`) in the repository. It's like a recipe that tells GitHub "this project needs X, Y, and Z."

### **The Catch: It's Slow to Start (And Why)**

A cold start takes **1–3 minutes**. Here's why:

* **A new virtual machine has to boot.** Codespaces isn't "running" until you open it. There's no always-on computer — one is created for you on demand. That means spinning up an OS from scratch.  
* **Your dependencies install.** If the project requires packages or libraries, Codespaces runs the install process when it starts. This is the same `npm install` or `pip install` you'd run locally — it just happens automatically.  
* **Extensions and settings sync.** VS Code loads your extensions, themes, and preferences from your GitHub account.

**Once it's running, it's fast.** The delay is only on the first launch of the day (or after you've manually stopped the Codespace). If you keep it open between sessions, there's no wait.

### **Tips**

* **Don't close your Codespace mid-session.** Just leave the tab open. If you close it, stop the Codespace from the GitHub dashboard so it doesn't eat into your monthly usage hours.  
* **Your work is saved automatically.** Even if the Codespace stops, the files are stored on GitHub. You won't lose anything.  
* **You get a fixed number of free hours per month** through the GitHub Student Developer Pack. A cold start uses some of those hours just booting up, so it's worth keeping one Codespace alive while you're actively working.  
* **If you need to work offline,** you can always install VS Code and Git locally instead but it does take some set up — Codespaces is a convenience, not a requirement.

## ------------------------------------------------------------------------------

## **Weekly Update - Oct. 24**

### **What I changed this week**

This week, I converted the project from static HTML to dynamically generating content using JavaScript. Previously, the reflection steps were directly written in HTML as an independent "article" element. I replaced these repeated blocks with a HTML container and moved the content of the reflection steps into a JavaScript array.

### **What type of data I am displaying**

The dynamic data in my project represents the reflection steps (5 Items = 5 Steps) in my AI learning tool. Each item in the array contains information such as:
* **Step title**
* **Reflection question**
* **Example user answer**

### **How the JavaScript creates the HTML**
I integrated all the reflection steps into a JavaScript array instead of writing them one by one in HTML. Next, I used “document.getElementById()” to find the area on the page where I wanted to display these steps.

Then, I used the "forEach()" method, the program will go through these reflection steps one by one. For each step, JavaScript creates the corresponding HTML element, fills in the question and answer text, and places all the content in the container. This makes the page easier to update because I can modify or add reflection steps in the array without rewriting the same HTML structure.

### **Any challenges I encountered**
1. One challenge I encountered was that initially, the dynamically generated reflection steps were not displayed on the page. After trying, I found that `<script src="script.js"></script>` cannot be placed in the `<head></head>` section. At that time, JavaScript started to execute before the browser had finished reading `<div id="steps-container">`, resulting in "document.getElementById("steps-container")" being unable to find the container. I solved this problem by moving the `<script>` tag to the bottom of the `<body></body>` to ensure that the HTML was loaded before the JavaScript was executed.

2. Furthermore, in HTML, I previously had doubts about the differences between the outer `<section>` and the inner container `<div>`. Later, I learned that `<section>` represents the entire reflection area, while the inner `<div id="steps-container">` is the specific element pointed to by JavaScript when inserting generated content.

3. Another difficulty lies in the fact that I was once unsure whether it was necessary to add the class name "Class" to the elements dynamically generated by JavaScript before adding styles to them. I understand that this is not always necessary. For example, I can use a selector like `#steps-container article` in CSS to uniformly set the style of all dynamically created `<article>` elements.

### **Next Week**
Next week, in accordance with the corresponding assignment requirements, I plan to optimize the layout and interaction of the "Reflection Steps" to make the page effect closer to my high-fidelity prototype image. And in the "head" section, it is not arranged vertically but horizontally. Meanwhile, I will explore how to build a responsive presentation for mobile devices.

### **Mockup**
**My latest Figma/mockup link:**
[Yichen's Project](https://www.figma.com/design/SNMPC9HrIMjS0UH0I9JDuw/Yichen-Xiang_LandingPage?node-id=0-1&t=PwpFvl7QvtSgscJT-1)


## ------------------------------------------------------------------------------
### **Structure Audit — [Oct. 26]**

**Fixed today:**
- I checked the page against the mockup, verifying the HTML structure, block order, title, font, color and JavaScript. During the audit process, I did not find any missing sections or major problems during the audit.

- The semantic elements should be placed on the outside. For instance, I placed the `<header>` and `<footer>` sections within the `<body>` and did not wrap them with `<section>`.

- I updated my CSS colors to use variables in `:root` instead of repeating hex values throughout the stylesheet. For example, I stored `#A587E9` as `--primary` and now use `var(--primary)` wherever that purple is needed. This makes the colors easier to update and keeps the stylesheet more consistent.

- I also reviewed my spacing and changed values that did not follow my 8px spacing scale. For example, I changed `12px` padding to `16px`.

**Still missing:**
- No major structural issues found during this audit.

**One thing I learned**
- I learned that CSS variables make it easier to manage repeated colors. Instead of changing the same hex value in several places, I can change the value once in `:root`, and every element using that variable updates automatically.

## ------------------------------------------------------------------------------
## **Weekly Update - Nov. 1 - Layout with CSS Grid**

### **What I changed this week**
This week, I focused on making the webpage layout closer to my Figma desktop mockup by using CSS Grid, Flexbox, and a responsive breakpoint.

I added Grid to the overall page structure and used a three-column grid for the reflection-step cards on desktop. I kept the reminder, previous chat, CTA, and footer mostly in normal flow because they are single-column sections.

I used Flexbox in the header to arrange the Back link, title, and Hint button in one horizontal row. I also used Flexbox to center the “Complete My Check” button.

I added a media query so the reflection-step cards stack into one column on smaller screens and display in multiple columns on desktop. I also adjusted the page width, spacing, card alignment, border radius, and margins so the webpage looks closer to my original Figma mockup.

### **Any challenges I encountered**
One challenge was deciding when to use Grid and when to use Flexbox. I learned that Grid works better for the reflection-step cards because they need rows and columns, while Flexbox works better for elements that are arranged along one direction, such as the header and CTA.

I also learned how responsive layout changes can be controlled with a media query so the same page works at both mobile and desktop widths.

### **Next Week**
Next, I want to continue refining the responsive layout and improve smaller visual details so the webpage matches the Figma mockup more closely.