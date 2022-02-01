## Run Easy-MASM in your web browser!

Thanks to Replit.com, Easy-MASM is now fully-runnable from a web browser!  
Feel free to [watch this video](https://www.youtube.com/watch?v=Mjgqyy3IRf8) to get started!  

The written instructions to get it set up are as follows:

1. Sign up for Replit at https://replit.com
2. Download and extract [this zip file](https://github.com/jere-mie/easy-masm/releases/download/replit/easy-masm-replit.zip)
3. Head to https://replit.com and log in (if you aren't already logged in)
4. Click the "+" button at the top right
5. Under "Template", Select **"Nix (beta)"** and name your Repl something appropriate (for example, "Easy-MASM", or "COMP-2660"). Then hit "Create Repl"
6. Give it a minute to load up, and you should see an online editor on your screen
7. Now, copy the contents of the zip folder you downloaded in step 2 to the editor (you can just select all the files and folders, and drag and drop onto the left pane)
8. When prompted, hit the red "replace" button
9. Click the green "Run" button at the top of the screen. (If you run into an error, check out the troubleshooting section below)
10. It should take a couple of minutes for everything to finish up. After that, click "Run" once more.
11. Edit the "source.asm" file in the "src" folder, then when you're ready to run, click the "Run" button again!
12. Come back to https://replit.com to continue editing your files later!

## [Video Instructions](https://www.youtube.com/watch?v=Mjgqyy3IRf8)

If you prefer, you can [watch this video](https://www.youtube.com/watch?v=Mjgqyy3IRf8) to see the set up process.

## Troubleshooting

If you run into an error when hitting the "run" button that says `"sh: cowsay: command not found exit status 127"`, you probably haven't uploaded the `.replit` file.  
To fix this, simply edit the `.replit` file. Change **the first line** to be this: `run = "chmod +x run.sh && ./run.sh source"`.

## Running files other than source.asm

You may have noticed that you can only run the `source.asm` file in the `src` directory. Running other files is very easy, but requires a few steps:  
1. Create your new `.asm` file. For convenience, let's say it's called `"Assignment1.asm"`
    - **Note**: Make sure the file is in the `src` directory. If it isn't, the program won't run.
2. Edit the `.replit` file:
    - The `.replit` file should have a line that reads: `run = "chmod +x run.sh && ./run.sh source"`.
    - To change the program you run, simply change `source` to whatever filename you wish to run **(without the .asm at the end)**
    - So to run `Assignment1.asm`, simply change the first line of the `.replit` file to: `run = "chmod +x run.sh && ./run.sh Assignment1"`
    - **MAKE SURE** you do not include the `.asm` at the end. Notice how it says `run = "chmod +x run.sh && ./run.sh Assignment1"` instead of `Assignment1.asm`.