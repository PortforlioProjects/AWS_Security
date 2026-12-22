<img width="1904" height="976" alt="image" src="https://github.com/user-attachments/assets/b49edb7b-95cb-485a-a75d-04978cd6404e" /># AWS_Security

# Automated EC2 Quarantine on AWS
**Flow:** Simulated finding → EventBridge → Lambda → EC2 isolation + SNS email

## What it does
Moves an affected instance into a security group with no rules,
tags it and sends an alert.

## Limitations and next steps
- The finding was simulated; GuardDuty was not enabled
- Real use needs source `aws.guardduty` and a severity filter
- The Lambda role is too broad; limit it to least privilege
- Existing connections may survive a security group change
- Add error handling and support for multiple network interfaces

## Screenshots

EC2 - creation : **i-0322a75653df382e9**
----------------------------------------
<img width="1910" height="901" alt="image" src="https://github.com/user-attachments/assets/71ea3793-0b9d-45ce-8353-fbcc5cfbf277" />
<img width="1904" height="976" alt="image" src="https://github.com/user-attachments/assets/507f9191-61c5-4641-8711-f671d8d03694" />

Security group creation : **sg-07e91db641e41aabb**
--------------------------------------------------
<img width="1884" height="972" alt="image" src="https://github.com/user-attachments/assets/a6bb7ab3-90dc-4775-990e-21208d833190" />
<img width="1919" height="798" alt="image" src="https://github.com/user-attachments/assets/49f48858-b07b-406c-80e8-0f2061324586" />

SNS - Topic creation and subscription : **arn:aws:sns:ap-southeast-2:906581901190:security-alerts**
---------------------------------------------------------------------------------------------------
<img width="1906" height="977" alt="image" src="https://github.com/user-attachments/assets/3bef3468-84bc-478b-ae2c-d11f26f58cdf" />
<img width="1911" height="804" alt="image" src="https://github.com/user-attachments/assets/579eacce-5af4-4247-b977-712db72c04e6" />
<img width="1864" height="928" alt="image" src="https://github.com/user-attachments/assets/ee04b33e-7496-4093-a3ed-cc2d0ef03d1f" />
<img width="1194" height="639" alt="image" src="https://github.com/user-attachments/assets/dd860fd4-28c0-401e-beca-d856d2e8a438" />
<img width="1786" height="387" alt="image" src="https://github.com/user-attachments/assets/37d203ee-7467-49fe-a2f5-38d3261a871b" />
<img width="1539" height="770" alt="image" src="https://github.com/user-attachments/assets/75ac7360-7d4f-4931-b524-3930ffbc99cf" />

Lambda function configuration
-----------------------------
<img width="1549" height="962" alt="image" src="https://github.com/user-attachments/assets/b24619ee-f44f-470b-9103-0dd0b75370a2" />
<img width="1711" height="985" alt="image" src="https://github.com/user-attachments/assets/f8663985-44e1-4c59-b19d-9e41c25f733f" />
<img width="1594" height="947" alt="image" src="https://github.com/user-attachments/assets/55fab65b-4f95-4bd4-a961-56dfcd92afb3" />
Testing quarantine event
<img width="1520" height="899" alt="image" src="https://github.com/user-attachments/assets/61246b81-b519-4730-ba12-1bcc86fe8410" />
<img width="1636" height="987" alt="image" src="https://github.com/user-attachments/assets/a4823e67-9eea-4fc0-9c18-4a9194f42ca1" />
<img width="1805" height="706" alt="image" src="https://github.com/user-attachments/assets/8ad6df02-9f43-402d-97eb-1253c727c0c5" />
<img width="1638" height="765" alt="image" src="https://github.com/user-attachments/assets/79e6320a-06ac-477e-9c8f-28ce4269abff" />
<img width="1584" height="755" alt="image" src="https://github.com/user-attachments/assets/d4cdb969-8758-44f1-a296-7e8a65236054" />


EventBridge Trigger
<img width="1600" height="480" alt="image" src="https://github.com/user-attachments/assets/73e7f14d-d93b-4dc9-b2d1-b68b1c31f4d2" />
<img width="1545" height="579" alt="image" src="https://github.com/user-attachments/assets/b0b3eff3-17f6-4a21-b1ad-16396914a8c4" />
Changed security group to default - <img width="1711" height="829" alt="image" src="https://github.com/user-attachments/assets/fbc698f2-eff3-4a1b-a188-cb74c7cdcb1b" />
<img width="1589" height="714" alt="image" src="https://github.com/user-attachments/assets/01e264a3-efc4-43fe-aed5-4ca4a05e6183" />
<img width="1635" height="912" alt="image" src="https://github.com/user-attachments/assets/b19fec19-402d-4fbc-8603-2028ba9876bc" />
<img width="1600" height="749" alt="image" src="https://github.com/user-attachments/assets/3ca16a6a-fc37-43cf-a36c-687e4aed55ed" />
<img width="1652" height="851" alt="image" src="https://github.com/user-attachments/assets/c7399211-1afb-43d2-ad13-a0236082cfa1" />
<img width="1720" height="789" alt="image" src="https://github.com/user-attachments/assets/895838a5-eaee-4592-b450-0eea443301b2" />
<img width="1838" height="856" alt="image" src="https://github.com/user-attachments/assets/ceeda9b9-bd62-4458-be98-e0b181f1b20f" />
security group to quarantine - <img width="1843" height="869" alt="image" src="https://github.com/user-attachments/assets/b2219657-d5ef-4ec0-ba79-5677004af70d" />
tag - to quarantine - <img width="1897" height="796" alt="image" src="https://github.com/user-attachments/assets/00fa5594-3d37-45e3-9aeb-36f9004cf5d5" />
