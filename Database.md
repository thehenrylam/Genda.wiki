# Database #

The Database stores the information of all the files' contents, metadata, and other information that is related to the files. 

##### Schema 1: Raw File Data #####
|       User Id       |         File Hash        |     raw file data     |
|:--------------------|:-------------------------|:----------------------|
| Currently 0 for now | Assist in de-duplication | In plain-text for now |
##### Schema 2: File names that are associated to the file data #####
| User Id | File Hash | File Names |
|:--------|:----------|:-----------|
|0 for now| Unique Id |  File name |



