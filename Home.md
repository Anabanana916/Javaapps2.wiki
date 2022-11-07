# CW1 Assessment (music sorting app): By Ana Elderton

## Introduction
This page is to explain and demonstrate my submission for the CW1 Assessment.

In addition, I would like to state the reason for the sudden massive push update to the document was due to numerous pairing issues I faced with GitHub and Visual Studio. I was able to manually pair my personal computer's Visual Studio to GitHub but had issues with doing the same with the university's systems. To work around this, I copied my code from the university systems to my USB and then copied the code across to my PC. I originally used this as a method of backing up my work, but to also show that I have been updating my work as I went instead of it being one massive update.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service like Spotify. This application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The features of the application are as follows:
1. Add a new song to the song list
2. Delete a song from the song list
3. Print a list of all the stored songs
4. Print a list of songs over a number of plays determined by the user.

## Testing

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
| Menu Choice | choice = 0 | Created error message displayed | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Created error message displayed | Error Message | and try again |

### Black Box Tests on Add new song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add title | title="Title" | Adds song title and then creates artist prompt | Adds song title and then creates artist prompt | ok |
| Add artist| artist="Artist" | Adds artist and then creates number of plays prompt | Adds artist and then creates number of plays prompt | ok |
| Add number of plays| plays=99999 | Add number of plays and then creates return to menu prompt | Add number of plays and then creates return to menu prompt | ok |
| Add another song(1): | choice 1 | Return to start of Add song | Returns to start of Add song | ok |
| Return main menu(2)?: | choice 2 | Return to main menu | Returns to main menu | ok |
| Add another song(1) or return main menu(2)?: | 0 | Error Message | Error Message | try again |
| Add another song(1) or return main menu(2)?: | main menu | Error Message | Error Message | try again |

### Black Box Tests on Delete Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Delete Song Called from Main Menu | Main Menu choice 3 | Prints song names and artists and user input prompt | Prints song names and artists and user input prompt | ok |
| Select song to delete | enters song name | User check prompt | User check prompt | ok |
| Delete Song | choice = 1 | Deletes song and menu prompt | Removes song and menu prompt | ok |
| Do not Delete Song | choice = 2 | Returns to Delete Song | Returns to Remove Song |  |
| Neither | choice = yes | Error Message | Error message | try again |
| Neither | choice = 7 | Returns to top of delete menu | Returns to top of delete menu | try again |
| Delete another song(1): | choice 1 | Return to start of Delete song | Returns to start of Delete song | ok |
| Return main menu(2)?: | choice 2 | Return to main menu | Returns to main menu | ok |
| Delete another song(1) or return main menu(2)?: | 0 | Error Message | Error Message | try again |
| Delete another song(1) or return main menu(2)?: | main menu | Error Message | Error Message | try again |

### Black Box Tests on Print list of songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed | 10 Songs Printed | ok |
| Return to menu | choice=any number | return to menu | return to menu | ok |
| Return to menu | choice=any character | error message | error message | try again |


### Black Box Tests on Print list of top songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print Top Songs | (0 added songs) min number of plays = 0 | 8 Songs Printed | 8 Songs Printed | ok |
| Print Top Songs | (2 added songs) min number of plays = 0 | 10 Songs Printed | 10 Songs Printed | ok |
| Print Top Songs | min number of plays = 1,000,000 | 3 Songs Printed | 3 Songs Printed | ok |
| Print Top Songs | min number of plays = 1,000,000,000 | 0 Songs Printed | 0 Songs Printed | ok |
| Return to menu | choice=any number | return to menu | return to menu | ok |
| Return to menu | choice=any character | error message | error message | try again |

### Black Box Tests on Quit App
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Quit application | choice=yes | Closes app | Closes app | ok |
| Return to Main Menu from quit | choice=no | Return to Main Menu | Return to Main Menu | ok |
| Picking neither | choice=0 | Error message | Return to Main Menu | else comment covers incorrect input and treats is as choice=no |
| Picking neither | choice=cheese | Error message | Return to Main Menu | else comment covers incorrect input and treats is as choice=no |
| Picking neither | choice=enter button | Error message | Error message | Try again |

## Development Issues
As mentioned at the start of this document, I had issues setting up my Visual Studio and linking it to my GitHub account. It would not automatically set up or let me push updates to GitHub, so I had to find other methods online. After a quick search, I found a way to manually pair my Visual Studio to my GitHub account by manually entering my username and password through commands on the Visual Studio console. This worked on my PC but I had the same issue but it would not pair up manually when I did my work at university. Instead, I used my USB (which was primarily used for backing up work) to transfer the code from the university to my PC. Which allowed me to push and commit updates to GitHub.

