<h1 align="center">
  <br>
  <a><img src="./My_Website/img/LicensePlateLogo_Black.png" alt="Logo" width="200"></a>
  <br>
  <h3 align="center">License_Plate_Detection_using_AWS</h3>
</h1>
<p align="center">My graduation project, making license plate detection website using AWS services</p>

![Capture2.png](./img/Screenshot.png)

## Demo
* Video: https://youtu.be/u93_ozLqg-s 
* Website: http://license-plate-bucket-mntri.s3-website-ap-southeast-2.amazonaws.com/

## Diagram
![Diagram.png](./img/Diagram.png)
### 1. Load Static Website
1. **User Requests Web App** – The User / Camera accesses the application via `Amazon CloudFront` (for fast content delivery).
2. **Fetch Web Assets** – `Amazon CloudFront` retrieves the static website files from `Amazon S3 (Static Web)` and serves them back to the user.

### 2. Upload & License Plate Recognition
3. **Auth & Request Upload URL** – The client sends a request to `Amazon API Gateway` to authenticate and ask for an upload link.
4. **Generate Presigned URL** – `Amazon API Gateway` triggers `AWS Lambda (Auth / Presigned URL)`, which generates a secure, temporary presigned URL and returns it to the user.
5. **Direct Upload (Presigned URL)** – The User / Camera uploads the image directly to `Amazon S3 (Image Bucket)` using the presigned URL (bypassing API Gateway). *(Note: S3 includes a Lifecycle Policy to archive or delete old images).*
6. **S3 Event to Queue** – Once the image is uploaded, `Amazon S3` triggers an S3 Event notification and sends a message to `Amazon SQS` *(backed by a Dead-Letter Queue (DLQ) for failed messages)*.
7. **Process Message** – `AWS Lambda (Processor)` polls and consumes the message from `Amazon SQS`.
8. **Detect License Plate Text** – The Processor Lambda sends the image reference to `Amazon Rekognition` to detect and extract the license plate text.
9. **Store Plate Data** – `AWS Lambda (Processor)` saves the extracted license plate data and metadata into `Amazon DynamoDB` for storage and future querying.

*(Note: All services are monitored via **Amazon CloudWatch** for logs and alarms).*


> **Read More:**
> [Build Your Own Face Recognition Service Using Amazon Rekognition](https://aws.amazon.com/blogs/machine-learning/build-your-own-face-recognition-service-using-amazon-rekognition/) ; 
> [Fast and Cost-Effective Image Manipulation with Serverless Image Handler](https://aws.amazon.com/blogs/architecture/fast-and-cost-effective-image-manipulation-with-serverless-image-handler/)

## Contact
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://www.facebook.com/minhtri.nguyenngoc.3572)
[![Threads](https://img.shields.io/badge/Threads-000000?logo=Threads&logoColor=white)](#)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?logo=X&logoColor=white)](https://x.com/MnTrinfs)
[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?logo=linkedin-white&logoColor=fff)](https://www.linkedin.com/in/nguynngcminhtr7)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://www.youtube.com/@davidnguyen7897)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?logo=gmail&logoColor=white)](mailto:bthong45@gmail.com)
