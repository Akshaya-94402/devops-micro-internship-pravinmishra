# Assignment 7 — AI-Assisted AWS Security and Cost Audit

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will build a read-only Bash script that audits the AWS resources you deployed earlier this week — your S3 static site, EC2 instance(s), security groups, RDS database, and EBS volumes — for common security and cost misconfigurations.

You will then connect that script to Claude Code as a reusable `/aws-audit` skill that explains what it found and recommends a fix, without ever making the fix itself.

Finally, you will find a real misconfiguration in your own account, apply the fix yourself, and prove it worked with a second audit run.

---

# Task 1 — Confirm Your AWS Resources and Set Up Your Workspace

## Goal

Confirm your AWS CLI is authenticated and can see the S3 bucket, EC2 instance(s), and RDS instance you built earlier this week, then create a workspace folder for this assignment.

### Evidence

#### Screenshot 1 — Output of `aws s3 ls`, the EC2 instance table, and the RDS instance table (blur the Account ID if visible)

![alt text](screenshots/week-06-screenshot-78.png)

---

#### Screenshot 2 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

![alt text](screenshots/week-06-screenshot-79.png)

---

### Notes You Must Write (Very Important)

**1. Which resources from this week's earlier assignments did you see in the listings?**

I saw my AWS resources, including S3 buckets, EC2 instances, and RDS database instances, in the AWS CLI listings. These resources were created during my earlier AWS assignments.

**2. Why must you confirm your resources exist before writing an audit script against them?**

We must confirm that resources exist before writing an audit script because the script should check actual AWS resources. It helps avoid errors and ensures the audit collects correct and accurate information.

---

# Task 2 — Define Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` in your workspace that tells Claude the audit script is read-only, that it must never run a command that creates, modifies, or deletes an AWS resource, and that any remediation must be recommended, never executed automatically.

### Evidence

#### Screenshot 3 — `CLAUDE.md` open in VS Code showing all four sections

![alt text](screenshots/week-06-screenshot-80.png)

---

### Notes You Must Write (Very Important)

**1. Why should Claude never be given permission to run `revoke-security-group-ingress` itself, even if the fix is obviously correct?**

Because it changes AWS security group rules and may block legitimate users or applications. Claude should only recommend the command. A human must review and approve it before execution.

**2. Which rule prevents Claude from claiming a finding that the report does not support?**

The rule is: "Do not claim a finding unless the report contains supporting evidence."

---

# Task 3 — Plan the Audit with Claude Code

## Goal

Ask Claude Code to propose a read-only audit plan covering five checks — S3 public-access settings, security groups open to the whole internet on SSH and MySQL ports, RDS public accessibility, and EBS volume encryption — without creating or editing any file yet.

### Evidence

#### Screenshot 4 — Claude Code showing the five-check plan

![alt text](screenshots/week-06-screenshot-81.png)

---

### Notes You Must Write (Very Important)

**1. Which part of this task represents the Gather phase?**

The Gather phase is reading CLAUDE.md and collecting information about the AWS resources. Claude proposes read-only AWS CLI commands to check S3, EC2, RDS, and EBS security settings before writing any script.

**2. Did every proposed command start with `describe-`, `get-`, or `list-`? Why does that matter?**

Yes, every proposed command started with describe-, get-, or list-. These commands are used to read and collect information without changing AWS resources. This makes the audit safe because no resources are created, modified, or deleted.

---

# Task 4 — Build the AWS Audit Script

## Goal

Write a Bash script that runs the five checks from Task 3 using only read-only AWS CLI calls, writes a PASS/WARN/FAIL report to a file, and exits with a different code depending on the overall result.

Make it executable and confirm it has no syntax errors.

### Evidence

#### Screenshot 5 — Top section of `aws-audit.sh` showing the variables and the checks array

![alt text](screenshots/week-06-screenshot-82.png)

---

#### Screenshot 6 — One check function (for example `check_ssh_open_to_world`) showing the AWS CLI call and conditional

![alt text](screenshots/week-06-screenshot-83.png)

---

#### Screenshot 7 — Output of `bash -n scripts/aws-audit.sh` and `ls -l scripts/aws-audit.sh`

![alt text](screenshots/week-06-screenshot-84.png)

---

### Notes You Must Write (Very Important)

