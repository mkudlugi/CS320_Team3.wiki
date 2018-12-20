Welcome to File_MasterXP!

Here, you will find user-friendly information that deals with the specifics of how to use our product and what exactly the functionality allows for.

# Set Up and Go

1. Install Node.js and npm, Flask, and MongoDB.
2. Start your Mongo server and use our script to load the JSON data in.
3. Go to `m320_flask` and use Python to run the `app.py` file to start the Flask server.
* If you want Flask to point to your local Mongo client instead of our hosted Mongo database, change the variable `client` located on the first lines of our file after imports.
4. Go to the `front_end` directory and run `npm install` and then `npm start`. This should start the app on localhost:3000.

# Features
## System Browse
When no search parameters are entered, you can freely browse the stored systems and their information, page by page. Our table will display their serial number, date, company name, and capacity (with highlighted entries for low capacity systems). You may also select one or many systems and download the raw call-home file.

You will notice a plus button for each system, under a field called "Show More", which when clicked will bring you to a page where you can view the contents of the call-home file, for fast and easy access to the data fields of this system without the need to download the file.

## System Search
When searching, the user must take note that most searches only support strict searching, meaning that the user cannot enter a partial string and expect the output to include all entries with matches that contain that partial string. As of now the only type of partial searching that is supported is that of tenants.

### Examples
When searching by tenant, the user MAY enter "h" to return systems with the tenant "hpe", or simply "hpe".

When searching by serial number, the user MAY enter "100" to return systems with serial numbers that begin with "100" but MAY NOT enter "100" to return systems with serial numbers that simply contain "100".

When searching all, the user MAY NOT enter "mad" to return systems with fields like "mad1" or "Madeline" but MAY enter "mad" to return systems with fields like "Mad Dog" or "Dog Mad".

## File Download
When browsing the list of systems, you might notice that each entry can be selected and downloaded. Clicking the download button on an entry will begin the download of the raw call-home file for further use/viewing. You may also select multiple files and download all of them.
