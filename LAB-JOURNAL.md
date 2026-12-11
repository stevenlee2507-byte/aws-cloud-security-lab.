12/10/26

Today I started my first cloud security home lab, which is basically building my own AWS account and locking it down the way a real company would before anyone is allowed to build anything in it. The first thing I did was create the AWS account, and the email and password I signed up with is called the root user. Root is the most powerful login in the whole account  and IAM policies can't even limit it. So if someone ever got into root, it's game over. 

Because of that, the very first thing I did after signing in was set up MFA on root. For my MFA I used my fingerprint as my MFA passkey. This way my physical presence is a must to access my AWS console. 

Then I made my GitHub repo for the lab, aws-cloud-security-lab, and started a README and a LAB-JOURNAL.md so everything I do gets written down from day one.

![Root MFA assigned](screenshots/s1-01-root-mfa.png)
![New repo](screenshots/s1-02-new-repo.png)
