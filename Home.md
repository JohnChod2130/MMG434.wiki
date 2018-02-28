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


Cool, let's input FastQC into the workflow. Use the search bar in the Tools tab to locate FastQC and add it to the workflow. We now need to direct the flow of the worflow. Looking at the workflow canvas, on the right side of the Input dataset collection, you'll notice a "greater than" symbol. Click on it and drag it to the first tab on FastQC as such:

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.05.33%20PM.png]]

Additionally, click on the symbol to the right of html_file under FastQC. This is a command to create output files. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.13.52%20PM.png]]

Use the tools search bar to find the remaining tools and recapitulate the workflow as shown below. Make sure you also select the appropriate output files.

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%205.05.47%20PM.png]]

Notice: 
1. The two input files for Bowtie and HTSeq are files provided to you. These are "Input dataset" commands under "Inputs" in the toolbar. They were renamed under "Label" in the Details window on the right:

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.26.46%20PM.png]]

2. Your default Bowtie2 may not have the option for "mapping_stats" output. If that's the case, click on the Bowtie2 program and select the latest version under Details. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.31.46%20PM.png]]

Also, make sure the select Single-end for library type under details for Bowtie2. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%205.17.03%20PM.png]]

And select, "Use a genome from the history and build index", so that you can input your own reference genome:

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%205.17.17%20PM.png]]

Alright, almost ready to run! Let's save our workflow. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.41.55%20PM.png]]

Return to the Workflow tab. Before we start, we need to create a collection of input files. On your history tab on the right, locate the 10 fastq files. Click on the icon that looks like a checkmarked box. Select the 10 files and then click on For all selected ... Build Dataset List. Provide a name and create the list.

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.46.33%20PM.png]]

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.57.02%20PM.png]]

A new data file should appear in your history which is now a collection of all ten data files. 

Return to your Workflow tab and let's begin analysis!!!

Click on your workflow icon and click Run 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.52.25%20PM.png]]

You'll now be able to make sure the correct files are selected and review parameters before running the analysis. 

- If you want, you can write the output to a new history so that files don't pile up in one history. 
- Make sure the input dataset collection file is the collection of 10 files you just created. 
- Make sure the reference genome has a .ga extension and the annotation genome has a .gtf extension

Review parameters if you want and then Run Workflow. 
[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2010.59.31%20PM.png]]

The status of the analysis can be viewed by looking under the history tab. 






Click on the htseq output and download the collection of files


[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%208.04.12%20PM.png]]

This should be a zipped file. 


Before we proceed, we'll need to use terminal.

###If you are a Mac User, follow from here:  

Mac users have a terminal app. This is located within Finder: Applications > Utilities > Terminal.app

Drag the Terminal app to your dock so it's easier to access. 

