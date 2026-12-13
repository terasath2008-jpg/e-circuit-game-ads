E-CIRCUIT - free 3D circuit sandbox game, with ad spaces for Adsterra and Monetag
Blog name: BLOGGER_NAME  (still a placeholder: replace it with your blog name)

FILES
- e-circuit.html                  : the game as one HTML file, with the ad spaces. Host it on any free web host (this is the game link).
- e-circuit-blogger-theme.xml     : a Blogger theme. The game is shown in a frame from your hosted game link, with the ad boxes around it.
                                    (The game is about 6 MB, too big to paste into a Blogger theme, so it is loaded from its own link.)
- firebase-rules.json             : rules for the Firebase Realtime Database. The E-Circuit build has no world ranking yet, so you only need this if you add one later.
- README.txt                      : this guide

WHERE TO PASTE YOUR AD CODES
Open e-circuit.html in Notepad (or any plain text editor). Search for PASTE_ and replace only that text with your own code. Keep the rest of the line.
- PASTE_ADSTERRA_320x50_BANNER_CODE_HERE   : phone banner (320x50), shows at the bottom on phones
- PASTE_ADSTERRA_468x60_BANNER_CODE_HERE   : computer banner (468x60), shows at the bottom on wide screens
- PASTE_ADSTERRA_300x250_BANNER_CODE_HERE  : box banner (300x250), shows at the right side of the screen
- PASTE_MONETAG_OR_ADSTERRA_OTHER_ADS_SCRIPT_CODE_HERE : the Monetag or Adsterra script code for popunder, social bar or in-page push (near the top of the file, inside the head section)
An ad box with its PASTE_ text left as it is shows nothing. Nothing is faked.

BLOGGER (optional)
Blogger > Theme > Edit HTML > paste the e-circuit-blogger-theme.xml content > Save. Then, in Layout, the boxes 300x250 (side), 320x50 (phone), 468x60 (computer) and Other ads take your ad codes (Add a Gadget > HTML/JavaScript). In the theme, replace PASTE_GAME_LINK_HERE with the link where you hosted e-circuit.html.

RULES TO KEEP
- Do not add code that forces or tricks people to click ads.
- Turn off your ad blocker when you test, or the ads will not show.

KEYS AND SECRETS
No API keys, tokens or project IDs are in these files. Nothing needs to be filled in for the game to run. Add your own ad codes only from your own Adsterra and Monetag accounts.

BEFORE YOU PUBLISH
Open e-circuit.html in a browser and check that the game starts. Then check that your ads show in the places above.
