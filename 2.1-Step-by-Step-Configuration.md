1. Download the zip file with the source code, and un-zip it into a proper location in your system.  

2. Open a command window and navigate to the location chosen in the previous step to the root folder of the project (e.g C:/Users/user/Desktop/GovernIT)  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/1.png?raw=true)   

3. Install all the required gems for the project: Run 'bundle install'  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/2.png?raw=true)  
When your bundle is complete (with all gems installed succesfully) you should see the next message to proceed:  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/3.png?raw=true)  

4. Create the database to support the application: Run 'rake db:create' or 'bundle exec rake db:create' (if the first one triggers a version conflict)  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/4.png?raw=true)  

5. Create all the required tables and database models required to support the application: Run 'rake db:migrate' or 'bundle exec rake db:migrate' (if the first one triggers a version conflict)  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/5.png?raw=true)  
For each of the tables and migrations required, you should see a message like the following:  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/6.png?raw=true)  
After 23 files succesfully migrated, you can proceed.  

6. Load the data into the database: Run 'rake db:seed' or 'bundle exec rake db:seed' (if the first one triggers a version conflict)  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/7.png?raw=true)  
Seed data to support 2 engines need to be loaded. After the progress message (and a couple of seconds) the process should finish successfully:  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/8.png?raw=true)  

7. Start using InvestIT: Run 'rails s' to start the application server and start using InvestIT in the route 'localhost:3000' in your prefered web browser.  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/9.png?raw=true)  
And in your web browser you should see the home page of InvestIT:  
![](https://github.com/governit/GovernIT/blob/master/public/GitHub%20-%20Images/10.png?raw=true)  
You are ready to use all the functionalities of GovernIT. The next pages provide [tutorial videos](https://github.com/governit/GovernIT/wiki/Tutorial-Videos) showing all of them!  

