# ☁️ Cloud-Based Resume Hosting on AWS

A personal resume website designed and deployed using **AWS Free Tier** services — accessible globally via CloudFront CDN.

🌐 **Live Website:** [https://d1ofikcyw61h4t.cloudfront.net](https://d1ofikcyw61h4t.cloudfront.net)

---

## 📌 Project Overview

This project demonstrates how to host a static resume website on AWS cloud infrastructure using industry-standard services. The website is globally accessible, secured with IAM policies, and delivered via a Content Delivery Network (CDN).

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon S3** | Store and host static website files |
| **Amazon CloudFront** | CDN for fast global content delivery |
| **AWS IAM** | User management and access control with MFA |
| **Route 53** | DNS routing (optional step) |

---

## 🏗️ Architecture

```
User Request
     │
     ▼
CloudFront CDN  ──────────────────────────────┐
(Global Edge Locations)                        │
     │                                         │
     ▼                                         │
Amazon S3 Bucket                               │
(aditi-resume-website)                         │
     │                                         │
     ├── index.html                            │
     ├── style.css                             │
     └── resume.pdf                            │
                                               │
IAM User (resume-admin)                        │
  └── AdministratorAccess Policy               │
  └── MFA Enabled                    ──────────┘
```

---

## 📁 Project Structure

```
aws-resume-hosting/
  ├── index.html       # Main resume webpage
  ├── style.css        # Styling and layout
  ├── resume.pdf       # Downloadable resume
  └── README.md        # Project documentation
```

---

## 🚀 Deployment Steps

### Step 1 — AWS Account Setup
- Created AWS Free Tier account
- Logged into AWS Management Console

### Step 2 — IAM User Configuration
- Created IAM user: `resume-admin`
- Attached `AdministratorAccess` policy
- Enabled Multi-Factor Authentication (MFA)

### Step 3 — Resume Website Creation
- Built static website using HTML and CSS
- Files: `index.html`, `style.css`, `resume.pdf`

### Step 4 — S3 Bucket Setup
- Created S3 bucket: `aditi-resume-website`
- Enabled static website hosting
- Uploaded all website files

### Step 5 — Bucket Permissions
- Disabled "Block all public access"
- Added bucket policy for public read access:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::aditi-resume-website/*"
    }
  ]
}
```

### Step 6 — CloudFront Distribution
- Created CloudFront distribution
- Connected S3 bucket as origin
- Enabled global CDN delivery
- Distribution URL: `d1ofikcyw61h4t.cloudfront.net`

---

## ✅ Activity Outcome

- ✅ Static website deployed on AWS S3
- ✅ Website accessible globally via CloudFront CDN
- ✅ IAM user created with MFA security
- ✅ Bucket policy configured for public access
- ✅ CDN concepts implemented using CloudFront

---

## 💻 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![AWS](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

---

## 👩‍💻 Author

**Aditi V Shastry**
BE — Information Science & Engineering
Bapuji Institute of Engineering and Technology

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
