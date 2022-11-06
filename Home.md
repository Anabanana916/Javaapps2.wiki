# CW1 Assessment (music sorting app): By Ana Elderton

## Introduction
This page is to explain and demonstrate my submission for the CW1 Assessment

## Song List App
This is a basic console application that will emulate the main features of a music streaming service like Spotify. This application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The features of the application are as follows:
1. Add a new song to the song list
2. Remove a song from the song list
3. Print a list of all the stored songs
4. Print a list of songs over a number of plays determined by the user.

## Testing
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![image](https://user-images.githubusercontent.com/114746439/200176135-99645307-9d50-4a18-b472-828c307b2a98.png)

### Main Menu Print All Songs
![image](https://user-images.githubusercontent.com/114746439/200176278-c91438d8-10d9-4aa2-ad70-e63c956a0713.png)

### Add Song
![image](https://user-images.githubusercontent.com/114746439/200176362-400c4f77-7431-414e-9143-a8dbad01d17d.png)

![image](https://user-images.githubusercontent.com/114746439/200176461-f9728fff-9abc-4eba-acc7-6178e47d8ed9.png)

![image](https://user-images.githubusercontent.com/114746439/200176530-b3c08ac7-0b7f-4072-9365-4c8b63ab18fd.png)

![image](https://user-images.githubusercontent.com/114746439/200176566-a7cf74cd-2067-4b63-b2f6-c9b773befd32.png)

### Delete Song
![image](https://user-images.githubusercontent.com/114746439/200176694-91b26619-4586-4ffd-be81-fc7f034b34a9.png)

![image](https://user-images.githubusercontent.com/114746439/200176736-2d4e0930-55d6-4c1e-b128-207e0db53a0a.png)

### Print Top Songs
![image](https://user-images.githubusercontent.com/114746439/200177115-c8d48c5c-80ad-4e56-a29d-d76896b87f7b.png)

### Quit Application
![image](https://user-images.githubusercontent.com/114746439/200177641-ccbe33e8-5544-4a50-b683-510eee1bb4ac.png)

### Black Box Tests on Menu Choice

Testing all the valid choices in the menu such from 1 to 5 and
values that are not valid.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add new song called | Add New Song called | ok |
| Menu Choice | choice = 2 | Delete song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print list of songs Called | Print All called | ok |
| Menu Choice | choice = 4 | Print list of top songs Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Quit App Called | ok |
| Menu Choice | choice = 0 | Error Message | Created error message displayed | returned to main menu |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Created error message displayed | returned to main menu |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added |  |  |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 3 | Song 3 removed |  |  |
| Remove Song | id = 33 | Error Message |  |  |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000 | 2 Songs Printed |   |   |
| Print Top Songs | plays = 0 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |   |   |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. One improvement I could make to the code is replacing the large number of "if" and "else" statements with a "switch" statement instead. Not only would this clean up the code, but it would also speed up the function of the application. I had a number of if-else statements, some of which being nested which created issues when testing and made it difficult to navigate the code when fixing the issue. If I were to make use of switch statements and more breaks throughout the code, I could have made a looping function which would allow for the same navigation function I created but with simpler code that would not only perform better but make maintenance and fixie bugs far easier. I had not included switch functions in this iteration as I did not understand how to use them effectively so I stuck to the code I understood for the sake of making the application functional. If I was able to make a second iteration of the application, I would have used switch statements in place of the if-else statements used.
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation