###  **FoodApp (I'm Hungry) On-boarding Documentation**
-------------------------------------------------------

Welcome to the I'm Hungry repository. To get started, clone this repository onto your local machine. Major dependencies are only nodejs and npm. Navigate to the project directory and run npm install. This will call the Node Package Manager (npm) to scan our project's package.json file and install all npm dependencies needed.

After this the project is ready to be run. To start it, run node server.js and it will begin the project.

Connection to the Yelp API and Amazon Web Services MySQL database depends on connection keys. Please contact us for these keys if you feel you need them to complete your on-boarding task (you probably won't need them). 

On the front end we are using embeddedJS which permits templating, and we're using the SemanticUI stylesheet (https://semantic-ui.com/). All of the front-end work is located in the views subdirectory. 

If you're new to web development, the front-end is what the end-user sees. It's HTML, CSS and in-line JavaScript. 

On the back-end we're using Nodejs. The back-end links to the front end and does things like make sense of user input, mouse clicks, and page routing. The back-end also turns the gears of the website's core. For our case, it makes Yelp API calls based on user input, and spits information back out to the front-end. It also does things like handle user registration, user log-in, cookie assignment, and interact with the database. All of the back-end code can be found in server.js

If you have questions about your assigned task, reach out to us in our public Ryver channel. Good luck & happy coding!



