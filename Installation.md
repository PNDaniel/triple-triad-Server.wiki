# Installation

You can check software version in [_package.json_](https://github.com/PNDaniel/triple_triad/blob/master/package.json).

## Steps to run locally:
* Install Git.
* Install NodeJS.
* Run ```git clone https://github.com/PNDaniel/triple_triad.git``` on Git Bash on the folder where you want to save the files.
* Run ```git checkout development``` if you want to get the code to develop.
* Change directory to the project folder with ```cd triple_triad``` (or whatever you named your folder).
* Run ```npm install``` to install all the packages required.
* Run ```npm start <port>``` or ```node src/server.js <port>``` where ```<port>``` is a valid port number.
* Going to a browser and accessing to ```localhost/api/test``` should retrieve ```Hello world from <machine>:<port>```.

Head over to the [client repo](https://github.com/PNDaniel/ttClient) and read the client installation on the Wiki.