The [HathiTrust Research Center](http://www.hathitrust.org/htrc) published a set of JSON files for the non-Google digitized public domain volumes, aka  the HTRC Extracted Features Dataset, containing volume metadata, bag-of-words, part-of-speech information, etc. Each volume is described by a JSON file.

The JSON files are publicly available at https://sandbox.htrc.illinois.edu/HTRC-UI-Portal2/Features

The below practice shows how we can make use of the JSON files for data analysis: import the JSON files to MongoDB, and then extract statistical information about the volumes using the Aggregation functionality in MongoDB.

### Download the HTRC Extracted Feature Dataset
The data is on the page of https://sandbox.htrc.illinois.edu/HTRC-UI-Portal2/Features

I am using the sample data on the page for demo purpose, which contains 1,000 JSON files. You can also download all the data and the analysis workflow will be the same.

### Unzip the JSON files
Unzip the .tar file after downloading. In the unzipped folder, you will find the files are in *.json.bz2 format, and so we need to unzip these .bz2 files to make them plain .json files. Use the below shell script to unzip them. In a text editor save the below commands as a .sh file, e.g. unzip_jsonbz2.sh

```bash
#this decompress a bunch of json files, in a folder in a recursive way

infolder="dir_input_folder"
outfolder="dir_output_json_folder"

for zipfile in `find $infolder -name \*.json.bz2`
do
  echo "Unzipping "$zipfile
  #"basename" gets the filename given a file path
  #${zipfile%.*} removes the file's extension, i.e. the string before the last "."
  bzip2 -ckd $zipfile > $outfolder\/`basename ${zipfile%.*}`
done
```
Make sure you create the output folder before running the above script
```bash
mkdir dir_output_json_folder
```
Then run the unzip_jsonbz2.sh shell script
```
sh unzip_jsonbz2.sh
```
Now you should have a bunch of .json files in the dir_output_json_folder folder


### Import the JSON files to MongoDB
Under mongo shell, input