Windows users need to download a terminal program. I recommend MobaXterm: [[https://mobaxterm.mobatek.net/download.html]]

Download the "installer edition" for MobaXterm. Open MobaXterm and "Start local terminal" 

You may be prompted to download the CygUtils plugin. Download it and then move the plugin into the same directory where your MobaXterm executable it located. 

Open the terminal (Mac) or MobaXterm (Windows).

###Windows users only 

Type on the command line: 

```
###Note that these need to be backwards slashes
cd C:\\
```

Also open the GUI to look at your directories (aka folders)- Finder (Mac) and File Explorer (Windows).

Using the GUI, navigate to the "Download" directory and within it, make a new directory called "Galaxy". Move the zipped file into the Galaxy directory and then unzip the file. You should now have 10 files with the .tabular extension. 

Mac users can double click the file and unzip the files. Windows users, download an unzipping application ([[http://www.7-zip.org/]] or we can unzip using mobaXterm (see below). 

Right click on one of these files and click on "Get Info". For windows users, right click and then click on "Properties".

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2011.23.24%20PM.png]]

When a new window opens, locate the complete path to the Galaxy directory (highlighted in blue). Copy this complete path. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2011.25.43%20PM.png]]

Now, switch back to using terminal (Mac) or mobaXterm (Windows) 

You'll need to navigate to the Galaxy directory. This is where you'll need the copied path from before. Perform the following command in terminal

```
cd /path/to/the/Galaxy/directory

#using my path

cd /Users/JohnChod2130/Downloads/Galaxy

```
###Windows users

This initially won't work: For example, after trying: 

```
cd C:\Users\JohnChod2130\Downloads\Galaxy
``` 
You'll receive an error: No such file or directory 
Scroll up one time to show the command, again. Now, change all the backward slashes to forward slashes and hit enter.

```
cd C:/Users/JohnChod2130/Downloads/Galaxy
```
This should work. 

To make sure you are in the correct directory. Type 

```
ls
```
This lists all files/directories in your current directory. Also try 

```
pwd
```
This prints working directory. Make sure the path ends in the Galaxy directory. 
 

For windows users: If you are in the Galaxy directory and moved your zipped file to this directory let's unzip the file. Perform the following commands 

```
gzip -d "name of tgz zipped file"

###For example, let's say your file was names htseq_output.tgz

gzip -d htseq_output.tgz

###Output should be htseq_output.tar

tar xvf "name of tar file"

###For example, using output example above

tar xvf htseq_output.tar

```
This has now created a new directory within the Galaxy directory. Navigate into that directory as such: 

```
cd "name_of_directory"

###Using the example above

cd htseq_output

```

Within this new directory within the Galaxy directory, type the following command

```
### mac users
nano Galaxy_script.sh

###check text editor for windows

vim Galaxy_script.sh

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
```
Then, to exit and save, hit the following keys in sequence
```
control + X
Y 
```

```
###For windows users 

###First type 
:set paste

###Hit "enter". This allows you to copy and paste from other sources with auto-indentation

###Now type
i

###This allows you to begin inserting text

###Then copy and paste the code below

for filename in *.tabular; do
        printf "%s\n" "$filename"
        sed -i "/EBG0000/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_16SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_23SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_5SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_tRNA/d" ./$(printf "%s\n" "$filename")
done

###Then, to save and exit, press
esc
###And finally
:x

```

Now, copy and paste the following command: 

```
chmod 777 Galaxy_script.sh 
```

Finally, let's run the script

```
./Galaxy_script.sh
```

###If you are a Windows user, follow from here: 

Mac users have a terminal app. This is located within Finder: Applications > Utilities > Terminal.app

Drag the Terminal app to your dock so it's easier to access. 

Windows users need to download a terminal program. I recommend MobaXterm: [[https://mobaxterm.mobatek.net/download.html]]

Download the "installer edition" for MobaXterm. Open MobaXterm and "Start local terminal" 

You may be prompted to download the CygUtils plugin. Download it and then move the plugin into the same directory where your MobaXterm executable it located. 

Open the terminal (Mac) or MobaXterm (Windows).

###Windows users only 

Type on the command line: 

```
###Note that these need to be backwards slashes
cd C:\\
```

Also open the GUI to look at your directories (aka folders)- Finder (Mac) and File Explorer (Windows).

Using the GUI, navigate to the "Download" directory and within it, make a new directory called "Galaxy". Move the zipped file into the Galaxy directory and then unzip the file. You should now have 10 files with the .tabular extension. 

Mac users can double click the file and unzip the files. Windows users, download an unzipping application ([[http://www.7-zip.org/]] or we can unzip using mobaXterm (see below). 

Right click on one of these files and click on "Get Info". For windows users, right click and then click on "Properties".

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2011.23.24%20PM.png]]

When a new window opens, locate the complete path to the Galaxy directory (highlighted in blue). Copy this complete path. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-25%20at%2011.25.43%20PM.png]]

Now, switch back to using terminal (Mac) or mobaXterm (Windows) 

You'll need to navigate to the Galaxy directory. This is where you'll need the copied path from before. Perform the following command in terminal

```
cd /path/to/the/Galaxy/directory

#using my path

cd /Users/JohnChod2130/Downloads/Galaxy

```
###Windows users

This initially won't work: For example, after trying: 

```
cd C:\Users\JohnChod2130\Downloads\Galaxy
``` 
You'll receive an error: No such file or directory 
Scroll up one time to show the command, again. Now, change all the backward slashes to forward slashes and hit enter.

```
cd C:/Users/JohnChod2130/Downloads/Galaxy
```
This should work. 

To make sure you are in the correct directory. Type 

```
ls
```
This lists all files/directories in your current directory. Also try 

```
pwd
```
This prints working directory. Make sure the path ends in the Galaxy directory. 
 

For windows users: If you are in the Galaxy directory and moved your zipped file to this directory let's unzip the file. Perform the following commands 

```
gzip -d "name of tgz zipped file"

###For example, let's say your file was names htseq_output.tgz

gzip -d htseq_output.tgz

###Output should be htseq_output.tar

tar xvf "name of tar file"

###For example, using output example above

tar xvf htseq_output.tar

```
This has now created a new directory within the Galaxy directory. Navigate into that directory as such: 

```
cd "name_of_directory"

###Using the example above

cd htseq_output

```

Within this new directory within the Galaxy directory, type the following command

```
### mac users
nano Galaxy_script.sh

###check text editor for windows

vim Galaxy_script.sh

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
```
Then, to exit and save, hit the following keys in sequence
```
control + X
Y 
```

```
###For windows users 

###First type 
:set paste

###Hit "enter". This allows you to copy and paste from other sources with auto-indentation

###Now type
i

###This allows you to begin inserting text

###Then copy and paste the code below

for filename in *.tabular; do
        printf "%s\n" "$filename"
        sed -i "/EBG0000/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_16SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_23SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_5SrRNA/d" ./$(printf "%s\n" "$filename")
        sed -i "/LAR_tRNA/d" ./$(printf "%s\n" "$filename")
done

###Then, to save and exit, press
esc
###And finally
:x

```

Now, copy and paste the following command: 

```
chmod 777 Galaxy_script.sh 
```

Finally, let's run the script

```
./Galaxy_script.sh
```



******### Mac and Windows users continue from here. ** ****


What is this script doing? This script goes through each file and removes 16s, 23s, 5s, and EGB (illumina internal control) sequences. We could have went through the laborious task of manually opening each file and removing the sequences, but what if you had 100 files to compare? You can see why automation makes sense. 

Now, we need to upload these files back to Galaxy. 

Return to the Galaxy interface and in the History tab, click on History options > Create new

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%209.30.09%20PM.png]]
[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%209.53.40%20PM.png]]

A new screen will pop up and "Choose local file"

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%209.54.50%20PM.png]]

Navigate to the directory containing your .tabular files and select all ten. Make sure all ten files have been selected and then hit start. 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%209.56.02%20PM.png]]

You can now close that screen and look at the new history tab. When all files have been uploaded successfully, they will be  green.

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%209.57.08%20PM.png]]

As we did before, we need to make two data set collections- one for control and one for treatment (look earlier in the workflow if you need a refresher on creating data set collections). 

For this particular experiment
Controls
1) 4_GCCAAT_L008_R1_001.fastq.tabular
2) 6_CTTGTA_L008_R1_001.fastq.tabular
3) 1_CGATGT_L008_R1_001.fastq.tabular
4) 11_GTCCGC_L008_R1_001.fastq.tabular
5) 15_ACTTGA_L008_R1_001.fastq.tabular

Treatments
1) 9_ATGTCA_L008_R1_001.fastq.tabular
2) 2_TGACCA_L008_R1_001.fastq.tabular
3) 5_CAGATC_L008_R1_001.fastq.tabular
4) 7_AGTCAA_L008_R1_001.fastq.tabular
5) 13_ATCAGG_L008_R1_001.fastq.tabular

Go back to workflows and create a new workflow. Name it DESeq_on_HTseq_output. 

For this workflow, add two input dataset collections and DESeq2

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%2010.18.21%20PM.png]]

Make sure factor 1 is the treatment and factor 2 is the control. The first factor is considered the primary factor that affect gene expression.

Under Details for DESeq2 on the right side, you need to fill in the following information (Factor Name, Factor 1 label , and Factor 2 label): 

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%2011.08.57%20PM.png]]
 
Save the workflow and let's run it. 

Return to your workflows and run the new workflow you just made. 

Make sure Input 1 is the treatment and Input 2 is the control

[[https://github.com/JohnChod2130/MMG434/blob/master/Images/Screen%20Shot%202018-02-26%20at%2010.50.46%20PM.png]]

