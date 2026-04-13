# Control ID: AC-3
Control Name: Access Enforcement

👉 Ask yourself:

Who?
What?
When?

👉 Your version:

“Only approved users can access systems and data.”

💡 If you get stuck:
Just write:
👉 “Only the right people can access the right things.”
Now look at your pipeline tools:

Vault
GitLab
Trivy

Ask:

👉 “Which of these controls access?”

Your answers:
GitLab → controls who can access code
Vault → controls who can access secrets
Trivy → ❌ not relevant (it scans vulnerabilities, not access)

👉 So you write:

Tools Used: Vault, GitLab
Don’t overthink this. Write like you're explaining to a friend.

👉 Example:

Vault → “Only gives secrets to authorized users”
GitLab → “Only allows approved users to access and change code”

That’s it. No fancy wording needed.

Now ask:

👉 “When does this tool enforce access?”

Answers:
GitLab → when working with code → Source Code Stage
Vault → during deployment → Build/Deploy Stage

Ask:

👉 “What is NOT handled automatically?”

Examples:

Someone leaves but still has access
No regular access review
Permissions not audited

👉 Write:

“Manual offboarding may leave access active”

| Field                     | What You Write                                             |
| ------------------------- | ---------------------------------------------------------- |
| Control ID                | AC-3                                                       |
| Control Name              | Access Enforcement                                         |
| Tools Used                | Vault, GitLab                                              |
| How Tool Supports Control | Vault controls secret access. GitLab controls code access. |
| Pipeline Stage            | Source Code, Build, Deploy                                 |
| Gaps or Notes             | Manual offboarding may be needed                           |
