Github pages and Namecheap were used to host the website.

**Github Pages**  

**Namecheap** 
The domain [theperiodicelementsofcomputing.me](theperiodicelementsofcomputing.me) was reserved through Namecheap.   
1. Get an account on Namecheap using your edu email. Usually you can choose your domain name first. The domain name should be like yourname.me since the .me domain is free for students with a valid edu email address. You can create your account after choosing the domain. 
 
2. After creating the domain on Namecheap, go to your Github repo, create a new file and put your domain name in it (it should just be a single line like yourname.me). Save it as CNAME and commit it to your GitHub repo.
 
3. Go to the dashboard of your Namecheap account, then you can see the list of your domain names, find the desired domain name from your Domain List, and then hover over the small house icon to reveal the Advanced DNS option and click it.
 
4.Now you’ll need to set up three different records (it's likely that these 3 records are already there, if so just edit the existing records to match the following settings):
   a. Click the Add New Record button and then select A Record from the list. You’ll then want to      enter @ for Host and 192.30.252.153 for IP Address. Leave the TTL as Automatic (use this setting for all three records.
   b. Add another new A Record with the same @ for the Host, but use 192.30.252.154 for the IP Address.
   c. Finally, add another new record, but select CNAME Record. For Host set www and for the IP Address use your username.github.io. (with trailing period).