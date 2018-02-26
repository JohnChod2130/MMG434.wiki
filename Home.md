Welcome to the MMG434 wiki!

Let's start making a workflow to analyze our RNASeq data!

Click on the Workflow tab and add a new workflow. Name it and save it. You'll be directed to a workflow canvas. 

Recall, the steps we'll take for this first part of RNASeq analysis include: 
FastQc
Trimmomatic 
FastQc
Bowtie
HTseq

Let's begin to add to the workflow canvas. 

On the left, you'll see a tool tab consisting of various commands and packages we can add to the workflow. First step is to input the data. Click on the "Inputs" link and click on the "Input dataset collection". You'll notice this has now been added to your workflow canvas. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%209.55.19%20PM.png]]


Click on the htseq output and download the collection of files


[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%208.04.12%20PM.png]]

Do this for both the treatment and control files. These should be zipped files. 


Before we proceed, we'll need to use terminal. 

Mac users have a terminal app. This is located within Finder: Applications > Utilities > Terminal.app

Windows users need to download a terminal program. I recommend MobaXterm: [[https://mobaxterm.mobatek.net/download.html]]

Open the terminal or MobaXterm.


Within your "Download" directory, make a new directory called "Galaxy". Move the two zipped files into the Galaxy directory and then unzip the files. You should now have 10 files with the .tabular extension. 

While in the Galaxy directory, type the following command

```
### mac users
nano Galaxy_script.sh

###check text editor for windows

```

You're now editing a file using a text editor. We'll create a script to automate removal of sequences we don't want for differential gene expression analysis. Copy and paste the following into the text editor:

```
###For mac users 
for filename in *.tabular; do
        printf "%s\n" "$filename"
        sed -i '' "/EBG0000/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_16SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_23SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_5SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_tRNA/d" ./$(printf "%s\n" "$filename")
done

###For windows users 
for filename in *.tabular; do
        printf "%s\n" "$filename"
        sed -i "/EBG0000/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_16SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_23SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_5SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_tRNA/d" ./$(printf "%s\n" "$filename")
done

```

Then, to exit and save, hit the following keys

```
control + X
Y 
```

Now, copy and paste the following command: 

```
chmod 777 Galaxy_script.sh 
```

Finally, let's run the script

```
./Galaxy_script.sh
```