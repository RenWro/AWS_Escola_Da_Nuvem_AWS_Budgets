# AWS_Escola_Da_Nuvem_Automating_EC2_Termination

## 🧩 Lab – Automating EC2 Instance Termination with AWS

This lab focuses on creating and managing IAM policies and Lambda functions on AWS, with an emphasis on automation and integration between services. The goal is to allow EC2 instances to be automatically terminated through an EventBridge trigger.

---

## 🎯 Lab Objectives

This lab teaches you how to:

- Create an IAM policy that allows EC2 instances to be terminated  
- Create and configure a Lambda function using Python  
- Attach the IAM policy to the Lambda execution role  
- Configure an EventBridge trigger to execute the Lambda function automatically  
- Adjust the Lambda timeout and runtime handler  

---

## 🚀 Steps to Complete the Lab

1. Create an IAM policy that permits terminating EC2 instances  
2. Create an IAM role for Lambda  
3. Attach the IAM policy to the Lambda role  
4. Create a Lambda function using Python  
5. Configure the Lambda handler  
6. Set the timeout to 10 seconds  
7. Create an EventBridge scheduled rule  
8. Test the automation by creating an EC2 instance  
9. Delete all created resources after the lab  

---

## 🏗️ Architecture

### Architecture Overview

![Architecture 1](https://github.com/user-attachments/assets/ff37c117-4794-4ec1-a9d4-08e1aa9c0190)

![Architecture 2](https://github.com/user-attachments/assets/d9144101-a8c5-4788-9a64-f3461c1144d0)

![Architecture 3](https://github.com/user-attachments/assets/dcaa2e2f-f764-4d01-87b6-1520ed24a070)

![Architecture 4](https://github.com/user-attachments/assets/47ec8146-198d-4187-a35a-afae934ce776)

![Architecture 5](https://github.com/user-attachments/assets/06e1f262-cc4f-48f0-9aed-3f0f80696326)

![Architecture 6](https://github.com/user-attachments/assets/30666c7d-d5c8-4a02-b3f5-73a3b25ef3d8)

![Architecture 7](https://github.com/user-attachments/assets/0701caa3-e64c-43ed-8480-732e5599c1c4)
