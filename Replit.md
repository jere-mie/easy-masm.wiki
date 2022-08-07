## Run Easy-MASM in your web browser!

Thanks to Replit.com, Easy-MASM is now fully-runnable from a web browser!  

### Instructional Video

For a detailed video on how to set up Easy-MASM on Replit, click [here](https://www.youtube.com/watch?v=x0lxJ2Yd9QM).

### Written Instructions

The written instructions to get it set up are as follows:

1. Sign up for Replit at https://replit.com and log in
2. Head to https://replit.com and log in (if you aren't already logged in)
3. Click the "+" button at the top right
4. Under "Template", Select **"Blank Repl"** and name your Repl something appropriate (for example, "Easy-MASM", or "COMP-2660"). Then hit "Create Repl"
5. Give it a minute to load up, and you should see an online editor on your screen
6. Now, go to the "console" or "shell" tab on the right, and paste in the following script:

```bash
curl -o- https://raw.githubusercontent.com/jere-mie/easy-masm/replit-install/install-replit.sh | bash
```

7. Click the green "Run" button at the top of the screen. It should take a couple of minutes for everything to finish up. After that, click "Run" once more.
8. Edit the "source.asm" file in the "src" folder, then when you're ready to run, click the "Run" button again!
9. Come back to https://replit.com to continue editing your files later!

## Running files other than source.asm

You may have noticed that you can only run the `source.asm` file in the `src` directory. Running other files is very easy, but requires a few steps:  
1. Create your new `.asm` file. For convenience, let's say it's called `"Assignment1.asm"`
    - **Note**: Make sure the file is in the `src` directory. If it isn't, the program won't run.
2. Edit the `.replit` file:
    - To view the `.replit` file, first click on the three dots at the top right of the "files" tab, then select "show hidden files". You can now select and edit the `.replit` file.
    - The `.replit` file should have a line that reads: `run = "chmod +x run.sh && ./run.sh source"`.
    - To change the program you run, simply change `source` to whatever filename you wish to run **(without the .asm at the end)**
    - So to run `Assignment1.asm`, simply change the first line of the `.replit` file to: `run = "chmod +x run.sh && ./run.sh Assignment1"`
    - **MAKE SURE** you do not include the `.asm` at the end. Notice how it says `run = "chmod +x run.sh && ./run.sh Assignment1"` instead of `Assignment1.asm`.

## WARNING - Keeping your work private on Replit

By default, every repl you make on Replit is open and viewable to the public if they have your username or the URL to your repl. For this reason, whenever you're using Replit for anything school-related, I **strongly recommend** making your username something that people won't guess, and not publicly posting the URL to any of your repls. If you do often share your work on Replit with others, it may be better to create a new account specifically for school.

If you take the proper steps (your username isn't your exact name, and you're not sharing the link to any of your work publicly) you shouldn't need to worry about your work being seen by others.