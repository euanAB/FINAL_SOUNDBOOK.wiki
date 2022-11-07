# **Introduction**

Welcome to SoundBook, this is program that is part of C0452.
This program allows users an interactive way to store songs. This can be run within any common terminal that supports Java.
This app has the following basic functions: 

ADD A NEW SONG
REMOVE A SONG
PRINTING A LIST OF; ALL SONGS, ALL ARTISTS, TOP SONGS


Testing and Change log


The menu consists of a switch console that allows the user to be able to select the function that they wish to operate on the program. 
This menu is interactive and is instructed to begin upon the running of the application utilising the terminal from the program. In this instance, Visual Studio Code has been used... 

<img width="389" alt="image" src="https://user-images.githubusercontent.com/114670402/200190925-e4073062-64c5-4df9-b7dd-30b1bc5c87d2.png">


//display the menu for user
    public static void printMenu() {
        System.out.println("\n=========================================");
        System.out.println("To begin, please enter a valid choice from menu:");
        System.out.println("1. Add new song");
        System.out.println("2. Remove a song");
        System.out.println("3. Print all songs");
        System.out.println("4. Print all artists");
        System.out.println("5. Print top songs");
        System.out.println("6. Exit");
        System.out.print(">> ");


MENU

1. ADD A NEW SONG
2. REMOVE A SONG
3. PRINT ALL SONGS
4. PRINT ALL ARTISTS
5. PRINT ALL TOP SONGS


When option 1 is selected the following function applies: 

ENTER SONG ID:
ENTER SONG NAME:
ENTER THE ARTIST NAME:
ENTER THE NUMBER OF LISTENS:

<img width="396" alt="image" src="https://user-images.githubusercontent.com/114670402/200192069-39194eba-c15c-49a9-8984-bb52196ace57.png">

Once the user has inputted the following information it will be stored in the program locally. 
Then we can see once we run OPTION 3. then the previous print will be displayed to the user as well as it then showing additionally the new song inputted.

<img width="604" alt="image" src="https://user-images.githubusercontent.com/114670402/200192118-d4e68e27-0c22-4f3e-ab8d-2ad0e2516a44.png">

As we can see from the following the new song is present within this list. 




The next function is to remove from the menu. In this case; we can see that the ability allows the user to remove a select song ID from the list.
<img width="485" alt="image" src="https://user-images.githubusercontent.com/114670402/200192183-9ac19c92-bef7-4a9a-b2f5-60ec1ac47a67.png">

After the user has presented and inputted the song to be removed then it will follow with a system confirmation stating the name and further confirmation that the song is no longer present within the program. In this case, this can be confirmed via running out a print of all songs on the program another time. 

<img width="566" alt="image" src="https://user-images.githubusercontent.com/114670402/200192434-3d6764d4-63f3-466c-9d08-32cd058bff62.png">

We can see in this case that the program reprint the songs excluding the one that we have specified to be removed.



Next is Option 3 - this option as previously demonstrated; allows for the user to print the 'latest' lists of songs that are present on the program. These are the ones that have been added and additionally, have not been specified to be removed.
<img width="590" alt="image" src="https://user-images.githubusercontent.com/114670402/200192500-1ef20deb-d1e2-4479-9eb8-ed340e788786.png">


Option 4 - This allows the users to print a list of all the artists that are present within Soundbook. This means that they are able to show the users all of the artists that are stored on the platform.


Next is option 5 - This option allows the user to be able to print a list of all the songs that are over a given amount of plays. In this case, all songs over 500,000,00 plays are printed. 


Lastly is option 6 - this is a quick feature that quits the program and for it to be restated; the re-start of the terminal needs to be initiated. 
<img width="414" alt="image" src="https://user-images.githubusercontent.com/114670402/200192937-cd9091c6-40fe-416f-8960-3c9ecae4db49.png">


