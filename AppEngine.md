We will assume that you already know how to create and deploy an app on App Engine. [See instructions] (https://cloud.google.com/appengine/) for help.

* Design your web site as per the documentation using a Jekyll server.

* When you are ready to deploy on App Engine, you will need to do the following:
* Add a app.yaml in /_site/: You could used the one below if your web site is at the root of your domain. It might need to be edited to match your setup, the minimum would be add your application ID. You can use the GoogleAppEngineLauncher to test it locally and make sure all the URL/files are accessible with your app.yaml.
* Deploy the content of /_site/ by using either the GoogleAppEngineLauncher, the command line tools or even better using the new Code repository, Release Pipeline, Git (or github/Bitbucket). [See Instructions](https://cloud.google.com/tools/repo/cloud-repositories).

Once the process is setup, each time you do changes to the Zeppelin template, you will need to deploy to App Engine. This is why it is easier to use a Release Pipeline, t also make it possible to have members of your team contributing.

app.yaml:

application: your-project-ID  
version: 1  
runtime: ph  
papi_version: 1  
threadsafe: yes  

handlers:  
- url: /favicon.ico  
  static_files: img/favicon.ico  
  upload: img/favicon\.ico  
  
- url: /blog/(.+)  
  static_files: blog/\1/index.html  
  upload: blog/\1/index.html  
  
- url: /(.+)/  
  static_files: \1/index.html  
  upload: \1/index.html  
  
- url: /  
  static_files: index.html  
  upload: index.html  
  
- url: /(.+)  
  static_files: \1  
  upload: (.+)  
  
