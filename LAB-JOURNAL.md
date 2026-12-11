12/10/26

Today I started my first cloud security home lab, which is basically building my own AWS account and locking it down the way a real company would before anyone is allowed to build anything in it. The first thing I did was create the AWS account, and the email and password I signed up with is called the root user. Root is the most powerful login in the whole account  and IAM policies can't even limit it. So if someone ever got into root, it's game over. 

Because of that, the very first thing I did after signing in was set up MFA on root. For my MFA I used my fingerprint as my MFA passkey. This way my physical presence is a must to access my AWS console. 

Then I made my GitHub repo for the lab, aws-cloud-security-lab, and started a README and a LAB-JOURNAL.md so everything I do gets written down from day one.

![Root MFA assigned](screenshots/s1-01-root-mfa.png)
![New repo](screenshots/s1-02-new-repo.png)

I also set up billing guardrails, which doesn’t sound like much but it's one of the most important things in AWS. It's easy to leave something running by accident and wake up to a bill, and in real companies a surprise bill can also be a sign that someone got into the account and is using it for stuff like crypto mining.

I went to Billing and Cost Management, then Budgets, and made 2 budgets. The first one was a zero spend budget, which emails me the second anything costs even a cent. The second one was a $5 monthly budget that warns me before I spend more than $5 a month. I put my email on both so the alerts actually go somewhere. Having both is kind of like having a smoke detector and a fire alarm, the zero spend one catches anything early and the $5 one is my hard line.

![Zero spend budget](screenshots/s2-01-zero-spend.png)
![$5 monthly budget](screenshots/s2-02-monthly-5.png)
