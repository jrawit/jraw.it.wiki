# Frontend testing

## Login

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to http://208.87.101.119/ | Website opens |  
3 | Enter   “Thomas” (or thomas@company.com) as the username and enter J%F9kol61_nJ as   the password |   |  
4 | Click the   “Login” button | The system   logs you into the Jraw.it website |  

## Register

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to http://208.87.101.119/ | Website opens |  
3 | Click the   “Sign up” hyperlink | Register page   opens |  
4 | Enter   username “Thomas” |   |  
5 | Enter email   “thomas@company.com” |   |  
6 | Enter   password “J%F9kol61_nJ” |   |  
7 | Reenter   password “J%F9kol61_nJ” |   |  
8 | Click create   account | The system   creates the account and logs you into the Jraw.it website |  

## Create a room

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to http://208.87.101.119/ | Website opens |  
3 | Enter “Drawing   with coworkers” as the room name |   |  
4 | Click the   “Create room” button | The system   creates room called “Drawing with coworkers” and you are immediately put into   the room |  

## Joining a room

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to http://208.87.101.119/ | Website opens |  
3 | Have a   friend, or on a different browser tab (with a different account), create a   room | New room is   created |  
4 | Have your   friend send you the link to the room, by copying it from the search bar |   |  
5 | Click the   link that you have been provided | The system   creates joins you into the room that is connected to the link |  

## Drawing shapes/interacting with canvas

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to http://208.87.101.119/ | Website opens |  
3 | Join or   create a new room | A room is joined,   or a new one is created |  
4 | Select the   pen tool (third tool from the toolbar) and start drawing | Newly drawn   lines appear on the canvas |  
5 | Select the   eraser (fifth tool from the toolbar) and erase the drawn lines | The drawn   lines are properly erased |  
6 | Select the shapes   tool (seventh tool from the toolbar) and select the circle, draw 3 circles | 3 circles   appear on the canvas |  
7 | Click the red   trash can at the right upper corner of the screen | All circles   disappear and the canvas is cleared |  
8 | Select the   color wheel (the black circle next to the slider on the toolbar) and select #ff000   HEX color (pure red) | The drawing   color is changed to pure red |  
9 | Drag the   slider to the opposite side fully and select the pen tool | The drawing size   is the maximum it can be |  
10 | Draw 2 lines,   3 circles and the word “Hello” | 2 lines, 3   circles and the word “Hello” appears on the canvas |  
11 | Click the   undo arrow at the right upper corner of the screen until everything is gone | The canvas is   clear and nothing is left |  

# Backend testing

**For security reasons the passwords are not provided in the steps, please contact an administrator to receive permission to do these steps.**

## Log into server through the command prompt

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open the   “Command Prompt” app on a Windows machine | Command   prompt opens |  
2 | Type:   “ssh root@208.87.101.119” |   |  
3 | Type in the   password. | You are   logged into the server backend and have access to all the needed files. |  

## Check docker status

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open the   “Command prompt” app on a Windows machine | Command   prompt opens |  
2 | Type:   “ssh   root@208.87.101.119” |   |  
3 | Type in the   password. | You are   logged into the server backend |  
4 | Type:   “docker ps” | All the   docker images and their statuses can be seen |  
5 | Check if   every image is “Up … hours” | Every docker   image is up and functional |  

## Check NGinx status

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open the   “Command prompt” app on a Windows machine | Command   prompt opens |  
2 | Type:   “ssh   root@208.87.101.119” |   |  
3 | Type in the   password. | You are   logged into the server backend |  
4 | Type:   “service nginx status” | NGinx status is   visible |  
5 | Check if in   the active line it says:    “active (running)” | NGinx is up   and functional |  

## Check git actions after commit to the main branch

Steps | Description | Expected result | Actual result
-- | -- | -- | --
1 | Open a   browser | Browser opens |  
2 | Go to: https://github.com/jrawit/jraw.it | The Jraw.it   repository is open |  
3 | After a   commit has been made to the main branch, go to “Actions” in the top toolbar | GitHub   actions page is open |  
4 | Go to “Deploy   jraw.it Frontend” | “Deploy   jraw.it Frontend” page is open |  
5 | Check if the   Git Actions have completed and are successful | Git Actions   are successful |  










