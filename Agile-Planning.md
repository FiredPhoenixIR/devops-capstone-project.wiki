<html><body>
<!--StartFragment-->
    <div id="layout">
    <div id="test-editormd" class="editormd editormd-vertical editormd-theme-dark editormd-fullscreen" style="width: 1138px; height: 513px;">
        
    

<div class="editormd-preview editormd-preview-theme-light" style="background: rgb(255, 255, 255); top: 0px; width: 1138px; height: 513px;"><div class="md-header" style="z-index:1;"><div class="toolbar"></div></div></div></div></div>
        <div class="md-header" style="z-index:1;"><nav class="instruction-progress-bar" aria-label="pagination">             <div class="instruction-progress-fill"></div>             <ul class="pagination"></ul>         </nav></div><div class="table-of-contents"></div><div class="sticky-header" style="z-index:1;"></div><div class="markdown-body editormd-preview-container editormd-preview-active" previewcontainer="true"><img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-CD0285EN-SkillsNetwork/images/IDSN-logo.png" width="200">

<h1>Agile Planning</h1><p><strong>Estimated time needed:</strong> 60 minutes</p>
<p>Welcome to the hands-on Agile Planning lab. In this lab, you will 
build a sprint plan, or Sprint 0, in preparation for the first sprint 
for your customer accounts microservice development project. The plan is
 to create an account service to read, update, and delete accounts. The 
accounts service database will contain basic information about customer 
names and addresses.</p>
<blockquote>
<p>Note: For this lab, you will be working in GitHub and Zenhub. You will not be using the lab environment.</p>
</blockquote>
<h2>Objectives</h2><p>In this lab, you will:</p>
<ul>
<li>Create a GitHub repository</li><li>Add a GitHub repository to a Zenhub kanban board</li><li>Develop a user story template</li><li>Add user stories to a kanban board</li><li>Sort user stories to prepare for backlog refinement</li><li>Refine a product backlog to make it sprint ready</li><li>Build a sprint plan</li></ul>
<h3>Note on Screenshots</h3><p>Throughout this lab, you will be prompted
 to take screenshots and save them on your device. You will need these 
screenshots either to answer graded quiz questions or to upload and 
submit for peer review at the end of this course. Your screenshot must 
have either the .jpg or .png extension.</p>
<p>To take screenshots, you can use various free screen-capture tools 
or, depending on your operating system, the following shortcut keys:</p>
<ul>
<li><p><strong>Mac:</strong> You can use <code>Shift + Command + 3</code> (⇧ + ⌘ + 3) on your keyboard to capture your entire screen, or <code>Shift + Command + 4</code> (⇧ + ⌘ + 4) to capture a window or area. They will be saved as a file on your desktop.</p>
</li><li><p><strong>Windows:</strong> You can capture your active window by pressing <code>Alt + Print Screen</code>
 on your keyboard. This command copies an image of your active window to
 the clipboard. Next, open an image editor, paste the image from your 
clipboard to the image editor, and save the image.</p>
</li></ul>
<h2>Project Overview</h2><p>You have been asked by the customer account 
manager at your company to develop an account microservice to keep track
 of the customers on your e-commerce website. Since it is a 
microservice, it is expected to have a well-formed REST API that other 
microservices can call. This service initially needs to create, read, 
update, delete, and list customers.</p>
<p>You have also been told that someone else has started on this task. 
They have already developed the database model and a Python Flask-based 
REST API with an endpoint to create a customer account. You just need to
 plan to add the REST APIs to read, update, delete, and list accounts. 
Since you will be working in an online lab environment, you will need to
 plan your work to get that environment ready for development.</p>
<hr>
<h2>Exercise 1: Create a GitHub Repository</h2><p>In this exercise, you 
will create a GitHub repository using a starter template that will be 
provided for you. You will need your own GitHub repository to be able to
 push modifications that you make back to GitHub and save them.</p>
<blockquote>
<p>Note: It is important to understand that the lab environment that you
 will be developing is ephemeral. It is short-lived and may be deleted 
