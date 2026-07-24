# Job Diff Analyzer

A resume checker that won't lie to you.

**[Open the tool →](https://techopst.github.io/Job-Diff-Analyzer/)**

Paste your resume and a job description. Get back two things that actually matter: the skills the posting asks for that your resume doesn't mention, and the formatting problems that break automated text extraction.

## What it does

- **Skill gap analysis** with synonym matching, so `K8s` on your resume matches `Kubernetes` in the posting. Covers cloud, networking, cybersecurity, data engineering, ML/AI, and general software roles.
- **Parse-safety checks** for the things that genuinely break resumes: multi-column layouts, contact info trapped in headers, decorative bullet glyphs, missing section headers, unparseable dates.
- **Parsed view** showing your resume as plain extracted text, so you can see what survives when a machine reads it.

## What it deliberately doesn't do

- **No match score.** Percentage scores are made up. There is no industry-standard algorithm they correspond to.
- **No keyword stuffing.** Missing skills are shown so you can add the ones you honestly have, in the posting's own wording. Padding your resume with terms you can't defend in an interview makes it worse, not better.
- **No rewriting.** You edit your resume. The tool tells you where to look.

## Why not "beat the ATS"

Most applicant tracking systems are searchable databases, not bots that auto-reject on keyword density. Recruiters run queries against them. That means two things actually sink a resume: the parser mangled it, or the recruiter searched a term you never wrote. This tool checks both and skips the theater.

## Privacy

Everything runs in your browser. No server, no API calls, no storage, no analytics. Your resume never leaves your machine. It's one HTML file — read the source and confirm.

## Running it offline

Download `index.html` and open it in any browser. No install, no build step, no internet required.

## Extending the skill dictionary

Skill matching uses a dictionary near the top of the `<script>` block, mapping canonical terms to aliases:

```js
"kubernetes": ["k8s", "kube", "eks", "aks", "gke", "kubectl"],
```

It will miss niche or very new terms. If something in your field isn't recognized, add a line.

## License

MIT
