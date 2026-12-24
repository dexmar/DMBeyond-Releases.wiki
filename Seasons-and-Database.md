The left-hand column always shows Seasons and Database, whether or not a season folder is loaded.

- **Database.** Your league database: the leagues you've created and the seasons you've imported into them. Create or open the database here, add a league with + New league, and bring a season folder in with Import a new season... (pick the league first). Backups and Settings are the buttons at the top.

- **Encrypted, and only for DMBeyond.** Your league database and its backups are encrypted, and they open only in DMBeyond. To use one on another PC, copy a backup there (backups are in the backups folder beside the database) and open it in DMBeyond, in a version at least as new as the one that made it: in Database, click Open an existing database..., or, when a database is open already, Settings and then **Open another database...**. DMBeyond then uses that file as its league database.

- **Open season.** Every season in Database that has been imported successfully has an Open season button. It opens that season's pages, starting with the league standings. A season whose only import failed, or whose first import is still running, has no Open season button yet.

- **Seasons.** Every season you've imported, listed under its league. Click one to open its pages, starting with the league standings. Inside a season, the left-hand column shows **← Seasons** (back to this list), the league and season name, and the season's pages: **League** (the standings), **League Stats**, **Leaderboards**, **Teams**, **Players** and **Glossary** (what each column means). If the database is busy (for example while that season is being re-imported), the page says so and refreshes when the job finishes.

- **Team pages.** Click a team's name anywhere in a season's pages. Its tabs are **Roster**, **Stats**, **Schedule**, **Lineups**, **Rotation** and **Manager Profile**. The team's ballpark is a link to the ballpark's own page.

- **Game pages.** On a team's **Schedule**, click a game's result to open the game: **Box Score**, **Scoresheet**, **Game Log** and **Win Chart** (each team's chance to win before every play, and the game's five biggest plays). Click a game's date to see all the games of that day.

- **Seasons without .box files.** The Scoresheet, Game Log and Win Chart, the play-by-play stats and the fielding runs come from the `.box` files DMB writes in the season folder. Without them, a game still has its Box Score, and the rest of the season's pages work as usual.

- **After an update.** A new version of DMBeyond sometimes has to work out your seasons' stats again. It does this once, the first time you open the database, and shows which season it is on. Your imported seasons aren't changed.

- **Player pages.** Click a player's name anywhere in a season's pages, or find the player under **Players**, to open the player's page: the Batting, Pitching and Fielding tabs (those the player has), the **Game Log** (one row per game, newest first, with a Totals row at the bottom) and **Ratings** (coming soon).

- **Splits.** On a player's Batting, Pitching or Fielding tab, set **View** to **Splits** to see the player's numbers broken down: all games, then against left- and right-handed pitchers (or batters), home and road, each month, each ballpark and each opponent. **Stage** and **Column set** work as on the season table, and Pitching keeps its **Role** choice. A player who changed teams gets a **Team** choice: **Totals** (all the player's teams) or one team, which keeps only the games played for that team. Set **View** back to **Season** for the season table.

- **Filter.** League Stats, Leaderboards and a team's **Stats** tab have a **Filter** choice beside Home/Road. Pick **Month**, **Park** or **Opponent**, then pick one month, ballpark or team from the list beside it: the page then counts only those games (for Opponent, the games against that team). **All games** goes back to every game. The list offers only the months, ballparks and teams with games in the stage shown. **‹** and **›** (Back and Forward) step through the filters you've picked.

- **Game Log columns.** A Batting or Pitching Game Log also shows each game's WPA and RE24, and a Fielding Game Log each game's FR (fielding runs). A game shows "—" there instead of a number when its box score has no Game Log, and WPA and RE24 show "—" when the game isn't used for win probability. A pitcher's or fielder's game also shows "—" when the Game Log has none of the player's plays (as a pitcher, or at the positions played); a batter's game in which the player was in the batting order shows 0 instead, as it counts as a game at bat. A season imported without its `.box` files shows "—" in these columns throughout.

- **Loading a folder isn't importing it.** Load (on Home) opens a season folder so you can view and edit its Managerial Profiles; it doesn't put the season in your database. Import the season in Database to see it under Seasons. Close folder closes only the loaded folder; your league database stays open.