at any time. For this reason, all of your work must be saved in GitHub 
so that it can be easily restored.</p>
</blockquote>
<p>You will also connect your GitHub repository to your Zenhub account and, optionally, install the Zenhub plugin in your browser.</p>
<h3>Steps to Complete</h3><ol>
<li><p>Create a new GitHub repository for your project, called <code>devops-capstone-project</code>, from the template provided by the URL below:</p>
<ul>
<li><p>Click this URL to open the starter code project: <a href="https://github.com/ibm-developer-skills-network/aolwx-devops-capstone-template" target="_blank" rel="noopener noreferrer">https://github.com/ibm-developer-skills-network/aolwx-devops-capstone-template</a></p>
</li><li><p>Use the green <code>[Use this template]</code> button to clone this repository to your own private GitHub account. (Do not use Fork; use the Template button.)</p>
</li><li><p>Give your repository the name <code>devops-capstone-project</code>. This is the name that graders will be looking for to grade your work.</p>
</li><li><p>Ensure you select the <strong>Public</strong> option for your repository and then create it.</p>
</li></ul>
</li><li><p>Connect your Zenhub account with your GitHub account if it is not already connected.</p>
</li><li><p>In Zenhub, create a kanban board workspace for your new repository. Call the workspace <code>capstone-project</code> and make sure that your repository is added to your workspace.</p>
</li><li><p>(Optional) Install the <a href="https://www.zenhub.com/extension?utm_medium=Exinfluencer&amp;utm_source=Exinfluencer&amp;utm_content=000026UJ&amp;utm_term=10006555&amp;utm_id=NA-SkillsNetwork-Channel-SkillsNetworkCoursesIBMCD0285ENSkillsNetwork734-2023-01-01" target="_blank" rel="noopener noreferrer">Zenhub browser extension</a>
 to the Chrome or Firefox browser. This extension will add a Zenhub tab 
so that you do not have to go to zenhub.com to view your kanban board 
while you are using GitHub.</p>
</li></ol>
<h3>Evidence</h3><ol>
<li><p>Take a screenshot of the repository and save the screenshot as <code>planning-repository-done.jpg</code> (or <code>planning-repository-done.png</code>).</p>
</li><li><p>Copy and save the URL for the repository that you just created.</p>
</li></ol>
<hr>
<h2>Exercise 2: Create a User Story Template</h2><p>In this exercise, 
you will create a user story template in GitHub that will help you write
 well-formatted user stories for your ZenHub kanban board.</p>
<h3>Steps to Complete</h3><ol>
<li>Create an issue template in GitHub for your project's GitHub 
repository. Ensure the template includes the components listed below. 
You may want to copy, paste, then edit this text because it also 
contains the correct markdown syntax you will need for the template.</li></ol>
<pre class="prettyprint linenums prettyprinted" style=""><ol class="formatted-line-numbers"><li>1</li><li>2</li><li>3</li><li>4</li><li>5</li><li>6</li><li>7</li><li>8</li><li>9</li><li>10</li><li>11</li><li>12</li></ol><ol class="linenums"><li class="L0"><code class="language-text"><span class="pun">**</span><span class="typ">As</span><span class="pln"> a</span><span class="pun">**</span><span class="pln"> </span><span class="pun">[</span><span class="pln">role</span><span class="pun">]</span><span class="pln">  </span></code></li><li class="L1"><code class="language-text"><span class="pun">**</span><span class="pln">I need</span><span class="pun">**</span><span class="pln"> </span><span class="pun">[</span><span class="kwd">function</span><span class="pun">]</span><span class="pln">  </span></code></li><li class="L2"><code class="language-text"><span class="pun">**</span><span class="typ">So</span><span class="pln"> that</span><span class="pun">**</span><span class="pln"> </span><span class="pun">[</span><span class="pln">benefit</span><span class="pun">]</span><span class="pln">  </span></code></li><li class="L3"><code class="language-text"><span class="pln">      </span></code></li><li class="L4"><code class="language-text"><span class="com">### Details and Assumptions</span></code></li><li class="L5"><code class="language-text"><span class="pln">    </span><span class="pun">*</span><span class="pln"> </span><span class="pun">[</span><span class="pln">document what you know</span><span class="pun">]</span><span class="pln">      </span></code></li><li class="L6"><code class="language-text"></code></li><li class="L7"><code class="language-text"><span class="com">### Acceptance Criteria     </span></code></li><li class="L8"><code class="language-text"><span class="pln">    gherkin </span></code></li><li class="L9"><code class="language-text"><span class="pln">    </span><span class="typ">Given</span><span class="pln"> </span><span class="pun">[</span><span class="pln">some context</span><span class="pun">]</span></code></li><li class="L0"><code class="language-text"><span class="pln">    </span><span class="typ">When</span><span class="pln"> </span><span class="pun">[</span><span class="pln">certain action </span><span class="kwd">is</span><span class="pln"> taken</span><span class="pun">]</span></code></li><li class="L1"><code class="language-text"><span class="pln">    </span><span class="typ">Then</span><span class="pln"> </span><span class="pun">[</span><span class="pln">the outcome of action </span><span class="kwd">is</span><span class="pln"> observed</span><span class="pun">]</span></code></li></ol></pre></div><div id="layout"><div id="test-editormd" class="editormd editormd-vertical editormd-theme-dark editormd-fullscreen" style="width: 1138px; height: 513px;"><div class="editormd-preview editormd-preview-theme-light" style="background: rgb(255, 255, 255); top: 0px; width: 1138px; height: 513px;"><div class="markdown-body editormd-preview-container editormd-preview-active" previewcontainer="true"><ol start="2">
<li>Ensure that you have a new folder in your repository called <code>.github/ISSUE_TEMPLATES</code>. This folder will contain your new user story template.</li></ol>
<h3>Evidence</h3><ol>
<li>Take a screenshot of the repository template and save the screenshot as <code>planning-storytemplate-done.jpg</code> (or <code>planning-storytemplate-done.png</code>).</li></ol>
<hr>
<h2>Exercise 3: Assemble Your Product Backlog</h2><p>In this exercise, 
you will create user stories based on the customer accounts microservice
 for the e-commerce Capstone Project. The accounts service will have 
