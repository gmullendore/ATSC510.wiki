The JSON error is displayed after running your program and appears where your plot would be. There will be a red hyperlink within the error. Clicking that will take you to a page about the error.

There will be three tabs on this page:

* The first tab, "JSON", will display the error itself. It will tell you what line and column in the raw data (ex. line 1, column 50777) raises the error. The column is typically the character in that line (for the previous example, the 50777th character in line 1). 
* The second tab, "Raw Data", displays the data pulled from the library. Where the error occurs should mark where there is an "NaN" entry. If unsure, you can copy and paste the raw data into a text editor and go through until you find the location of the error.
* The third tab shows extra information about the data pulled.

Known reasons why JSON error is raised:
* When requesting data from specific days of the month (ex. just the first day of each month, i.e. 1 Jan, 1 Feb, etc.), days not requested are replaced with "NaN" to fill in gaps between days requested. Programs cannot read in "NaN" without additional code to skip over these.

Known solutions to JSON error:
* When requesting data, request every day of the month (01 to 31). This will output numbers for every day. Downfalls: can make program sluggish due to there being more data; can make some plots very congested.

Untested possible solutions:
* Write code to skip over non-numerical placeholders. 