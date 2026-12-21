# CloudFolio – AWS Cloud Portfolio

## Project Overview

CloudFolio is a personal portfolio website hosted on Amazon S3. It showcases my profile, technical skills, projects, and contact information.

The contact form uses AWS serverless services to receive and store visitor messages.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- AWS IAM

## AWS Architecture

1. **Amazon S3:** Hosts the static portfolio website.
2. **Amazon API Gateway:** Receives contact form requests.
3. **AWS Lambda:** Processes contact form submissions.
4. **Amazon DynamoDB:** Stores submitted contact messages.
5. **AWS IAM:** Provides the required permissions for Lambda to access DynamoDB.

## Contact Form Workflow

1. A visitor enters their name, email, and message.
2. The frontend sends the form data to API Gateway.
3. API Gateway invokes the Lambda function.
4. Lambda processes the submitted information.
5. The contact message is stored in the DynamoDB table named `contact-messages`.
6. The website displays a success message after successful submission.

## Validation and Testing

- Tested successful contact form submission.
- Verified that submitted messages were saved in DynamoDB.
- Tested required-field validation for Name.
- Tested required-field validation for Email.
- Tested required-field validation for Message.

## Learning Outcomes

Through this project, I gained practical experience with:

- Hosting static websites using Amazon S3.
- Building serverless APIs using AWS Lambda and API Gateway.
- Storing application data in Amazon DynamoDB.
- Configuring IAM permissions.
- Testing frontend form validation and backend integration.

## Project Information

**Project Name:** CloudFolio  
**Developer:** Bestha Charanya  
**Domain:** Full Stack Development and AWS Cloud Computing

