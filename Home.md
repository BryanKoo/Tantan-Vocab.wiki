Welcome to the Tantan-Vocab wiki!
# Process of studying vocabulary
1. Selection of level to study words
2. Scanning of word/sentence pairs to find new words to study (analogy: reading course book of the chosen level)
3. Reviewing new words (analogy: looking up the word in a dictionary)
4. Solving quiz (analogy: taking daily mini-test)
5. Taking mid-term exam and get feedback whether to keep going or change level
6. Taking final exam and get feedback whether completed studying words or not

# Information Architecture and Data Overview
The app is consists with following elements:
* splash - fade-in logo
* one-time tutorial - image slides
* 4 Tabs - home, flashcard, quiz, settings
* ending - ad inventory

## Word database and data
The basic data of the app is the word/sentence database.
The data for preparing flashcard and quiz should be maintained by the database.
Thus each result of word study should be saved in the database. (not shown, discarded, kept then discarded, answered)

## Other study data
Other additional data is maintained by the app due to following reasons.
* The app should know the basic data about levels (number of levels, level titles) for selection.
* The app should have all the process & logic & context about how to teach. (showing, reviewing with cards, reviewing with quiz, tests)
* The app should save and restore the state of the teaching in short time.

# Data Details
## Home data
* app state data
  * current level: 1 ~ 6 (0 means none)
  * levels and status: [ [1, 0/1/2], [2, 0/1/2], [3, 0/1/2], [4, 0/1/2], [5, 0/1/2], [6, 0/1/2] ]
    * status 0: not studied, 1: studied but not completed, 2: completed
  * point: [point earned today, total point earned]
* db data
  * study stats for a level: [number of discarded words, number of words to review, number of total words]
    * number of scanned words = number of discarded words + number of words to review

## Flashcard data
* app data
  * current level: 1 ~ 6 (0 means none selected)
  * card session info: [current level, session_type, session_cnt, card_cnt, lastword_id]
    * session_type: card scan / card review
  * scan action : [word_id, action]
    * action 0: discard 1: keep
  * point: [point earned today, total point earned]
* db data
  * card info: [word_id, word, pos, meaning, example]
  * study stats for a level - [number of discarded words, number of words to review, number of total words]
    * number of scanned words = number of discarded words + number of words to review

## Quiz data
* app data
  * current level: 1 ~ 6 (0 means none)
  * quiz session info: [current level, session_type, session_cnt, quiz_cnt, lastword_id]
    * session_type 0: quiz_review, 1: quiz_midtest, 2: quiz_finaltest
  * quiz action : [word_id, 1/2/3]
    * action 0: incorrect 1: correct
  * point: [point earned today, total point earned]
* db data
  * quiz info: [word_id, question, choice1, choice2, choice3, answer_pos]
  * study stats for a level - [number of discarded words, number of words to review, number of total words]
    * number of scanned words = number of discarded words + number of words to review

## Settings data
To be added later.

# Data APIs
## Home Data APIs
## Cards Data APIs
## Quiz Data APIs
## Settings Data APIs