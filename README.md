# MCA Cloud Computing Portfolio

A simple responsive student portfolio built with HTML and CSS.

## Technologies used
- HTML: creates the content and sections of the website.
- CSS: controls colours, spacing, layout and mobile responsiveness.
- Git and GitHub: store and track the website source code.
- Amazon S3: stores the website files.
- Amazon CloudFront: delivers the website using HTTPS.

## Project architecture

Visitor's browser
      |
      v
Amazon CloudFront (HTTPS delivery)
      |
      v
Private Amazon S3 bucket (website files)

Developer workflow:
Edit HTML/CSS -> Git commit/push -> Upload updated files to S3 -> CloudFront serves the updated website.

## Files
- `index.html` - page content and sections.
- `style.css` - visual design and responsive layout.
- `README.md` - project notes.

## How to run locally
1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Open `index.html` in a browser.

## How to update the AWS-hosted website
1. Edit `index.html` or `style.css`.
2. Save the changes.
3. Upload the updated files to the root of the existing S3 bucket, replacing the old files.
4. If CloudFront still shows an older version, create an invalidation for `/*` in the CloudFront distribution.

Keep the S3 bucket private and allow CloudFront access through Origin Access Control (OAC).

## Important
Update the education, links and project descriptions if any details change. Only claim tools and project work that you can explain confidently.
