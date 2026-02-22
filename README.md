# Analyzing International Tennis Matches

## Team Members
* Tina Truong 
* Pratheek Pala 
* Shakshi Sharma
* Md Waez Sufi Islam 
* Updesh Sachdeva

## Data Set Description
__Source:__ Kaggle - Huge Tennis Database   
__Link:__ https://www.kaggle.com/datasets/guillemservera/tennis/data      
__File format(s):__ .csv       
__Original Compression:__ ZIP archive   
__Stored format:__ Uncompressed CSV files in project directory  

## Data Set Features
__Row Counts:__ atp_matches.csv (193,337), atp_matches_qual_chall.csv (216,430), atp_players.csv (65,019), atp_rankings.csv (3,235,639)  
__Column Counts:__ atp_matches.csv (49), atp_matches_qual_chall.csv (49), atp_players.csv (8), atp_rankings.csv (4)  
__Delimeters:__ Comma (,)   
__Header Presence:__ All 4 files contain headers as the first line. Comma seperated.     
__Encoding:__ ASCII text    
__File Sizes:__ atp_matches.csv (34 MB), atp_matches_qual_chall.csv (39 MB), atp_players.csv (2.4 MB), atp_rankings.csv (71 MB)  

__Quality Notes:__ 

Most modern tournaments have all fields filled out. However, detailed match stats like aces (w_ace), double faults (w_df), match minutes, etc have much less data because that precise level of tracking did not start until the late 90s. The empty values occur due to older matches from the 70s and 80s which only recorded the final scores rather than the play-by-play details.

Some winner / loser seeds columns may be blank which is expected as those are reserved for top players. 

The winner / loser entry columns are mostly blank because the majority of players qualify for tournaments automatically through their world ranking. These columns only record special exceptions like Qualifiers (Q) or Wild Cards (WC). Since these cases are less common, the empty fields are expected and simply indicate that those players entered the tournament through the standard ranking process.

__Anamoly ID's:__ 

Most tournaments have a 3 or 4-digit code (like 2023-540 for Wimbledon). However, Davis Cup, for example, has a different format such as 2023-D015 or M-DC-2023-WG2-PO-EST-JAM-01.

It is also important to note the different formats for scoring which include 0-6 6-4 6-2 or 6-7(5) 7-6(3) 6-4 or even 5 set games. The number in parentheses is the loser’s tiebreaker score. 

Overall this dataset contains key information for all tennis tournaments. It is important to account for small quirks and to distinguish between missing data due to historical reasons and meaningful blanks.

