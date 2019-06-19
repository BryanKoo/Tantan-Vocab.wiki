Welcome to the Tantan-Vocab wiki!

# Information Architecture and Data Overview
The app is consists with followings:
* splash - fade-in logo
* one-time tutorial - image slides
* 4 Tabs - home, flashcard, quiz, settings
* ending - ad inventory

## Home Data
* current level: 1 ~ 6 (0 means none)
* record for current level: [number of shown words, number of discarded words, number of total words]
* levels and status: [[1, 0/1/2], [2, 0/1/2], [3, 0/1/2], [4, 0/1/2], [5, 0/1/2], [6, 0/1/2]
  * status 0: not studied, 1: studied but not completed, 2: completed
* point: [point earned today, total point earned]

## Flashcard Data
* current level: 1 ~ 6 (0 means none)
* record for current level - [number of shown words, number of discarded words, number of total words]
* word session info: [current level, session_cnt, word_cnt]
* word info: [id, word, pos, meaning, example]
* word action info: [id, 0/1]
  * action 0: discard 1: 
* review session info: [current level, 

## Quiz Data
## Settings Data

# Data APIs
## Home Data APIs
## Cards Data APIs
## Quiz Data APIs
## Settings Data APIs