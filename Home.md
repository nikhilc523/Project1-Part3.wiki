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
Screenshot: Bucket Creation

## Uploading Website Files
* Navigate to your newly created bucket (projectpart3bigbites).
* Click on the Upload button.
* Drag and drop your website files (HTML, CSS, JavaScript) or use the Add files button to select them.
* Click Upload to complete the process.
 Screenshot: Uploading Files

## Configuring Static Website Hosting
* In your S3 bucket, go to the Properties tab.
* Scroll down to Static website hosting.
* Select Use this bucket to host a website.
* Enter home.html as the Index document.
* Click Save changes.
Screenshot: Static Website Hosting Configuration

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

Screenshot: Bucket Policy Configuration

## Accessing Your Website

Construct the URL to access your website: `http://projectpart3bigbites.s3-website-<your-region>.amazonaws.com`
Replace `<your-region>` with the actual region of your S3 bucket.

Open the URL in a web browser to view your website.

Screenshot: Accessing the Website

Cost Analysis
Amazon S3 Pricing: Hosting a static website on S3 is generally cost-effective. You pay for:
Storage used by your files.
Data transfer costs (inbound data is free, but outbound data may incur charges).
Requests made to retrieve your files.
Cost Calculation:
Estimate your expected storage size (e.g., 1 GB).
Calculate the estimated number of requests (e.g., 10,000 GET requests).
Review AWS Pricing Calculator for precise estimates.


## Video Documentation

* * A YouTube video documenting the entire setup process will be created. It will include:
* * A walkthrough of creating the S3 bucket.
* Uploading files.
* Configuring static website hosting.
* Accessing the final website.
Insert link to YouTube video here

## Conclusion

This project successfully demonstrates how to host a static website using Amazon S3. All necessary steps have been documented for future reference and for others looking to replicate this setup.
