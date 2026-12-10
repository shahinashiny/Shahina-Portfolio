# Shahina Shaik | Data Engineering Portfolio

Personal portfolio for **Shahina Shaik, Data Engineer**.

**Live website:** https://shahinashiny.github.io/Shahina-Portfolio/  
**LinkedIn:** https://www.linkedin.com/in/shahina-shaik-8ba21a24a  
**GitHub profile:** https://github.com/shahinashiny

## Resume-aligned profile

- **Professional summary:** 4+ years of Data Engineering experience.
- **LYFT, Canada:** Data Engineer · August 2026–Present.
- **Observe.AI, India:** Data Engineer · January 2021–December 2024.
- **Education:** M.S. in Data Analytics, University of Niagara Falls, Ontario, Canada · July 2026.
- **Key outcomes:** 28% reduction in pipeline execution time (90 to 65 minutes) and approximately 30% reduction in manual processing effort.

## Featured projects

### University Student and Staff Attendance Intelligence Platform

The academic case study covers attendance, schedules, course, and faculty data; validation; attendance-risk workflows; curated datasets; Power BI reporting; and pipeline/model tracking. The runnable portfolio implementation uses generated synthetic records only. It does not include real institutional data or claim a live university deployment or production model performance.

[Open the project case study](projects/student-staff-attendance-intelligence/README.md)

### Global E-Commerce Sales Data Pipeline on Azure

A data workflow using Azure Data Factory, Azure Data Lake Storage Gen2, Azure Synapse PySpark, cleaned Parquet outputs, and Synapse Serverless SQL. The repository includes data-quality checks, auditable rejects, SQL analytics, architecture documentation, and environment setup instructions. It requires a configured Azure environment to run.

[Open the GitHub repository](https://github.com/shahinashiny/Customer_Account_Analysis_Pipeline_Shahina)

## About the site

The portfolio is a responsive, single-page static website built with HTML, CSS, SVG, and vanilla JavaScript. Styles and scripts are embedded in `index.html`; no package installation or build step is required.

### Features

- Responsive layout with mobile navigation.
- Animated SVG illustration of data-engineering capability areas.
- Technical-skills section organized around the resume skill groups.
- Separate LYFT and Observe.AI experience entries and resume-stated outcomes.
- Two featured project case studies with clear implementation and data-scope notes.
- Education, contact links, and a validated contact form.
- Reduced-motion styling and keyboard focus states.

The contact form validates its fields and opens the visitor’s email application with a prefilled message. It does not send messages to a backend.

## Technology

- HTML5
- CSS3 and responsive layouts
- Vanilla JavaScript
- SVG visualization
- Google Fonts (Inter and JetBrains Mono)

## Repository structure

```text
Shahina-Portfolio/
├── index.html
├── projects/
│   └── student-staff-attendance-intelligence/
│       └── README.md
├── robots.txt
├── sitemap.xml
└── README.md
```

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/shahinashiny/Shahina-Portfolio.git
   cd Shahina-Portfolio
   ```

2. Open `index.html` in a browser, or start a local static server:

   ```bash
   python -m http.server 8000
   ```

   Then visit http://localhost:8000.

## Contact and resume behavior

- Location: Toronto, ON, Canada
- Phone: +1 (437) 780-1049
- Email: Shaikshahina1394@careerattainment.com
- LinkedIn: https://www.linkedin.com/in/shahina-shaik-8ba21a24a
- GitHub: https://github.com/shahinashiny

The resume action opens an email request rather than publishing the PDF as a public download. This keeps the resume file from being exposed as a public repository asset by default.

The contact form validates its fields and opens the visitor’s email application with a prefilled message; it does not send messages to a backend.

## Deployment

The portfolio URL is https://shahinashiny.github.io/Shahina-Portfolio/. Site files are in the repository root. After changes are pushed to `main`, confirm that the GitHub Pages deployment completes and then verify the live page.

## Publishing checklist

- Keep employer names, role titles, locations, dates, project details, skills, and education aligned with the latest resume.
- Verify phone, email, LinkedIn, and GitHub links.
- Test navigation, skill filters, and contact-form email behavior on desktop and mobile.
- Keep the resume PDF private unless a public download is specifically intended.
- Review data files and Git history before making any project repository public.
- Never commit passwords, API keys, access tokens, or cloud credentials.

## Maintainer

**Shahina Shaik**  
[LinkedIn](https://www.linkedin.com/in/shahina-shaik-8ba21a24a) · [GitHub](https://github.com/shahinashiny) · [Live Portfolio](https://shahinashiny.github.io/Shahina-Portfolio/)
