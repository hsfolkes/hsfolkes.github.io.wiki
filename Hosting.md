## Static Method
Initially we used Github pages and Namecheap were used to host the website. 

### Github Pages   
In order to host on github pages, we created our repository and named it according to the username.github.io standard, which in our case is hsfolkes.github.io. We cloned the repository onto our local machine. Then, we added and committed the necessary html and css files and images into a dev branch. After ensuring all the files worked properly, we pushed these changes to the master branch in our repository.

### Namecheap      
The following steps were completed to link a URL to the Github pages.  
1. The domain [theperiodicelementsofcomputing.me](http://theperiodicelementsofcomputing.me/) was reserved through Namecheap for free using a utexas.edu email address.  
2. Afterwards, a new file was created and committed in the Github repo called CNAME. The domain name was included in CNAME.  
3. In the dashboard of our Namecheap account, we hovered over the house icon and clicked on Advanced DNS options. 
4. We edited 3 different records:
The first two were "A Record" records with "@" for Host and IP addresses of 192.30.252.153 and 192.30.252.154, respectively. The final record was a "CNAME Record" with Host set to "www" and the IP Address set to the "hsfolkes.github.io."

## Dynamic Method
We updated our hosting method by implementing Digital Ocean and Flask. 

### Digital Ocean  
**Setting up Account & Droplet**  
After creating an account on Digital Ocean and entering the Student Developer promo code, a new Droplet was created. 
Afterwards, we were given an IP address, username, and default password. We were then able to change the password to one of our choosing. We then updated and installed apache, Web Server Gateway Interface (WSGI) and enabled mod_wsgi. 

**Create & Download a Flask Application**  
At this point a Flask application was created. Instructions on how this was done can be seen below in the Flask section. We cloned our Github repository after ensuring we moved to the /var/www/directory and then moved into our project directory. We then set up a virtual environment. 

Flask and the necessary python packages were installed. Then installation was tested by running python app.py within the virtual environment. Our main project folder was then made a module for a later setup.  

**Configure and Enable a New Virtual Host**  
We configured the virtual host after altering the code in the configuring file and enabled the virtual host. The appropriate wsgi files were then created and the app.py file was updated. To ensure that everything is working as it should, the virtual environment was enabled and the python app.py file was ran. 

### Flask   
**Restructure Github Repository**  
First, we ensured that we had a directory for templates, which includes HTML pages, and a directory for static content, which includes CSS, images, and JavaScript files. Additionally, the app.py file is located in the root project folder.  

**Creating and Activating a Virtual Environment**  
A virtual environment was creating using python. A folder named v/env was created in the project directory. The virtual environment was then activated using the terminal. 

**Running Flask**  
Now we were able to install the appropriate python packages and flask. The python app.py file was ran. At this point, we ensured that any links in the HTML pages were structured using basic Flask routing. 

Users can now visit [theperiodicelementsofcomputing.me](http://theperiodicelementsofcomputing.me/).