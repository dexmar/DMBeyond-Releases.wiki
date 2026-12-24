To set or change a lineup:

# BEFORE YOU START, PLEASE MAKE SURE YOU BACKUP YOUR SEASON - THIS FEATURE IS STILL EXPERIMENTAL !!!

- Load a season (Browse... -> [select season folder] -> Load, or click the folder under Recent folders). The season folder is now in the Home screen's path box. Remember this: Write to DAT writes to that folder at the end.

- Click Export ▼ -> JSON - Per-Team Files (then choose the folder to export the teams). Each team gets its own file, named like TeamName_Year_profile.json.

- On the left-hand column click Home -> Import JSON

- Navigate to the folder that you chose in the Export JSON step and select the team you want to make a lineup change for. The bar at the top now shows a JSON badge and the file's name, and the Export ▼ button is replaced by an orange Write to DAT... button.

- Click on the Lineups tab. (Every time you click the Pitching, Lineups, Manager Settings or Player Overrides tab while editing a JSON file, an "EXPERIMENTAL!" reminder pops up. Click OK.)

- On the top row below the tabs, choose the lineup you want to change. Next to the lineup's name you can also change its Name, VS (LHP or RHP) and Use DH.

- Drag and drop players from the Bench or change the lineup order by grabbing the hamburger icon (≡) next to a player's name and drag and drop players to set a new order.

- To change positions, click on a position you wish to change and then click on another player position which you wish to swap. Press Esc to cancel a swap. If a position shows ?, click it and pick a position from the list.

- After all changes are complete, click the green Save Changes button on the right, just above the Batting Order and Depth Chart buttons. This saves to the JSON file that you imported. (The ● in the top bar goes away and the button changes to Saved.)

- Before you write, check the folder: click Home on the left-hand column and look at the path box. It must be the season you exported from. If it's empty, the Write to DAT... button is greyed out; type the season folder into the box or click Browse... and pick it. Don't click Load here, that would close the JSON file you're editing. Then click Manager Profile on the left-hand column to go back.

- To write the changes to the season, click the Write to DAT... button at the top of the program, next to the Team list. It doesn't ask you to pick a folder. Instead a message shows the folder it will write to. If any lineup breaks a lineup rule, the message lists it too (see the next step). If that's the right season, click OK.

- DMBeyond first checks that the season matches your JSON file. If a lineup breaks one of the usual lineup rules (no pitcher in a lineup without DH, a DH position in a lineup without DH, a pitcher in a DH lineup, the same position twice, or a batter with no position), the message lists it as a warning, one line per lineup, for example: `Team Bono, Lineup 1 "Vs. RHP" (vs RHP, no DH): does not use DH but has 0 pitcher positions; does not use DH but has a DH position assigned`. That's allowed (some leagues park spare lineups this way). Click OK to write everything as it is, or Cancel to write nothing. After writing, the success message says how many lineup warnings there were.

- If something is truly wrong (the season doesn't match your JSON file, or the file holds a value DMB can't use, such as a position code above 10), DMBeyond shows an error and nothing is written. Before writing, it copies DMBMP.DAT to DMBMP.dat.bak in the same folder. Each Write to DAT replaces that backup, so keep your own backup too. If the season's DMBMP.DAT fails DMBeyond's file check when you load or write, DMBeyond refuses before it changes anything. In the rare case that the file fails the check after the changes were written, the error says so. Restore the file by copying DMBMP.dat.bak over DMBMP.dat in the season folder.

- Open the Diamond Mind game and load the season you just modified. Open the team you just modified in Roster/Manager Profile. If all went according to plan, you should see the lineup changes.
