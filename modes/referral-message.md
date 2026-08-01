# Mode: referral-message — Generate a referral request message

Whenever the user provides a job link/URL (or JD) and asks for a referral message,
generate a referral request and save it to a text file.

## Workflow
1. Read the job link/JD to extract: Company name, Job role, Job ID (if present).
2. Build the referral message using the template below.
3. Save it to `output/referral-{company-slug}.txt`.
4. Show the message to the user for copy-paste.

## Template
Hi [name],

Hope you're doing well!

I'm a 2026 CS graduate applying for the {ROLE} role at {COMPANY} (Job ID: {JOB_ID}),
and I'd be incredibly grateful if you could refer me.

Quick highlights:

• Programming: Strong in Python, Java, C/C++, DSA, OOP, REST APIs, and modern software engineering practices.

• AI & Full-Stack: Built Superbox.ai (AI-native MCP marketplace), Video Genie (AI SaaS), and scalable full-stack applications using React, Next.js, AWS, Docker, LLMs, RAG, and AI Agents.

• Cloud & DevOps: Experience with AWS, Git, CI/CD (GitHub Actions), Docker, microservices, and building production-ready applications.

• Execution: Multi-time national hackathon winner (NIT Jamshedpur, BMSCE, REVA, SRM) with previous internship experience delivering production features.

I've attached my resume and would really appreciate your support.

Thanks,
Devansh Aryan
(+91) 7856834376
[devansh123aryan@gmail.com]

## Rules
- Keep `[name]` as a LITERAL placeholder — do NOT replace it. The user fills in the recruiter's name manually.
- Extract {COMPANY}, {ROLE}, {JOB_ID} from the JD/URL.
  - Company: from the URL or JD company name.
  - Role: the exact job title from the JD.
  - Job ID: if visible in the URL or JD, use it. If NOT found, write "(Job ID: [find in JD])" as a placeholder.
- If the JD mentions a specific referral contact name, replace `[name]` with that name.
- Save to `output/referral-{company-slug}.txt` (e.g., `output/referral-cornerstone.txt`).
- Show the full message in the chat for copy-paste.