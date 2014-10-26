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
Make sure you create the output folder before running the above script. In a terminal, input
```sh
mkdir dir_output_json_folder
```
Then run the unzip_jsonbz2.sh shell script
```sh
sh unzip_jsonbz2.sh
```
Now you should have a bunch of .json files in the dir_output_json_folder folder


### Import the JSON files to MongoDB
We also use a shell script to do this. Save the below shell script as an .sh file, e.g. import-json-to-mongodb.sh
```bash
jsonfolder="dir_output_json_folder"

ls $jsonfolder -1 *.json | sed 's/.json$//' | while read book; do 
    mongoimport --db htrcfeatures --collection sample --file $jsonfolder\/$book.json; 
done
```
The above transcript loops through the folder of the JSON files, and import each JSON file to the the "sample" collection of the "htrcfeatures" database. <br>

Run the shell script in the terminal
```bash
sh import-json-to-mongodb.sh
```

### Performing Aggregation in MongoDB
Now we have all the volume JSON files in the "sample" collection in MongoDB (database=htrcfeatures), and we can run some aggregation to get statistical information of the volumes.

First, let's get count of English books in the collection. In mongo shell, input
```bash
db.sample.find(
... {"metadata.language":"eng"}
... ).count()
```

Count number by languages, using the group() function. In mongo shell, input
```bash
db.sample.group(
 {
   key: {"metadata.language":1},
   reduce:function(curr,result) {
     result.count++;
   },
   initial:{count:0}
 }
)
```

Count number by language and pubDate fields. Input the command below in mongo shell
```bash
db.sample.group(
 {
   key: {"metadata.language":1, "metadata.pubDate":1},
   reduce:function(curr,result) {
     result.count++;
   },
   initial:{count:0}
 }
)
```
### Export Query Result
Note all the aggregation results are in JSON format. You can export .csv output by using the mongoexport command in a terminal
```bash
mongoexport --db htrcfeatures --collection sample --csv --fields "metadata.language","metadata.pubDate", --out country-lang.csv 
```
This will export language and pubDate fields of the .json files in the "sample" collection, to a CSV file.