basic customer information like names and addresses.</p>
<ol>
<li><p>Create seven user stories in your Zenhub kanban board, one for each of the following steps of your project:</p>
<ul>
<li>Set up the development environment</li><li>Read an account from the service</li><li>Update an account in the service</li><li>Delete an account from the service</li><li>List all accounts in the service</li><li>Containerize your microservice using Docker</li><li>Deploy your Docker image to Kubernetes</li></ul>
</li><li><p>Ensure that all your stories are listed in the <strong>New Issues</strong> pipeline.</p>
</li><li><p>Take a screenshot of your kanban board and save the screenshot as <code>planning-userstories-done.jpg</code> (or <code>planning-userstories-done.png</code>).</p>
</li></ol>
<hr>
<h2>Exercise 4: Triage New Issues</h2><p>In this exercise, you will begin to conduct <strong>Backlog Refinement</strong> by inspecting the issues in the <code>New Issues</code> pipeline and moving them to the <code>Product Backlog</code> or <code>Icebox</code>
 depending on when you plan to work on them. Containerizing with Docker 
and deploying to Kubernetes is something you will do a few sprints from 
now, so it is not immediately important.</p>
<h3>Steps to Complete</h3><ol>
<li><p>Determine which user stories you will work on immediately and move them from the <code>New Issues</code> pipeline to the <code>Product Backlog</code> pipeline.</p>
</li><li><p>Move the remaining stories from <code>New Issues</code> into the <code>Ice box</code> as you will work on them later.</p>
</li></ol>
<details open="">
    <summary>Click here for a hint.</summary>
Five stories will be implemented now, and two will be implemented later.
</details>

<h3>Evidence</h3><ol>
<li>Take a screenshot of your kanban board and save the screenshot as <code>planning-productbacklog-done.jpg</code> (or <code>planning-productbacklog-done.png</code>).</li></ol>
<hr>
<h2>Exercise 5: Refine Your Product Backlog</h2><p>In this exercise, you
 will follow the steps of conducting a backlog refinement meeting. You 
