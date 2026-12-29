<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Encrypt Data with AWS KMS

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-kms)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

Giving someone access to a database often means they can read everything in it, including sensitive information they don't need. This training project used encryption in Amazon Web Services (AWS) to add a second layer of protection, so that database access alone isn't enough to read the data.

I encrypted a cloud database with a key that I created and controlled, then tested it with a separate user account. That account had full database permissions but no permission to use the key, and it was denied when it tried to view the records. After I gave the account access to the key, it could read the same records.

The test showed that controlling the key controls who can read the data, even when database permissions are too broad. For a live system, I would give each user only the database and key permissions they need, review that access regularly, and monitor how the key is used.

Tools: AWS KMS, DynamoDB, IAM

---
![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_w0x1y2z3)

---

## Introducing Today's Project!

In this project, I will demonstrate how the AWS Key Management Service (KMS) works to secure data and resources through encryption. By encrypting sensitive information with KMS, we ensure that only authorized users can access and decrypt it. Protecting resources in this way is essential to prevent misuse, unauthorized access, and malicious activity. This project highlights the importance of encryption as a core layer of cloud security.

### Tools and concepts

In this project, I learned several key AWS services and concepts:

AWS Key Management Service (KMS): How to create, manage, and use customer-managed encryption keys to secure sensitive data.

DynamoDB: How to create a fully managed NoSQL database and encrypt data at rest using a KMS key.

Encryption: The difference between symmetric and asymmetric encryption, and how encryption protects data even if resources are compromised.

IAM Users and Policies: How to create users, assign permissions, and control access to both AWS resources and KMS keys.

Access Control & Security: How key policies and IAM policies work together to enforce fine-grained permissions for encrypted data.

Transparent Data Encryption: How DynamoDB automatically decrypts data for authorized users, allowing secure and seamless access.

Testing & Validation: How to verify that encryption is correctly applied by using a test user without KMS permissions and observing access denial.



### Project reflection

This project took approximately 2–3 hours to complete. Most of the time was spent familiarizing myself with AWS KMS, creating the encryption key, setting up the DynamoDB table, adding and verifying data, and testing access with the IAM test user. The hands-on steps, combined with understanding key concepts like encryption, key policies, and access control, made the project both practical and informative.

I chose to do this project today because I wanted hands-on experience with AWS KMS and DynamoDB encryption to better understand how to secure sensitive data in a cloud environment. Something that would make learning with NextWork even better is having more step-by-step guided examples alongside the low-touch challenges, so learners can both explore independently and confirm they are following best practices.

---

## Encryption and KMS

Encryption is the process of securing sensitive information by converting readable data (plaintext) into an unreadable format (ciphertext). This is achieved through an encryption algorithm, which uses a key to transform the plain text into scrambled data that cannot be understood without the correct decryption key.

AWS Key Management Service (KMS) is a secure vault for creating, storing, and managing encryption keys used to encrypt and decrypt data. A Key Management System is important because it centralizes all encryption keys in one place, making it easier to control what data is encrypted and who has access to those keys. This ensures stronger security, simplified management, and compliance with data protection requirements.

Encryption keys are broadly categorized into two:1 symmetric and asymmetric.

In this project, I set up a symmetric key because it uses the same key for both encryption and decryption. This makes it faster and more efficient for securing large amounts of data, such as the DynamoDB table in our setup. In contrast, asymmetric keys use a public–private key pair and are better suited for secure data sharing between multiple parties rather than bulk data encryption.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_a2b3c4d5)

---

## Encrypting Data

Amazon DynamoDB is a fully managed NoSQL database service designed for high performance and scalability. It provides low-latency access to data, supports flexible data models (key-value and document), and is serverless meaning AWS handles scaling, backups, and availability. DynamoDB also integrates with AWS KMS for encryption at rest and IAM for secure access control, making it ideal for applications that require both speed and security.

