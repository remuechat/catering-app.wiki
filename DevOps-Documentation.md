This is our GitHub repository: https://github.com/remuechat/catering-app
<img width="1365" height="744" alt="image" src="https://github.com/user-attachments/assets/a23487e1-ce40-49b1-a8eb-368ba342c69a" />

***
# Welcome to our Codebase! 
Feel free to use this guide to get acquainted with our project!
AUTHOR | Rav @ February 10, 2026
***

## PART 1. Setup process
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

## PART 2. Coding process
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




