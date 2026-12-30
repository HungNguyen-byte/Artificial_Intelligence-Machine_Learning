follow the order specified in the file
- The types of code:
  1. Collect data: 1 -> 7
  2. Process data: 8, 9.1, 9.2
  3. Create EDA: 10
  4. Training model: 11 -> 14
- Collect data:
  1. Requirement: have a Riot Portal Developer account to take API (need to change api_key before run test)
  2. Taking Step:

     2.1 Take puuid of participants because it helps take matchID

     2.2 Filter participant to reduce the number of selected match

     2.3 Take basic information (out-of-match statistics) --> be able to skip

     2.4 Take MatchId to use it for match information.

     2.5 Filter the number of matchID

     2.6 Take Match Records

     2.7 Take Match Timeline

Note: Only take matchID from BRONZE to DIAMOND, because MASTER and above have security preventing developer from retrieving data.
 
- Process data:
  0. 8: Basic process data
  1. 9.1: create original data (before improvement)
  2. 9.2: create new data (improvement)
  3. Note: must change address to avoid location errors

Note: After training with 9.1 data, 9.2 is run.

- Training model:
  1. Model (m): 11 -> Dummy Classifier, 12 -> Logistic Regression, 13 -> Decision Tree, 14 -> Random Forest
  2. Data (a): m. -> old data, m.a. -> new data
  3. Method: . -> initial experiment, .1 -> K-fold Cross-Validation, .2 Grid Search

- Full Dataset (Google Drive): including raw data and processed data, they are compressed to save data
https://drive.google.com/drive/folders/1qG9K-T47pHwDxa_WIg5FSuDat_LzV9gy?usp=sharing
