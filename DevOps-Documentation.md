This is our GitHub repository: https://github.com/remuechat/catering-app


Feel free to use this guide to get acquainted with our project!


AUTHOR | Rav @ February 10, 2026
***

## PART 1. How to set up the Visual Studio workspace
In order to start coding, you have to access the project in Visual Studio. If you already have the copy of the git repository in Visual Studio, then just [PULL] the code from the Visual Studio instead. Skip Parts 1.0 and Parts 1.1 if you've done this already. 
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/6461129e-3e6c-44ad-8fa8-d4b2c8ad1f97" />


### PART 1.0
To do that, open our GitHub repository and click the button indicated "<> CODE" then click the "Open in Visual Studio" dropbox button. This will automatically copy the repository to your Visual Studio application without further setup. 


### PART 1.1
IF you encounter errors while setting up using PART 1.0, then you copy the "HTTPs URL" from "<> Code" instead. 
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/d5feafec-cd8a-4b54-8bf2-234a4f5c01f4" />

After doing so, open your Visual Studio app and click "Clone a Repository". This will grab the code from GitHub and fetch the repository manually to your machine. A successful setup should look like this:
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/798c042d-dad1-46cf-b9f2-7b185050fd0c" />

If it throws error that you haven't signed up on GitHub yet, then create an account on GitHub. Then, download "Git for Windows" on your machine. After that, download "GitHub for Windows" then sign up to your GitHub and Visual Studio accounts. You can then go back to copying the URL from GitHub and pasting it on Visual Studio by now. (you need both Git and Github)
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/4fc268e1-3c23-485e-87ee-9139fef24380" />

GitHub is an industry standard in Software Engineering, so having documented experience in using that software tool can help in boosting your CV further. Make sure to learn the fundamentals of Git (in general), GitHub and Visual Studio's Git functions later on to maximize your efficiency later on.

## PART 2. How to contribute your code from Visual Studio to GitHub and vice versa
A successfully initialized project should look like this:
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/ad1b2d0f-c4bf-4e39-ba29-a4b3f197ca94" />

You will be working on the **IMS.Application** part of our repository. Currently, your goal is to design the application using Material UI for Window Forms, using the UI/UX design you've made from your Figma design. If you aren't sure how to develop with it, you can check out guides for developing for **Window Forms App**. Likewise, search up guides on how to use UI frameworks on WFA like Material UI, to make your applications resembling those of your Figma design. Feel free to modify and deviate to how you like it, what matters is that you have a rough draft of the entire applications for now. Experiment with WFA to see what it can do for you and how you can work with it. 
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/374f438a-16d6-463a-bb74-299b5b7f15a5" />

Now let's say you've made some changes to the codebase. It's now time to push your code to GitHub. Pushing your code in GitHub means that the code you've written in your own machine will be uploaded to GitHub. First, click Git > Commit above.
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/ade659cc-3401-46cc-b188-cfcdcdbe83f4" />
<img width="1344" height="767" alt="image" src="https://github.com/user-attachments/assets/07da2f8e-c20e-4333-852c-15d448fe5bc6" />

Make sure to choose feat/frontend, which an either appear either in LOCAL or REMOTE tab.  
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/d357981d-7187-4ec6-bbfb-d97c3e27c068" />

After that, COMMIT your own code changes. To do that, write your own message in the textbox. This will serve as a brief description to the changes you've made in our codebase. It's mandatory and required to create a commit message before you can issue a push request so make sure to fill it up. Our convention is to use (feat) if you've made Feature progress, (chore) for refactoring, (fix) for bugs fix updates, and others you've like to make. Here is an example of when I made a feature to add admin login and signup pages on our codebase:
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/b1f8c353-f17a-4e27-9bfe-e4ba74347308" />
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/90ba26c5-e8dd-4b74-a016-430d12c386da" />

After committing, you should see that there's an update to your commit stacks in Visual Studio. If that's the case, you've succeeded in committing your code. Likewise, to complete the pushing process, click the Push button.
<img width="1360" height="754" alt="image" src="https://github.com/user-attachments/assets/ccb11c06-0d29-42e9-930a-f54ef1e216a5" />
<img width="1362" height="766" alt="image" src="https://github.com/user-attachments/assets/a69fa652-15d3-4897-a279-57ef3f3e5ba7" />

This will now upload the code straight to GitHub. To see if you've made progress, you can see it in GitHub by choosing the correct branch. 
<img width="1361" height="705" alt="image" src="https://github.com/user-attachments/assets/fe1916b5-f3ce-4bd2-990a-7621fba53bf1" />

