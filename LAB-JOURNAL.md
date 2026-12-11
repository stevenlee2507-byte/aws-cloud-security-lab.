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

12/11/26

Today I did the IAM setup, which is all about not using root for normal stuff anymore. First I gave the account an alias, steven-seclab, so my sign-in link is easier to remember than a long account number. Then I set a password policy that requires long passwords with a mix of characters, so any user made in this account can't pick something weak.

After that I made a group called Admins and gave it the AdministratorAccess policy, then made my own user, steven-admin, and put it in that group. Then I set up MFA on steven-admin with a passkey too.

But unfortunately I messed up. When I tried to switch from root over to steven-admin, my browser popped up a saved passkey with a long name that had my account ID, steven-admin and the MFA device name all smushed together, and it showed up before I even got to the MFA step. At first I didn't know if I was signing into the right thing. I figured out that the name is just how the passkey gets labeled, and that I needed to go to the IAM user sign-in page with my account ID or alias, type my username and password first, and only use the passkey when it actually asks for MFA. Once I did it in that order it worked, and the top right of the console said steven-admin instead of my root email. From now on I only sign in as steven-admin where root is for emergencies only.

![Password policy](screenshots/s02-01-password-policy.png)
![steven-admin](screenshots/s02-02-steven-admin-in-admins.png)

I also started Phase 2 of my lab, which is detection. Phase 1 was locking the account down, but locking stuff down isn't enough because you also need to know when something happens in your account. The main tool for that in AWS is CloudTrail, which records basically every action anyone takes in the account. In real companies CloudTrail is the first place the security team goes when something looks off, because without it you have no idea what happened.

So I went to CloudTrail, clicked event history, and started clicking through events to see what my own activity from Phase 1 looked like. I also made a new folder in my repo called 02-detection so all of Phase 2 has its own spot.

But unfortunately, somewhere I went wrong. I was trying to look at my own sign-in, but the event I opened was actually CreateLoginProfile instead of ConsoleLogin. I didn't notice at first because it has "Login" in the name, but it's just root creating the password for steven-admin, and its event source was iam.amazonaws.com instead of signin.amazonaws.com. Once I realized it, I started using the lookup attributes filter and set it to Event name = ConsoleLogin instead of just scrolling, which is way faster and is how you'd actually search during an investigation. But even with the filter, I could only find the ConsoleLogin for my root user and not for steven-admin. Tomorrow, I will tackle why this is.

![Event history](screenshots/s04-01-event-history.png)
![Wrong event](screenshots/s04-02-wrong-event.png)

