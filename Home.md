Welcome to the Project1-Part3 wiki!

# Project 1 Part 3 - S3 Website Hosting Documentation

## Creating an S3 Bucket

Log in to the AWS Management Console.

* Navigate to the S3 service.
* Click on Create Bucket.
* Bucket Name: projectpart3bigbites
* Region: Choose your preferred AWS region.
* Uncheck Block all public access to allow public access to the website.
* Click Create bucket.
<img width="1438" alt="Screenshot 2024-10-08 at 7 47 42 AM" src="https://github.com/user-attachments/assets/865db3b7-9be4-4924-ad24-c3fd366b6807">


<img width="1440" alt="Screenshot 2024-10-08 at 7 47 51 AM" src="https://github.com/user-attachments/assets/ef323d09-5de0-4a80-87ec-b105ef63d83a">


## Uploading Website Files
* Navigate to your newly created bucket (projectpart3bigbites).
* Click on the Upload button.
* Drag and drop your website files (HTML, CSS, JavaScript) or use the Add files button to select them.
* Click Upload to complete the process.

<img width="1437" alt="Screenshot 2024-10-08 at 7 55 46 AM" src="https://github.com/user-attachments/assets/4e32e84e-ecbf-4c02-9151-f68ce3eb414f">

## Configuring Static Website Hosting
* In your S3 bucket, go to the Properties tab.
* Scroll down to Static website hosting.
* Select Use this bucket to host a website.
* Enter home.html as the Index document.
* Click Save changes.

<img width="1436" alt="Screenshot 2024-10-08 at 7 56 53 AM" src="https://github.com/user-attachments/assets/9e663ba3-23a8-4407-a9c0-4457d26a44b2">

<img width="1440" alt="Screenshot 2024-10-08 at 7 57 00 AM" src="https://github.com/user-attachments/assets/92760525-12eb-458f-bda1-92306d10d48b">


## Setting Bucket Permissions
* Navigate to the Permissions tab.
* Click on Bucket Policy and add the following policy to allow public access:

`{`

  `"Version": "2012-10-17",`

  `"Statement": [`

    `{`
      `"Sid": "PublicReadGetObject",`
      `"Effect": "Allow",`
      `"Principal": "*",`
      `"Action": "s3:GetObject",`
      `"Resource": "arn:aws:s3:::projectpart3bigbites/*"`
    `}`

  `]`

`}`

Click Save to apply the policy.

<img width="1414" alt="Screenshot 2024-10-08 at 7 57 38 AM" src="https://github.com/user-attachments/assets/9cae31a2-0d66-4eea-80c8-7d3981f3bc7d">

<img width="1429" alt="Screenshot 2024-10-08 at 7 57 56 AM" src="https://github.com/user-attachments/assets/b5d5b008-b88a-4b6e-92c7-5d53a604c14f">

## Accessing Your Website

Visit the properties tab and scroll down to see Static website hosting menu. You can see url at the bottom

<img width="1430" alt="Screenshot 2024-10-08 at 7 59 02 AM" src="https://github.com/user-attachments/assets/b6b625e7-1118-4ade-b93c-86eb4f978591">

Construct the URL to access your website: `http://projectpart3bigbites.s3-website-<your-region>.amazonaws.com`
Replace `<your-region>` with the actual region of your S3 bucket.


Open the URL in a web browser to view your website. My website URL http://projectpart3bigbites.s3-website-us-east-1.amazonaws.com/Project1/home.html

<img width="1434" alt="Screenshot 2024-10-08 at 8 00 43 AM" src="https://github.com/user-attachments/assets/e2af337d-e803-4e4a-a467-604b397506a2">

## Cost Analysis

### Amazon S3 Pricing: Hosting a static website on S3 is generally cost-effective. You pay for:

* Storage used by your files.
* Data transfer costs (inbound data is free, but outbound data may incur charges).
* Requests made to retrieve your files.
* Cost Calculation:
* Estimate your expected storage size (e.g., 1 GB).
* Calculate the estimated number of requests (e.g., 10,000 GET requests).
* Review AWS Pricing Calculator for precise estimates.


# Special Issue 2: Rebooting an Instance and IP Address Change

When you reboot an EC2 instance, its public IP address changes. This can cause issues if you're running a service that needs to be accessed using a consistent URL. The following options can help resolve this:

## Solution: Elastic IP Address

### Elastic IP (EIP):

Elastic IP addresses are static IP addresses that you can associate with an EC2 instance. Unlike a standard public IP, the Elastic IP remains the same even if the instance is stopped and restarted.

**To assign an Elastic IP:**
* Go to the EC2 dashboard.
* Under Network & Security, choose Elastic IPs.
* Allocate a new Elastic IP.
* Associate it with your EC2 instance.
* Documentation link: Elastic IP Addresses.

### DNS and Route 53:

Another option is to use a domain name (DNS) service like AWS Route 53. With this, even if the public IP changes, you can configure the domain to point to the new IP dynamically.

**Steps:**

* Set up a domain in Route 53.
* Configure DNS records to point to your EC2 instance.
* Use AWS CLI or APIs to update the DNS record if the IP changes.

## ### Costs Involved:

**Elastic IP cost:** Elastic IPs are free as long as they are associated with a running instance. However, if you allocate an Elastic IP but don’t associate it with any instance, AWS charges a small fee.

**DNS via Route 53: **AWS charges for hosted zones and queries. The costs depend on how many queries are made to your DNS.

### Can This Be Done in the Learner Lab Environment?

In AWS Learner Lab environments, some functionalities such as Elastic IPs may not be fully available due to account restrictions. It’s worth checking your permissions and AWS free tier limits before proceeding.

## Video Documentation

* A YouTube video documenting the entire setup process will be created. It will include:
* A walkthrough of creating the S3 bucket.
* Uploading files.
* Configuring static website hosting.
* Accessing the final website.

Access video here: https://youtu.be/BNpjOVhNAK8

## Conclusion

This project successfully demonstrates how to host a static website using Amazon S3.
