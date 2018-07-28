1) Make sure you have a google account. You can create one by going to http://accounts.google.com

2) Goto [Releases](https://github.com/gbrann/EVEProductionSuite/releases) and follow the link for the latest release.

3) Inside Google Sheets - goto File -> Make a Copy

4) Close our Spreadsheet and work now on your own.

5) Setup GESI - In the menu bar go to Tools -> Script Editor.

6) Verify you already have three files in your editor, **GESI.gs, endpoints.gs and function.gs** - **if you do not**, continue to step 7, **if you do**, skip to step 13.

**THESE STEPS ARE ONLY IF YOU ARE MISSING THE FILES IN SCRIPT EDITOR!**

7) Copy the GESI files. You may need to name the project to save it, so use any name.

8) Copy the contents of GESI.gs into the Code.gs script file, replacing everything in the file, and save the script. (Can rename Code.gs to GESI.gs if you want)

9) Create a new script file (File -> New -> Script File) and name it endpoints.

10) Copy the contents of the endpoints.gs into the script file, replacing everything in the file, and save the script.

11) Create a new script file (File -> New -> Script File) and name it functions.

12) Copy the contents of functions.gs into the script file, replacing everything in the file, and save the script.

**IF YOU DO NOT HAVE FILES PRE-EXISTING IN SCRIPT EDITOR - SEE ABOVE, THAN CONTINUE..**

13) Go to File -> Project Properties and copy the Script ID.

14) Make a new app on the [CCP Developer's Site](https://developers.eveonline.com/applications/create).

15) Content Type: Authentication & API Access

16) PERMISSIONS: Select all esi-* endpoints.

17) CALLBACK URL: https://script.google.com/macros/d/{SCRIPT_ID_COPIED_IN_STEP_15}/usercallback

18) **Be sure to replace the {SCRIPT_ID_COPIED_IN_STEP_15} in the URL with YOUR script ID!** Also be sure to not include the { and } in your url; it should look something like this, but with your Script ID: `https://script.google.com/macros/d/15lw-cjwWYnHgLU_tmx6KnyHtZ9aR9Q/usercallback`

19) Replace the CLIENT_ID and CLIENT_SECRET variables in GESI.gs (towards the top with your info from the dev app) and save the script.

20) Replace YOUR_MAIN_CHARACTER_NAME with the name of your main (the character to default to if no name is given with a function) character in the MAIN_CHARACTER constant, and save the script. It is advisable to use the CEO.

21) Close the script and refresh the spreadsheet.

**AFTER GESI SETUP**

22) Now, we need to make some edits. Lets start with the Configuration Tab: This tab is critical. The first thing you need to do is type your Corporation Name into the B1 cell.

23) Now we can move on to the Build Cost Calculator. To find your System Cost Index, visit the following website in a new tab: [Fuzzworks Cost Index](https://www.fuzzwork.co.uk/blueprint/costindex.php) - we will be looking at the MANUFACTURING value of your system. Input this percentage in cells B8-B12.

24) Next, we will be selecting the type of structure you are using to calculate the structure bonuses you should expect to see. In cells C8-C12, you can use the drop down to select the correct structure.

25) We can now set the Player Tax, you can find this by attempting to build anything - look at the costs breakdown to see the Player- Set Taxes you are currently paying. Input this percent in columns E8-E12.

26) Now, lets take a look at your Corporate Wallets, you need to set Division Names 1-7. Division 1 is always your Master Wallet. From here just type in the wallet names in cells C17-C22. This is not pulled from ESI and should be input manually.

27) Finally, we need set the small details:

Q) What is your bonus % paid to members of your production team? Enter this value in G16. 

Q) What kind of markup do you want pass down to your clients? The markup % is based on the Universal Average value of an item. Set this percent in G17. 

Q) The last value we are looking at is the Ore Buyback %. Most people buy ore from their corpmates at 95% Buy Value. This percent is recorded in G18. 

28) You can now hide the Configuration Tab by right-clicking on the tab and selecting "Hide Sheet"

29) Cap Build Requirement Backend: Update this to show your ME levels in B Column, You can also double check your part requirement numbers based on your in-game print. Make sure you update your AD-AE-AF columns which show what a complete BPC pack costs you, where you acquire the pack and the build cost at your station of choice. This is useful for figuring out the total costs. (Soon, this will be automatically populated with Blueprint Tracking)

30) There will now be a `EvE Production Suite` option in the menu bar. Click it and then click `Authorize Sheet (CEO)`.

31) Give the script permission to do what it needs.

32) Click the EVE SSO button in the modal. Login -> select what character you want to authorize -> Authorize.

33) Close the modal.

34) Done.