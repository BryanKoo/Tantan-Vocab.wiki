Welcome to the Tantan-Vocab wiki!

# Information Architecture and Data Overview
The app is consists with followings:
* splash - fade-in logo
* one-time tutorial - image slides
* 4 Tabs - home, flashcard, quiz, settings
* ending - ad inventory

## Home Data
* app data
  * current level: 1 ~ 6 (0 means none)
  * levels and status: [[1, 0/1/2], [2, 0/1/2], [3, 0/1/2], [4, 0/1/2], [5, 0/1/2], [6, 0/1/2]]
    * status 0: not studied, 1: studied but not completed, 2: completed
  * point: [point earned today, total point earned]
* db data
  * record for current level: [number of shown words, number of discarded words, number of total words]

## Flashcard Data
* app data
  * current level: 1 ~ 6 (0 means none)
  * card session info: [current level, session_type, session_cnt, card_cnt, lastword_id]
  * card action : [word_id, 0/1]
    * action 0: discard 1: 
  * point: [point earned today, total point earned]
* db data
  * card info: [word_id, word, pos, meaning, example]
  * record for current level - [number of shown words, number of discarded words, number of total words]

## Quiz Data
* app data
  * current level: 1 ~ 6 (0 means none)
  * quiz session info: [current level, session_type, session_cnt, quiz_cnt, lastword_id]
  * quiz action : [word_id, 1/2/3]
    * action 0: incorrect 1: correct
  * point: [point earned today, total point earned]
* db data
  * quiz info: [word_id, question, choice1, choice2, choice3, answer_pos]
  * record for current level - [number of shown words, number of discarded words, number of total words]

## Settings Data

# Data APIs
## Home Data APIs
## Cards Data APIs
## Quiz Data APIs
## Settings Data APIs