will be the product owner, getting the product backlog ready for your 
next sprint planning meeting. The goal of this preparation is to make 
all your stories sprint ready.</p>
<h3>Steps to Complete</h3><ol>
<li><p>Make sure that all the stories in the <code>Product Backlog</code> have sufficient details to be considered “sprint ready.” Pay special attention to the <strong>Acceptance Criteria</strong> to be sure that you have defined the definition of “done.”</p>
</li><li><p>In GitHub, create a label called <code>technical debt</code> with a <code>yellow</code> color code and add it to your repository.</p>
</li><li><p>Assign labels to your stories. Remember that anything that brings value to the customer is an <code>enhancement</code>, and <code>technical debt</code> can be things that developers need but provide no visible customer value.</p>
</li><li><p>Rank the stories in the <code>Product Backlog</code> from 
highest to lowest priority by dragging them higher or lower in the 
pipeline column, respectively. Think about the order in which you should
 implement them.</p>
</li></ol>
<details open="">
    <summary>Click here for a hint.</summary>
At least one story should be labeled "technical debt."
</details>

<h3>Evidence</h3><ol>
<li>Take a screenshot of your kanban board and save the screenshot as <code>planning-labels-done.jpg</code> (or <code>planning-labels-done.png</code>).</li></ol>
<hr>
<h2>Exercise 6: Build Your First Sprint from Your Product Backlog</h2><p>In
 this exercise, you will populate your first Sprint Backlog from your 
Product Backlog. Typically, you create a sprint plan with your entire 
team during the sprint planning meeting. But since you are completing 
this project by yourself, you will have to simulate that meeting.</p>
<h3>Steps to Complete</h3><ol>
<li><p>Set up sprints in Zenhub and make the sprints one week in duration.</p>
</li><li><p>Rename the three sprints that Zenhub creates as: <strong>Sprint 1</strong>, <strong>Sprint 2</strong>, and <strong>Sprint 3</strong>, respectively. This will make it easier for you to track and others to grade.</p>
</li><li><p>Open the first story from the top of the <code>Product Backlog</code> and assign estimated story points to it. For now, use the scale <strong>3, 5, 8, 13 = S, M, L, XL</strong>.</p>
</li><li><p>Assign the current story to <strong>Sprint 1</strong>.</p>
</li><li><p>Close the current story and move it from the <code>Product Backlog</code> to the <code>Sprint Backlog</code>, being careful to preserve its ranked order. For example, the story at the top of the <code>Product Backlog</code> would remain the top story in the <code>Sprint Backlog</code>.</p>
</li><li><p>Repeat steps 3 through 5 for the remaining four stories in the <code>Product Backlog</code>, preserving their ranked order.</p>
</li></ol>
<details open="">
    <summary>Click here for a checklist.</summary>
Ensure each of these stories is "sprint ready" by checking the following:

<ul>
<li>Each story has a label</li><li>Each story has an estimate</li><li>Each story is assigned to Sprint 1</li></ul></details>
<h3>Evidence</h3><ol>
<li>Take a screenshot of your kanban board and save the screenshot as <code>planning-kanban-done.jpg</code> (or <code>planning-kanban-done.png</code>).</li></ol>
<h2>Conclusion</h2><p>Congratulations! You have created your first 
sprint plan for this Capstone project. You are now ready to start 
implementing your account microservice.</p>
<h2>Next Steps</h2><p>Your next step is to start Module 2: Develop a RESTful Service Using .</p>
<h2>Author(s)</h2><p>Tapas Mandal<br><a href="https://www.linkedin.com/in/johnrofrano?utm_medium=Exinfluencer&amp;utm_source=Exinfluencer&amp;utm_content=000026UJ&amp;utm_term=10006555&amp;utm_id=NA-SkillsNetwork-Channel-SkillsNetworkCoursesIBMCD0285ENSkillsNetwork734-2023-01-01" target="_blank" rel="noopener noreferrer">John J. Rofrano</a></p>
<h3>Other Contributor(s)</h3><h2>Change Log</h2>

Date | Version | Changed by | Change Description
-- | -- | -- | --
2022-10-03 | 0.1 | Tapas Mandal | Initial version created
2022-10-05 | 0.2 | John Rofrano | Added more details and reformatted
2022-10-11 | 0.3 | Amy Norton | ID Review
2022-10-12 | 0.4 | Beth Larsen | QA review
2022-10-14 | 0.5 | John Rofrano | Updated screenshot image names
2023-03-16 | 0.6 | Lavanya Rajalingam | Updated SN Logo


</div></div>

</div>
</div>




















<!--EndFragment-->
</body>
</html>Agile Planning