**1. What is stored in the checks array, and how does the loop use it?**

The checks array stores the names of all five audit functions. The for loop reads each function name one by one and executes it to perform the AWS security checks.

**2. Why does every AWS CLI call in this script use `--query` and `--output text` instead of parsing raw JSON?**

--query extracts only the required information from the AWS response. --output text displays the result in simple text format instead of raw JSON. This makes it easier for the Bash script to compare values and make decisions.

**3. Why does the script use different exit codes for HEALTHY, WARN, and FAIL?**

The script uses different exit codes to identify the audit result:
- 0 – HEALTHY: All checks passed.
- 1 – WARN: Some warnings were found.
- 2 – FAIL: One or more security failures were found.
Different exit codes help users and automation tools easily identify the audit result.

---

# Task 5 — Run the Baseline Audit

## Goal

Run the script against your live AWS account and capture the current state before making any changes.

### Evidence

#### Screenshot 8 — Output of `./scripts/aws-audit.sh` showing your Full Name and all five checks

![alt text](screenshots/week-06-screenshot-85.png)

---

#### Screenshot 9 — Output showing the captured exit code and final summary

![alt text](screenshots/week-06-screenshot-86.png)

---

### Notes You Must Write (Very Important)

**1. What is the overall status of your baseline audit?**

If overall status is PASS:

"The overall status of my baseline audit is PASS. All five security checks completed successfully."

**2. Did any check return FAIL or WARN? If so, which one, and what evidence did it show?**

If all checks passed:
"No checks returned FAIL or WARN. All five checks returned PASS."

If any check returned WARN or FAIL:
"The [check name] returned [WARN/FAIL]. The evidence showed [mention the reason from the audit report]."

**3. If every check passed, what does that tell you about the security posture of your account so far?**

"If every check passed, it indicates that my AWS account meets the security requirements covered by these five audit checks. However, it does not guarantee that the entire account is completely secure."

---

# Task 6 — Build and Run the /aws-audit Skill

## Goal

Turn the script into a Claude Code skill named `/aws-audit` that runs the script, reads the report, and explains every finding along with its estimated cost or security risk — with tool access restricted so it can never modify your AWS account.

### Evidence

#### Screenshot 10 — `SKILL.md` showing the frontmatter, tool restrictions, and safety rules

![alt text](screenshots/week-06-screenshot-87.png)

---

#### Screenshot 11 — `/aws-audit` output showing findings, cost/risk impact, and a recommended remediation command (or a clean report if your baseline passed everything)

![alt text](screenshots/week-06-screenshot-88.png)

---

### Notes You Must Write (Very Important)

**1. Why does this skill have Bash, Read, and Grep, but not Write?**

- Bash: Used to execute the AWS audit script.
- Read: Used to read CLAUDE.md and the audit report.
- Grep: Used to search for specific findings in files.
- Write: Not included because the skill should not create or modify files.

**2. What part is performed by Bash, and what part is performed by Claude?**

Bash: Executes the aws-audit.sh script and collects AWS security and cost-related information.

Claude: Reads the audit report, explains the findings, identifies risks, estimates cost impact, and suggests remediation commands.

**3. Why is estimating cost/risk impact something the AI adds on top of a plain PASS/FAIL script?**

- A normal script only shows whether a check passed or failed.
- It does not clearly explain the real-world impact of a problem.
- Claude explains the possible security risks and monthly cost impact.
- It also suggests commands to fix the problems, but does not execute them.

---

# Task 7 — Fix a Real Finding and Re-Verify

## Goal

Pick one real finding from your baseline report (or deliberately open a security group rule if your baseline was fully clean), apply the fix yourself in a separate terminal — scoped to your own IP address, not the whole internet — then rerun the script to prove the finding is resolved.

### Evidence

#### Screenshot 12 — Output of the `revoke-security-group-ingress` and `authorize-security-group-ingress` commands you ran yourself

![alt text](screenshots/week-06-screenshot-89.png)

---

#### Screenshot 13 — Rerun of `./scripts/aws-audit.sh` showing the finding is now PASS

![alt text](screenshots/week-06-screenshot-90.png)

---

### Notes You Must Write (Very Important)

**1. Which exact finding did you fix, and what command did you run?**