DynamoDB offers three main encryption options. The first option, owned by Amazon DynamoDB, means Amazon fully manages the encryption key. You cannot see or control the key, making it suitable for basic encryption needs when custom control is not required. The second option is an AWS managed key, where AWS KMS manages the key on your behalf. You can view the key and its usage, but AWS handles the management, providing more transparency and auditability than the default option. The third option is a customer-managed key (CMK), where you create and manage the key in AWS KMS. This gives you full control over who can use the key, key rotation, and access policies, making it the most secure choice for sensitive data. In this project, we use a customer-managed key to encrypt the DynamoDB table, ensuring full control over access and security.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_q8r9s0t1)

---

## Data Visibility

A KMS key manages user permissions through its key policy and optionally IAM policies. The key policy defines which users or roles can perform actions such as encrypt, decrypt, re-encrypt, or generate data keys. Only users explicitly allowed in the key policy can use the key to access encrypted data. Additionally, administrators can grant or revoke permissions at any time, controlling who can manage the key and who can access the encrypted resources. This ensures that encryption keys enforce fine-grained access control, keeping data secure even if users have access to the underlying resources like DynamoDB tables.

The table’s items are visible to me because I am an authorized user with permission to use the KMS key that encrypts the table. DynamoDB uses transparent data encryption, which automatically decrypts the data for users who have the right permissions. This ensures that authorized users can access and work with the data while keeping it secure from unauthorized access.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_c0d1e2f3)

---

## Denying Access

I set up my IAM user by creating a new user called nextwork-kms-user in the AWS IAM console. I assigned the AmazonDynamoDBFullAccess permission policy so the user could access DynamoDB. However, I did not grant this user access to the KMS key initially, which allows me to test encryption restrictions. Finally, I saved the user’s login credentials for later verification.

When I checked the DynamoDB table as an authorized user, I was able to see all the items I had added. The table displayed the data in its decrypted, readable form because I had permission to use the KMS key. However, when I logged in as the test user without KMS permissions, I received an “access denied” error when trying to view the same items. This confirmed that the KMS encryption was working correctly, allowing authorized users to access data while preventing unauthorized access.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_w0x1y2z3)

---

## EXTRA: Granting Access

I granted my test user permission to use the KMS key by modifying the key’s policy in the AWS KMS console. As the key administrator, I added the test user to the policy with permissions to encrypt, decrypt, re-encrypt, and generate data keys. Once the policy was updated, the test user was able to access and decrypt the data in the DynamoDB table, demonstrating controlled access through KMS key management.

I verified my test user’s access by logging into AWS as the test IAM user (nextwork-kms-user). First, I attempted to view the items in the encrypted DynamoDB table before granting KMS permissions and received an “access denied” error, confirming that the user could not decrypt the data. After updating the KMS key policy to grant the test user encryption and decryption permissions, I logged in again and was able to successfully view and decrypt the table items. This confirmed that the user now had the proper access and that KMS key policies effectively control permissions.

Encryption is used when you need to protect data itself, regardless of where it is stored or how it is transmitted. It ensures that even if someone bypasses other access controls, the data remains unreadable without the proper decryption key. Encryption is particularly important for sensitive information such as customer data, financial records, or intellectual property.

Other access control tools, like IAM policies, roles, or network firewalls, control who or what can access a resource but do not inherently protect the data if someone gains unauthorized access. Access control is about limiting permissions, whereas encryption is about making the data unreadable to unauthorized users.

In practice, the two are often used together: encryption protects the data itself, and access control ensures that only authorized users can use the keys to decrypt it

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-kms_feffb2fb8)

---
# Conclusion

This project showed me that access to a database and access to the data inside it can be controlled separately. The most useful evidence came from the failed test: an account with full database permissions still couldn't read the records until it was allowed to use the encryption key.

It also showed me the limits of encryption. It doesn't replace good access management, because anyone with permission to use both the database and the key can still read the data. Key permissions therefore need the same care as any other sensitive access: grant only what is needed, review it regularly and remove it when it's no longer required.

My next step would be to replace the test user's broad permissions with least-privilege policies, then use CloudTrail to monitor key activity and denied requests. This would combine prevention with detection, giving a security team both control over the data and a record of who tried to access it.


---

---
