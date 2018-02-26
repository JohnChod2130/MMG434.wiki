Welcome to the MMG434 wiki!

Click on the htseq output and download the collection of files


[[https://github.com/JohnChod2130/MMG434/blob/master/Screen%20Shot%202018-02-25%20at%208.04.12%20PM.png]]

Do this for both the treatment and control files. These should be zipped files. 

Within your "Download" directory, make a new directory called "Galaxy". Move the two zipped files into the Galaxy directory and then unzip the files. You should now have 10 files with the .tabular extension. 

```
for filename in Galaxy/Samples/*.tabular; do
        printf "%s\n" "$filename"
        sed -i '' "/EBG0000/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_16SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_23SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_5SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i '' "/LAR_tRNA/d" ./$(printf "%s\n" "$filename")
done
```