NOTE THAT it will only update your OWN branch but not ALL branches. Make sure to ONLY WORK ON YOUR OWN PROVIDED BRANCH and do NOT touch the Master unless you issue a PULL REQUEST. A pull request on GitHub finalizes your code and pushes it into the Master branch. This pulling process can now be seen as per available in YouTube tutorials. 
<img width="1351" height="702" alt="image" src="https://github.com/user-attachments/assets/18992eee-6bdf-489b-a0ff-5a4e34be0153" />

IF a code change occurred in MASTER, then that's a situation where you have to Sync or Pull up the database. Basically, with these two commands, instead of you PUSHING code into the codebase, you are now GRABBING code from the codebase into your machine via Visual Studio. It's quite simple, just click either PULL or SYNC at the Git bar at the top. The difference between PULL and SYNC is that pull just grabs code from the codebase while SYNC pulls from codebase and merges your own code from the pulled code THEN pushes the accumulated code into GitHub. In other terms, it synchronizes yours and the codebases' code together so that it's similar is a simple manner. You can also fetch if you like.
<img width="1362" height="765" alt="image" src="https://github.com/user-attachments/assets/7d1ebf57-51f8-402c-a0af-e78ea65a8fd2" />

Pushing and pulling your code is essential to our software developer process. That's because in turn, we can fetch that code you've wrote so that we can make our own updates with the code you've wrote. Again in turn, you will be fetching our code and you'll be pushing your own improvements on that. This is a incremental cycle that increases the velocity of our development through an AGILE process!

We'll issue more in depth updates to these so that it's documented. But in general, you'll be working with DTOs, ViewModels, Authorization and such later on, which will transform the codebase into a reactive one. 

## PART 3. How to revert changes you've made in Visual Studio to a previous commit
AUTHOR | Rav @ February 11, 2026


It's quite common that we make changes in our codebase that we don't actually want to keep. That can be a app-breaking bug, a wrong implementation of solution, or the implementation is messy and you'd like to start again. If that's the case, use this guide to revert your code to a previous commit state. First, open up your Visual Studio and click "Git > Commit or Stash". 

<img width="769" height="455" alt="image" src="https://github.com/user-attachments/assets/a766a824-4953-4f6d-9c3d-76dea63c4b04" />

After clicking that, you should be able to see Git changes page on the right.

<img width="808" height="763" alt="image" src="https://github.com/user-attachments/assets/268f947d-c1ba-4b68-b525-59ab772fc695" />

Click "View all commits" on the sidebar. 

<img width="529" height="755" alt="image" src="https://github.com/user-attachments/assets/3086e2c0-ee54-49c5-87d0-adabe26adf6e" />

You should now see the commit history (as seen below). Click the branch you'd like to revert back to. If you have unsaved changes in your current codebase and you'd like to keep it, then make sure to "Stash" the commit. Visual Studio will prompt you to do so. You can also choose to destroy your unsaved changes, or even bring it to another branch. Like we mentioned earlier, remotes mean it's fetching from GitHub. If you want to fetch from there, then make sure to click that as opposed to your local branches. 

<img width="885" height="637" alt="image" src="https://github.com/user-attachments/assets/b1143f7d-e429-48d8-bd47-d9155c38326d" />

Pick the branch you'd like to reset to. I'm picking "remotes/origin/master".

<img width="880" height="480" alt="image" src="https://github.com/user-attachments/assets/7a9d0e13-3a3a-4c35-a07d-71b262147bbb" />

Then, click to the commit you'd like to revert to. This is where commit messages get handy because you can easily pinpoint at to what extent you'd like to revert to. I'll be choosing "Update issue templates" by Ravin Chavez committed this February 2, 2026. Right click on that commit, then click "Reset >> Delete Changes (--hard)". This will erase your current code changes and revert your code to the previous commit state. 
<img width="883" height="527" alt="image" src="https://github.com/user-attachments/assets/d75be185-44a6-4525-a624-fc233efdf5b5" />

Feel free to dig more what Revert, Reset --soft is like. This is usually what I do for simplicity sake, but it isn't always the best for every scenario. Note that you can also use the "View all commits" to navigate to previous commit state as well. If you do deviate from the "Master" branch, then make sure to simply create a new "branch" aside from what's allocated to you. This will make sure that the code changes you make right now will not contaminate your previous works in your "feat/frontend" and "feat/backend" branch. 










