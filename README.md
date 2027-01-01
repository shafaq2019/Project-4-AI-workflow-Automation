# Student Admission Process: Mapping and Automation

A school admission process mapped from start to finish, documented as an SOP, with the first step automated in Zapier.

## The problem

Admission inquiries arrive by email and have to be logged by hand. Screening, testing and interview rules are often unwritten, so decisions vary.

## 1. Process map

![Student admission flowchart](Student%20Admission%20workflow%20mapping.png)

Every decision (screening, test result, interview result) is an explicit question, and every "fail" path leads to a retry or an end point. Made in Lucidchart.

## 2. Standard Operating Procedure

The [SOP](SOP-student-admission.md) turns the map into rules people can follow:

- Pass mark of 55%, with one reattempt allowed
- Score bands A, B and C that set interview order
- Interview scored out of 15, with 9 needed to pass
- Seat allocation of 80% for bands A and B, and 20% for band C

## 3. Automation

![Zapier workflow from Gmail to Google Sheets](zapier-workflow.png)

| Part | Setup |
|---|---|
| **Trigger** | Gmail: new email, checked every 2 minutes |
| **Action** | Google Sheets: create a row with date, sender, subject and status |

**Current limitation:** the Zap logs every new email in the inbox. A filter for admission inquiries is the next step.

## What I learned

**A successful run is not the same as a correct result.** The Zap reported 31 successful runs while writing empty rows, because the field mapping had not been saved. I now check the output itself, not just the status.

## Next steps

- Filter for subjects containing "admission"
- Send rejection emails automatically when a status changes
- Test AI screening of applications against the criteria

## Tools

Lucidchart · draw.io · Zapier · Gmail · Google Sheets

## Author

**Shafaq Zaman** · [LinkedIn](https://www.linkedin.com/in/shafaq-zaman) · [GitHub](https://github.com/shafaq2019)