Estimated time needed: 60 minutes

Welcome to the hands-on Agile Planning lab. In this lab, you will build a sprint plan, or Sprint 0, in preparation for the first sprint for your customer accounts microservice development project. The plan is to create an account service to read, update, and delete accounts. The accounts service database will contain basic information about customer names and addresses.

    Note: For this lab, you will be working in GitHub and Zenhub. You will not be using the lab environment.

Objectives

In this lab, you will:

    Create a GitHub repository
    Add a GitHub repository to a Zenhub kanban board
    Develop a user story template
    Add user stories to a kanban board
    Sort user stories to prepare for backlog refinement
    Refine a product backlog to make it sprint ready
    Build a sprint plan

Note on Screenshots

Throughout this lab, you will be prompted to take screenshots and save them on your device. You will need these screenshots either to answer graded quiz questions or to upload and submit for peer review at the end of this course. Your screenshot must have either the .jpg or .png extension.

To take screenshots, you can use various free screen-capture tools or, depending on your operating system, the following shortcut keys:

    Mac: You can use Shift + Command + 3 (⇧ + ⌘ + 3) on your keyboard to capture your entire screen, or Shift + Command + 4 (⇧ + ⌘ + 4) to capture a window or area. They will be saved as a file on your desktop.

    Windows: You can capture your active window by pressing Alt + Print Screen on your keyboard. This command copies an image of your active window to the clipboard. Next, open an image editor, paste the image from your clipboard to the image editor, and save the image.

Project Overview

You have been asked by the customer account manager at your company to develop an account microservice to keep track of the customers on your e-commerce website. Since it is a microservice, it is expected to have a well-formed REST API that other microservices can call. This service initially needs to create, read, update, delete, and list customers.

You have also been told that someone else has started on this task. They have already developed the database model and a Python Flask-based REST API with an endpoint to create a customer account. You just need to plan to add the REST APIs to read, update, delete, and list accounts. Since you will be working in an online lab environment, you will need to plan your work to get that environment ready for development.
Exercise 1: Create a GitHub Repository

In this exercise, you will create a GitHub repository using a starter template that will be provided for you. You will need your own GitHub repository to be able to push modifications that you make back to GitHub and save them.

    Note: It is important to understand that the lab environment that you will be developing is ephemeral. It is short-lived and may be deleted at any time. For this reason, all of your work must be saved in GitHub so that it can be easily restored.

