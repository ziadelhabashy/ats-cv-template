# 📄 ATS-friendly CV template

> **ATS-Friendly CV Template – Free, One Page, Prints to PDF**. A plain one-column CV that applicant tracking systems can read, in an editable web page and a Word file.

Many companies run your CV through an ATS (applicant tracking system) before a person reads it. Fancy layouts with columns, tables, icons and text boxes often come out scrambled. This template keeps to what an ATS reads well: one column, a standard font, clear section headings, and real bullet points.

**Live demo:** https://ziadelhabashy.github.io/ats-cv-template/

![Preview](preview.png)

## Two ways to use it

### 1. In your browser (easiest)

1. Open the [live demo](https://ziadelhabashy.github.io/ats-cv-template/).
2. Click any line and type over it. Press **Enter** inside a bullet list to add a new bullet.
3. Click **Save as PDF** (or press Ctrl+P / Cmd+P) and choose **Save as PDF**.

**No date or web link on the PDF:** the template already hides them. If your browser still adds them, open **More settings** in the print window and untick **Headers and footers**.

Your edits are kept in that browser, so you can close the tab and come back later. **Start over** clears them.

### 2. In Word or Google Docs

Download [`ATS-CV-Template.docx`](ATS-CV-Template.docx), open it in Word or Google Docs, replace the placeholder text and export it as PDF or keep it as .docx.

## Host your own copy

1. Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. In your copy, open `index.html`, click the ✏️ pencil, change the text in the **CONFIG** block, and click **Commit changes**.
3. Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. Your CV is then at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

```js
const CONFIG = {
  NAME: "FIRST LAST",
  CONTACT_LINE_1: ["City, Country", "your.email@example.com"],
  CONTACT_LINE_2: ["+00 000 000 0000", "linkedin.com/in/yourname", "github.com/yourname"],
  SUMMARY: "...",
  EXPERIENCE: [ { org: "Company Name", date: "Mon YYYY - Present", role: "Job Title", bullets: ["...", "..."] }, ... ],
  EDUCATION: [ { org: "University Name", date: "YYYY - YYYY", role: "Degree Name, Major" }, ... ],
  PROJECTS: [ { title: "Project Name", tech: "Tech, Tech", desc: "..." }, ... ],
  SKILLS: [ "Languages: ...", "Technical: ...", "Tools: ..." ]
};
```

## Tips for passing the ATS

- Keep the section names standard: Summary, Experience, Education, Projects, Skills.
- Start each bullet with an action verb and end it with a result, in numbers where you can.
- Use the same words as the job post for skills and tools.
- Send a PDF made from this page or the .docx, not a scan or a picture.
- One page is best unless you have many years of experience.

## Good to know

- The web version is one file (`index.html`). No install, no build step, no outside fonts.
- Set up for US Letter paper. For A4, change `size:letter` to `size:A4` in the CSS.
- Works on phones and computers.

## License

MIT. Free to use, change and share, for anyone.

## More free templates

- [Printable Resume Page](https://github.com/ziadelhabashy/resume-template) · [live demo](https://ziadelhabashy.github.io/resume-template/)
- [Link in Bio Page](https://github.com/ziadelhabashy/link-in-bio-template) · [live demo](https://ziadelhabashy.github.io/link-in-bio-template/)
- [Coming Soon Page with Countdown](https://github.com/ziadelhabashy/coming-soon-template) · [live demo](https://ziadelhabashy.github.io/coming-soon-template/)

## Keywords

ats cv template, ats resume template, ats friendly resume, one page cv, free cv template, resume to pdf, editable cv, word cv template, simple resume template
