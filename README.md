# Pet AI Backend

This repository contains the backend server for the Pet AI Face Swap Shopify website.

## Overview
The backend provides:
- Upload endpoint for pet photos
- Watermark generation (slanted domain text)
- AI image generation or placeholder simulation
- AWS S3 storage and signed URL management
- Email delivery with expiring download links
- Shopify order webhook integration

## Tech Stack
- Node.js + Express
- AWS S3 (file storage)
- Sharp (image processing / watermark)
- Nodemailer (email delivery)
- Deployed on Render

## Endpoints
- `POST /upload` → Uploads a pet photo, applies watermark, returns preview URL  
- `POST /webhook/orders/create` → Sends final download link after order completion  

## Environment Variables
| Variable | Description |
|-----------|--------------|
| PORT | Server port |
| S3_REGION | AWS region |
| S3_BUCKET | S3 bucket name |
| S3_KEY | AWS access key |
| S3_SECRET | AWS secret key |
| SMTP_HOST | Email server host |
| SMTP_PORT | Email port |
| SMTP_USER | SMTP username |
| SMTP_PASS | SMTP password |

## Deployment
Deployed via [Render](https://render.com).  
Simply connect your GitHub repo, set environment variables, and Render auto-deploys on push.

## License
MIT License
