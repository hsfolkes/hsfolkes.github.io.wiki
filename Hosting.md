## Static Method
Initially we used Github pages and Namecheap were used to host the website. 

**Github Pages**   
In order to host on github pages, we created our repository and named it according to the username.github.io standard, which in our case is hsfolkes.github.io. We cloned the repository onto our local machine. Then, we added and committed the necessary html and css files and images into a dev branch. After ensuring all the files worked properly, we pushed these changes to the master branch in our repository.

**Namecheap**  
The following steps were completed to link a URL to the Github pages.  
1. The domain [theperiodicelementsofcomputing.me](http://theperiodicelementsofcomputing.me/) was reserved through Namecheap for free using a utexas.edu email address.  
2. Afterwards, a new file was created and committed in the Github repo called CNAME. The domain name was included in CNAME.  
3. In the dashboard of our Namecheap account, we hovered over the house icon and clicked on Advanced DNS options. 
4. We edited 3 different records:
The first two were "A Record" records with "@" for Host and IP addresses of 192.30.252.153 and 192.30.252.154, respectively. The final record was a "CNAME Record" with Host set to "www" and the IP Address set to the "hsfolkes.github.io."

## Dynamic Method
We updated our hosting method by implementing Digital Ocean and Flask. 

**Digital Ocean**  
Setting up Account & Droplet  
After creating an account on Digital Ocean and entering the Student Developer promo code, a new Droplet was created. 
Afterwards, we received an email with the Droplet Name, IP address, username, and default password. After receiving this email, we logged into our Droplet using the ssh and changed the password to one of our choosing. We then updated and installed apache, Web Server Gateway Interface (WSGI) and enabled mod_wsgi. 

Create & Download a Flask Application  
At this point a Flask application was created. Instructions on how this was done can be seen below in the Flask section. We cloned our Github repository after ensuring we moved to the /var/www/directory. We then moved into our project directory and set up a virtual environment using pip install. 

Flask and the necessary python packages were installed. Then installation was tested by running python app.py within the virtual environment. Our main project folder was then made a module for a later setup.  

Configure and Enable a New Virtual Host  
In the droplet terminal the following script was entered: sudo nano /etc/apache2/sites-available/cs329e-idb.conf

**Flask**  
Stuff.  

Users can now visit [theperiodicelementsofcomputing.me](http://theperiodicelementsofcomputing.me/).