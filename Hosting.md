# Google Cloud Platform

For the hosting of our web application, we went with [Google Cloud Platform](https://cloud.google.com/) (GCP).
We went with GCP because we were impressed by the guest speakers from Google that came to UT and gave a presentation over GCP. The other option was Amazon Web Services, but we found GCP to be easier and we had a $100 coupon to start of with.

# Google App Engine vs Google Compute

GCP offers two platforms to host web applications: Google App Engine and Google Compute. Google App Engine is the PaaS (Platform as a Service) and Google Compute is the IaaS(Infrastructure as a Service). The difference between the two is simply that PaaS is very easy to set up (all you need is the code) but you don't have much control over the system, while IaaS gives you all the tools and power over the system. We went with Google App Engine as we wanted an easy and fast method to put our code onto the web.

# Setting up the App Engine Server

Setting up the App Engine server is very easy since it is a PaaS.  

First, make a Google Cloud Platform account at [Google Cloud Platform](https://cloud.google.com/).  

Once you are in the dashboard, click on the drop down menu at the top left and go to **App Engine**. Then in the middle of the dashboard, create a new project. After going through the steps of creating a new project, you now have a brand new project!.

For a python application, you must have three important files:  
**app.py** Your main python code where the main function is  
**app.yaml** The config file to run an App Engine server    
**requirements.txt** A list of modules that the App Engine server will download and install

An example **app.yaml** would look like this  
```
runtime: python  
env: flex  
entrypoint: gunicorn -b :$PORT app:app`  

runtime_config: 
    python_version: 3
```
An example **requirements.txt** might look like this
```
Flask==0.12
Flask-SQLAlchemy==2.1
gunicorn==19.6.0
PyMySQL==0.7.10
psycopg2==2.6.2
```
The next step obviously is to push your code. Click on the drop down menu again, and click on **Development**. In the Development board, click on **Repositories**. Create a new repo and make it a local Git repo.  

To push existing code, follow these terminal commands  
```
gcloud init && git config credential.helper gcloud.sh  
git remote add google \
  https://source.developers.google.com/p/YOUR-PROJECT-ID/r/YOUR-REPO-NAME
git push --all google
```
Now, click on the **Source Code** tab to see all your source code that you recently pushed. 

Next, we need to deploy our application to the web. First, you need to download the [GCP SDK](https://cloud.google.com/sdk/). This will allow you to run GCP commands from your terminal. Once you downloaded the GCP SDK and installed it, in the root directory of your project repo, run  
```
gcloud app deploy
```

This will deploy and start your web application in about ~5 minutes. Then, once it is done you can view your website by going to YOUR-PROJECT-ID.appspot.com or by doing  
```
gcloud app browse
```
to go directly to your web application.  
And that's it!