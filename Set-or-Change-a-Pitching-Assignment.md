To set or change a pitching assignment:

# BEFORE YOU START, PLEASE MAKE SURE YOU BACKUP YOUR SEASON - THIS FEATURE IS STILL EXPERIMENTAL !!!

- Load a season (Browse... -> [select season folder] -> Load, or click the folder under Recent folders). The season folder is now in the Home screen's path box. Remember this: Write to DAT writes to that folder at the end.

- Click Export ▼ -> JSON - Per-Team Files (then choose the folder to export the teams). Each team gets its own file, named like TeamName_Year_profile.json.

- On the left-hand column click Home -> Import JSON

- Navigate to the folder that you chose in the Export JSON step and select the team you want to make a pitching change for. The bar at the top now shows a JSON badge and the file's name, and the Export ▼ button is replaced by an orange Write to DAT... button.

- Click on the Pitching tab. (Every time you click the Pitching, Lineups, Manager Settings or Player Overrides tab while editing a JSON file, an "EXPERIMENTAL!" reminder pops up. Click OK.)

- On the top row below the tabs, choose the pitching assignment you want to change: Starting Rotation, Spot Starter, Mopup, Long Relief, Setup or Closer. Setup and Closer each have a vs LHP and a vs RHP list. Starting Rotation also has Rotation Size, Next Starter and Usage (Strict, Skip or Time), and Spot Starter has a % box for each pitcher.

- Drag and drop players from the Bench or change the pitching assignment order by grabbing the hamburger icon (≡) next to a pitcher's name and drag and drop players to set a new order.

- After all changes are complete, click the green Save Changes button below the list. This saves to the JSON file that you imported. (The ● in the top bar goes away and the button changes to Saved.)

- Before you write, check the folder: click Home on the left-hand column and look at the path box. It must be the season you exported from. If it's empty, the Write to DAT... button is greyed out; type the season folder into the box or click Browse... and pick it. Don't click Load here, that would close the JSON file you're editing. Then click Manager Profile on the left-hand column to go back.

- To write the changes to the season, click the Write to DAT... button at the top of the program, next to the Team list. It doesn't ask you to pick a folder. Instead a message shows the folder it will write to. If that's the right season, click OK.

- DMBeyond checks everything first (that the season matches your JSON file, and that your pitching assignments are valid). If anything is wrong it shows an error and nothing is written. Before writing, it copies DMBMP.DAT to DMBMP.dat.bak in the same folder. Each Write to DAT replaces that backup, so keep your own backup too. If the season's DMBMP.DAT fails DMBeyond's file check when you load or write, DMBeyond refuses before it changes anything. In the rare case that the file fails the check after the changes were written, the error says so. Restore the file by copying DMBMP.dat.bak over DMBMP.dat in the season folder.

- Open the Diamond Mind game and load the season you just modified. Open the team you just modified in Roster/Manager Profile. If all went according to plan, you should see the pitching changes.