You will also connect your GitHub repository to your Zenhub account and, optionally, install the Zenhub plugin in your browser.
Steps to Complete

    Create a new GitHub repository for your project, called devops-capstone-project, from the template provided by the URL below:

        Click this URL to open the starter code project: https://github.com/ibm-developer-skills-network/aolwx-devops-capstone-template

        Use the green [Use this template] button to clone this repository to your own private GitHub account. (Do not use Fork; use the Template button.)

        Give your repository the name devops-capstone-project. This is the name that graders will be looking for to grade your work.

        Ensure you select the Public option for your repository and then create it.

    Connect your Zenhub account with your GitHub account if it is not already connected.

    In Zenhub, create a kanban board workspace for your new repository. Call the workspace capstone-project and make sure that your repository is added to your workspace.

    (Optional) Install the [Zenhub browser extension](https://www.zenhub.com/extension?utm_medium=Exinfluencer&utm_source=Exinfluencer&utm_content=000026UJ&utm_term=10006555&utm_id=NA-SkillsNetwork-Channel-SkillsNetworkCoursesIBMCD0285ENSkillsNetwork734-2023-01-01) to the Chrome or Firefox browser. This extension will add a Zenhub tab so that you do not have to go to zenhub.com to view your kanban board while you are using GitHub.

Evidence

    Take a screenshot of the repository and save the screenshot as planning-repository-done.jpg (or planning-repository-done.png).

    Copy and save the URL for the repository that you just created.

Exercise 2: Create a User Story Template

In this exercise, you will create a user story template in GitHub that will help you write well-formatted user stories for your ZenHub kanban board.
Steps to Complete

    Create an issue template in GitHub for your project's GitHub repository. Ensure the template includes the components listed below. You may want to copy, paste, then edit this text because it also contains the correct markdown syntax you will need for the template.

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    11
    12

    **As a** [role]  
    **I need** [function]  
    **So that** [benefit]  
          
    ### Details and Assumptions
        * [document what you know]      
    ### Acceptance Criteria     
        gherkin 
        Given [some context]
        When [certain action is taken]
        Then [the outcome of action is observed]

    Ensure that you have a new folder in your repository called .github/ISSUE_TEMPLATES. This folder will contain your new user story template.

Evidence

    Take a screenshot of the repository template and save the screenshot as planning-storytemplate-done.jpg (or planning-storytemplate-done.png).

Exercise 3: Assemble Your Product Backlog

In this exercise, you will create user stories based on the customer accounts microservice for the e-commerce Capstone Project. The accounts service will have basic customer information like names and addresses.

    Create seven user stories in your Zenhub kanban board, one for each of the following steps of your project:
        Set up the development environment
        Read an account from the service
        Update an account in the service
        Delete an account from the service
        List all accounts in the service
        Containerize your microservice using Docker
        Deploy your Docker image to Kubernetes

    Ensure that all your stories are listed in the New Issues pipeline.

    Take a screenshot of your kanban board and save the screenshot as planning-userstories-done.jpg (or planning-userstories-done.png).

Exercise 4: Triage New Issues

In this exercise, you will begin to conduct Backlog Refinement by inspecting the issues in the New Issues pipeline and moving them to the Product Backlog or Icebox depending on when you plan to work on them. Containerizing with Docker and deploying to Kubernetes is something you will do a few sprints from now, so it is not immediately important.
Steps to Complete

    Determine which user stories you will work on immediately and move them from the New Issues pipeline to the Product Backlog pipeline.

    Move the remaining stories from New Issues into the Ice box as you will work on them later.

Click here for a hint.
Five stories will be implemented now, and two will be implemented later.
Evidence

    Take a screenshot of your kanban board and save the screenshot as planning-productbacklog-done.jpg (or planning-productbacklog-done.png).

Exercise 5: Refine Your Product Backlog

In this exercise, you will follow the steps of conducting a backlog refinement meeting. You will be the product owner, getting the product backlog ready for your next sprint planning meeting. The goal of this preparation is to make all your stories sprint ready.
Steps to Complete

    Make sure that all the stories in the Product Backlog have sufficient details to be considered “sprint ready.” Pay special attention to the Acceptance Criteria to be sure that you have defined the definition of “done.”

    In GitHub, create a label called technical debt with a yellow color code and add it to your repository.

    Assign labels to your stories. Remember that anything that brings value to the customer is an enhancement, and technical debt can be things that developers need but provide no visible customer value.

    Rank the stories in the Product Backlog from highest to lowest priority by dragging them higher or lower in the pipeline column, respectively. Think about the order in which you should implement them.

Click here for a hint.
At least one story should be labeled "technical debt."
Evidence

    Take a screenshot of your kanban board and save the screenshot as planning-labels-done.jpg (or planning-labels-done.png).

Exercise 6: Build Your First Sprint from Your Product Backlog

In this exercise, you will populate your first Sprint Backlog from your Product Backlog. Typically, you create a sprint plan with your entire team during the sprint planning meeting. But since you are completing this project by yourself, you will have to simulate that meeting.
Steps to Complete

    Set up sprints in Zenhub and make the sprints one week in duration.

    Rename the three sprints that Zenhub creates as: Sprint 1, Sprint 2, and Sprint 3, respectively. This will make it easier for you to track and others to grade.

    Open the first story from the top of the Product Backlog and assign estimated story points to it. For now, use the scale 3, 5, 8, 13 = S, M, L, XL.

    Assign the current story to Sprint 1.

    Close the current story and move it from the Product Backlog to the Sprint Backlog, being careful to preserve its ranked order. For example, the story at the top of the Product Backlog would remain the top story in the Sprint Backlog.

    Repeat steps 3 through 5 for the remaining four stories in the Product Backlog, preserving their ranked order.

Click here for a checklist.
Ensure each of these stories is "sprint ready" by checking the following:

    Each story has a label
    Each story has an estimate
    Each story is assigned to Sprint 1

Evidence

    Take a screenshot of your kanban board and save the screenshot as planning-kanban-done.jpg (or planning-kanban-done.png).