I fixed the security finding that allowed SSH access (port 22) from everyone (0.0.0.0/0). I used AWS CLI commands to revoke the open SSH rule and allow SSH access only from my public IP address (49.43.235.205/32).

Commands:

aws ec2 revoke-security-group-ingress \
  --group-id sg-07ff02e8c1f35ce85 \
  --protocol tcp --port 22 \
  --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-id sg-07ff02e8c1f35ce85 \
  --protocol tcp --port 22 \
  --cidr 49.43.235.205/32

**2. Why did you scope the new rule to your own IP address instead of leaving it open to `0.0.0.0/0`?**

I restricted SSH access to my own IP address to improve security. This prevents unauthorized users from accessing my EC2 instance through SSH. It follows the principle of least privilege.

**3. Did Claude execute the remediation command, or did you? Why does that matter?**

I reviewed Claude's recommended remediation command, but I executed the command myself using AWS CLI. This matters because I remain responsible for approving and applying changes to my AWS account. Claude provides guidance, while I control the actual action.

**4. Which phase of the Agentic Loop does the Bash script represent? Which phase does Claude's explanation represent? Which phase is you running the fix?**

Gather: The Bash audit script collects AWS security information and identifies security findings.

Explain / Plan: Claude explains the security issue and recommends a remediation.

Act: I execute the AWS CLI commands to fix the security issue.

Verify: I run the audit script again to confirm that the finding now shows PASS.

---

# LinkedIn Post (Required)

## Goal

Create a LinkedIn post including:

- What you built: a read-only AWS audit script and a Claude Code `/aws-audit` skill
- One real finding you caught and fixed in your own account
- What the workflow demonstrated: evidence gathering, AI-assisted cost/risk analysis, human-approved remediation, and reverification
- Screenshot of the finding before the fix
- Screenshot of the same check passing after the fix
- Write 4–6 lines in your own words

Suggested tags:

`#DMIByPravinMishra #AWS #AgenticAI #ClaudeCode #DevOps`

### Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://www.linkedin.com/posts/akshaya-bheemanathi-8618a2423_dmibypravinmishra-aws-agenticai-ugcPost-7536124744354582528-8RaG/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAGtzzEkBOYmQK2WIK_NOclE5XNXW4ISP3qk

---

#### Screenshot of Published LinkedIn Post

![alt text](screenshots/week-06-screenshot-91.png)

---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:

- All 13 required task screenshots
- Answers to every **Notes You Must Write** question
- `CLAUDE.md`
- `scripts/aws-audit.sh`
- `.claude/skills/aws-audit/SKILL.md`
- `reports/aws-audit-report.txt` baseline report and the reverified report from Task 7
- GitHub folder or repository URL containing the assignment files
- Your Full Name visible in the required outputs
- LinkedIn post URL
- Screenshot of the published LinkedIn post
- GitHub repository URL (containing all assignment files)

---

# Completion Checklist

- [✅] Task 1: AWS resources confirmed and workspace created (Screenshots 1–2)
- [✅] Task 2: `CLAUDE.md` created with project context and safety rules (Screenshot 3)
- [✅] Task 3: Claude produced a read-only five-check audit plan before any script existed (Screenshot 4)
- [✅] Task 4: `aws-audit.sh` built, executable, and passes `bash -n` (Screenshots 5–7)
- [✅] Task 5: Baseline audit captured and saved with Full Name visible (Screenshots 8–9)
- [✅] Task 6: `/aws-audit` skill loads and runs successfully with no Write permission (Screenshots 10–11)
- [✅] Task 7: A real finding was fixed by you and reverified as PASS (Screenshots 12–13)
- [✅] Skill never executed a remediation command
- [✅] New security group rule is scoped to your own IP, not `0.0.0.0/0`
- [✅] All 13 required task screenshots are included
- [✅] All "Notes You Must Write" questions are answered in your own words
- [✅] No AWS credentials or unblurred account IDs exposed
- [✅] LinkedIn post published and URL submitted
- [✅] GitHub repository URL included in submission
- [✅] All assignment files committed and visible in GitHub repository

---

# Final Submission

Submit your GitHub repository URL containing all assignment files, screenshots, reports, and output.

### GitHub Repository URL

Paste your GitHub repository URL here:

`Add your GitHub repository URL here`

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*