Another issue I had was with the Delete Song method. If I were to add a new song to the playlist using the Add New Song method and then delete the song, the app would have a bug where it would not be able to find the path it's meant to take and look back through the system files.

![image](https://user-images.githubusercontent.com/114746439/200295228-b2b17681-936d-415e-ac3e-c362c1d1e0c4.png)

This issue was cause by the "for" loop used to look through the array list to find the song the user wished to delete. When the added song is deleted, the loop carried on trying to find the song in the list and because it couldn't said song anymore, it would come up with a bug where it could not find the modification and search through all of the files. This issue was fixed by adding a "break" function to the code after the system printed "Song has been deleted". Stopping the loop and allowing the code to continue on as normal. This issue could have been avoided had I used switch statements with breaks to avoid nesting if-else statements together and making issues like this harder to find.

## Evaluation

1. One improvement I could make to the code is replacing the large number of "if" and "else" statements with "switch" statement loops and "breaks". Not only would this clean up the code, but it would also speed up the function of the application and create less issues. I had a number of if-else statements, some of which being nested which created issues when testing and made it difficult to navigate the code when fixing the issue. If I were to make use of switch statements and more breaks throughout the code, I could have made a looping function (or rather better ones than what I used) which would allow for the same navigation function I created but with clearer code that would not only perform better but make maintenance and fixing bugs far easier. I had not included switch functions in this iteration as I did not understand how to use them effectively so I stuck to the code I understood for the sake of making the application functional. If I was able to make a second iteration of the application, I would have used switch statements in place of the numerous if-else statements.

2. The delete song option is limited and could be improved with a validation method. I intended to add a method to display if a song had multiple artists or would ask the user to enter the song and artist of the song they wished to delete (similar to the add a song method). However, due to complications with Visual Studio, catching Covid and having issues learning the code, I did not have the time to learn how to create and implement this feature. If I had the time, I would like to have made this a feature. It is possible I could give each song a unique serial/ ID number so they are each identifiable and unique in the system. However, I feel the prompt of asking the user to type in the name and artist of the song to be more user friendly. An ID number, however, would benefit the application and avoid possibilities of the application removing the wrong song by accident. Perhaps a system for the app using ID numbers and then a method for the user where they would enter the name and artist for the song could work. If it turned out the user has multiple songs and artists with similar names, a further option could be to have the application ask the user to pick from a displayed list so the user is able to work out which song they wish to delete. But this may be a limited function due to this application being a console application. Were it not a console app, icons of the band or the album the song is from could also prove useful identifiers for the user. 

3. I would like to have added a liked/ favourite playlist option. Creating and printing a list of songs the user has liked. It could be split into two menu options. Menu option one being the user assigning a like to their chosen song similar to how they would select a song to be deleted. Menu option 2 being displaying the songs that have the liked tag attached. I could use a similar method to the add a song function as well as leaving an option in the array list to allow a liked function to be applied. Possibly using a boolean to say "liked = true/ false", starting as false unless a user goes to a song and confirms it as liked and switching the value to true. Then when they wish to view their liked songs, the method could be based around displaying the list using a get function to print all of the songs with a liked = true value.

4. I would have liked to alter the printing lists functions. Being able to have a user print the songs in an order of their choosing. I know there are options such as "sort" to help arrange an array list so it printed in numerical order as well as similar statements to sort lists into alphabetical order. However, these did not work as the array list contained strings (the name of the song and the artist) and integers (the number of plays) which meant a simple sort statement with the array list would not work since the values would conflict with the sort statement. Maybe I could have implemented this feature using get functions to pick out the number of plays integer and then used the sort function. Or create a function so the list is automatically sorted from highest plays to lowest. That way, the list always prints in order even with added songs or deleted songs. Given more time, I would have liked to have found out how to make this function possible. I know I could have manually entered the songs in numerical or alphabetical order, but that would not take newly added songs into account when ordering the list.

5. Whilst I am happy I added the option to confirm the user's next steps when completing a chosen option by letting them delete or add another song instead of just returning to the main menu, I feel the prompts are a little messy. I could have used switch statement loops and breaks as opposed to if-else, as previously mentioned, but could also have kept the choices consistent. The main menu choices being integers made sense; choose options 1-5. It also made sense for some of the other options for returning to the main menu or using that option again (such as the choices to add or delete another song) but options like returning to menu after printing the song list had "press any number". I could have changed that to a method where a user presses any key. Additionally I could add an option for a user to return to the main menu if they misclicked and went into an option they didn't want. Prompting on the start of each option or an option to return or back track during each option in case of user error. I already created return to menu functions with if-else statements. I would just need to expand upon it or use a variation of a switch statements.