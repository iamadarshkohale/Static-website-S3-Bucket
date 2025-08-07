# AWS-S3-WebDeploy

### Introduction:

Hosting a static website using Amazon S3 (Simple Storage Service) is one of the easiest and most cost-effective ways to publish a website on the internet. A static website contains web pages with fixed content, typically built using HTML, CSS, and JavaScript, without any server-side processing.

Amazon S3 provides a highly available, durable, and scalable infrastructure to store and serve static content. By enabling static website hosting on an S3 bucket, you can make your site accessible from anywhere via a public endpoint — without the need to manage servers or backend logic.

### Architecture:

![img](./img/S3bucketstaticwebsite.drawio.png)

### Prerequisites:

* An AWS account with access to the AWS Management Console

* A static website project (HTML, CSS, JavaScript files)

* A modern web browser to test your website after deployment

### Note:

We will need a free html template for our deployment or else we can create by our own.

In this project I have deployed using free template from browser.Link is below-

https://templatemo.com/tm-589-lugx-gaming

### Step-by-step guide:

### Step-1:
 Create an S3 Bucket
- Go to S3 service in AWS
- Create bucket
- Give a unique name (e.g. aws-b5-staticwebsite-bucket)

![img](./img/create%20bucket.png)

### Step-2:
Upload objects i.e files and folders both which were downloaded from the given url or of yours created.

![img](./img/upload%20object.png)

we have to add both files and folders seperately.

### Step-3:
Now after uploading of objects we weill need to do some configurations.First make bucket versioning enable as it will allow bucket to upload new/updated files in bucket.

![img](./img/versioning.png)

### Step-4:
Now make public access option enable as it will allow users to access the website over internet.

![img](./img/public%20access.png)

### Step-4:
Now make ACL(access control list)enable which will enable our objects to make it public-acl and it should be limited to bucket owner only.

![img](./img/acl.png)

### Step-5:
Again head to object panel and select all objects to make it public using acl.

![img](./img/object%20acl.png)

### Step-6:
Now in properties our last step is to enable static website hosting.

![img](./img/staic%20website%20edit.png)

### Step-7:
Copy the bucket website endpoint provided by S3 and check your website on web browser.

![img](./img/static%20website%20endpoint.png)

### Step-8:
Final ouput -

![img](./img/Output.png)

### Summary:
This project demonstrates how to deploy a static website using Amazon S3, a reliable and cost-effective solution provided by AWS for hosting web content. By creating an S3 bucket, uploading website files, enabling static website hosting, and configuring public access permissions, your site can be accessed globally via a unique S3 endpoint.