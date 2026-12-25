g Static Website on AWS S3

A simple static website hosted on Amazon S3 using static website hosting. I built this to practice S3, bucket policies, Git and GitHub.



## Live Demo
http://ik-first-web-bucket.s3-website.ap-south-1.amazonaws.com

Note: S3 website endpoints support only HTTP, not HTTPS.


## Tools Used
- Amazon S3 (static website hosting)
- S3 bucket policy
- Git and GitHub
- Linux (WSL) and vi
- HTML and CSS


## How I Built It
1. Created `index.html`, `style.css` and `error.html` in Linux (WSL)
2. Committed the files with Git and pushed them to GitHub
3. Created an S3 bucket and uploaded the files
4. Enabled static website hosting with `index.html` and `error.html`
5. Turned off Block Public Access
6. Added a bucket policy that allows `s3:GetObject` for everyone
7. Opened the website endpoint to test it




## Bucket Policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ik-first-web-bucket/*"
    }
  ]
}
```


## What I Learned
- A new S3 bucket is private by default. When I opened the website endpoint for the first time, I got 403 Forbidden.
- To make the website public, I had to turn off Block Public Access and add a bucket policy that allows s3:GetObject.
- I gave only GetObject permission, so visitors can view the files but cannot list, upload or delete anything.
- S3 website endpoints work only on HTTP. HTTPS needs another service like CloudFront.
- Because the bucket is public, I should never store secrets or personal files in it.

## Challenges I Faced
- I typed `.aws.com` instead of `.amazonaws.com` in the URL and got a DNS error. It was a typo, not an S3 problem.
- GitHub rejected my password when I tried to push. I learned that GitHub needs a Personal Access Token instead of a password.
- I forgot `git remote add origin` at first, so `git push` had no destination.

## Screenshots

### 1. Before the bucket policy (403 Forbidden)
![403 Forbidden](screenshots/1-403-forbidden.png)

### 2. Files uploaded to S3
![Files uploaded](screenshots/2-files-uploaded.png)

### 3. Live website
![Live website](screenshots/3-live-website.png)
