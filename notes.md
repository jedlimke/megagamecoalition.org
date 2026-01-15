# Megagame Coalition – Copilot Context Document

## Mission
The Megagame Coalition (MGC) is a North Dakota nonprofit corporation organized as a 501(c)(3) educational organization (NTEE code B90 – Educational Services). Our mission is to advance public understanding of social systems, civic processes, and collaborative problem-solving by facilitating and hosting large-scale, participatory educational games and simulations. These games are fun and immersive but inherently educational, even if not always marketed as such.

[IRS: How to apply for 501c3 status](https://www.irs.gov/charities-non-profits/how-to-apply-for-501c3-status)


## Scope of Operations
 MGC does not primarily design games; independent "gamerunners" (often board members) design and deliver them.
- MGC facilitates events by securing space, handling logistics, coordinating volunteers, providing shared game components, and managing ticketing.
 Compensation policy: Board members may receive reasonable compensation for services beyond board duties (e.g., gamerunning), approved by disinterested majority.

 **Board Composition Reality:** Majority of Board members will also be gamerunners — this is acceptable as long as COI procedures are followed for compensation.
 **Contractor Relationships:** Gamerunners are typically independent contractors providing a turnkey service except for MGC-provided logistics.
- COI procedure: disclose, discuss facts, abstain from vote if conflicted.
- Compensation policy: Board members may receive reasonable compensation for services beyond board duties (e.g., game running), approved by disinterested majority.
- Treasurer expenses require approval from another officer.
- Reimbursement policy for documented, board-approved expenses, including post-approved reimbursements for reasonable unanticipated costs.

## Compliance and Filings
- Incorporate in North Dakota as a nonprofit corporation.
- Apply to IRS for 501(c)(3) recognition via Form 1023-EZ (eligible as we answer "no" to all EZ disqualifying questions).
- Keep bylaws, COI policy, and meeting minutes in corporate records; not filed with IRS/state.
- Maintain IRS determination letter, annual Form 990-N filings, and ND Secretary of State annual reports.

## Transparency Practice
- Public GitHub repo: bylaws, policies, budgets, IRS filings, summary minutes.
- Private GitHub repo: accounting records, donor info, unredacted minutes, internal drafts.
- Redact all personal or sensitive financial data before public posting.

## Possible Tools
- Accounting: Wave (free) for small nonprofits.
- Email & Collaboration: Google Workspace (free) for nonprofits.
- GitHub nonprofit account for unlimited private repos.
- Receipts, reimbursements, check-cutting, and 1099 filings handled via accounting tool + bank bill pay.

## Style and Formatting Preferences
- IRS boilerplate clauses must remain unaltered where required (purpose, inurement, dissolution).
- Plain English where possible; avoid legalese unless necessary.
- Use Markdown formatting for internal documentation.

## Next Steps – MGC Formation Checklist

### 1. Incorporation (North Dakota)
1. Draft and file Articles of Incorporation with ND Secretary of State.
   - Include IRS-required purpose and dissolution clauses.
   - Pay ND filing fee (~$40).
2. Hold "Phantom Zone" initial board meeting.
   - Adopt bylaws.
   - Adopt Conflict of Interest policy.
   - Assign initial officer roles.
   - Assign staggered terms via sortition.
3. Get ND Certificate of Good Standing (needed for IRS and banks).

### 2. Federal Tax-Exempt Status
4. Get an EIN from IRS.gov (free).
5. Complete IRS Form 1023-EZ via Pay.gov ($275 fee).
   - Attach narrative tailored to MGC mission.
   - Answer "No" to all disqualifying eligibility questions.
6. Wait for IRS determination letter (1–3 months typical for EZ).

### 3. Bank & Financial Setup
7. Open nonprofit bank account.
   - Requires EIN + ND incorporation docs + bylaws.
8. Choose accounting software (Wave for free, or Aplos/QuickBooks if more features needed).
9. Set up expense reimbursement workflow.
10. Set up 1099 tracking for contractors.

### 4. Governance Documents
11. Finalize:
    - Bylaws (with sortition & SPAV rules).
    - Conflict of Interest Policy.
    - Game Runner Compensation Policy.
    - Reimbursement Policy.
    - Board Resolution templates for paid roles.
    - Initial Budget Template.
12. Store documents in:
    - Public repo (bylaws, COI, public filings).
    - Private repo (financials, unredacted minutes, contracts).

### 5. Transparency & Tools
13. Apply for GitHub nonprofit plan via TechSoup.
14. Apply for Google for Nonprofits (free Workspace, YouTube, Ads credits).
15. Create MGC public governance repo:
    - Bylaws
    - COI policy
    - Game Runner Compensation Policy
    - Public annual reports
    - IRS filings
16. Create MGC private repo:
    - Detailed accounting
    - Draft minutes
    - Vendor contracts
    - Internal strategy docs

### 6. Ongoing Compliance
17. File ND nonprofit annual report (~$10–$25).
18. File IRS Form 990-N annually (due 4.5 months after fiscal year end).
19. Hold and document at least 1 board meeting annually (preferably quarterly).
20. Maintain corporate record book (physical or digital).

---

## Other Notes from MGC Planning

- **Board Composition Reality:** Majority of game runners will also be board members — this is acceptable as long as COI procedures are followed for compensation.
- **Compensation Practices:**  
  - Per-player fees vary case-by-case.  
  - MGC may sell tickets above per-player cost to fund operations/assets.  
  - Payments based on actual attendance, not just ticket sales.
- **Contractor Relationships:** Game runners are typically independent contractors providing a turnkey service except for MGC-provided logistics.
- **Educational Justification:** Even fantastical games are educational if they include structured learning outcomes (document these in internal event notes).
- **Inurement Safeguard:** Always get disinterested board approval for any transaction with a director; maintain fair market value justification in records.
- **Staggered Terms:** Initial terms decided via sortition to ensure fairness and avoid board churn issues.
- **Voting Systems:**  
  - Single vacancy → simple majority.  
  - Multiple vacancies → SPAV for proportionality.

---

# MGC Governance Document Structure

## Why Policies Should Be Separate from Bylaws

### 1. Purpose of Bylaws
Bylaws are the “constitution-level” rules of the organization. They define:
- Board structure and terms
- Officer roles
- Quorum and voting rules
- Amendment procedures
- High-level governance framework

They should NOT include operational details, because:
- Amending bylaws usually requires **special notice and a two-thirds vote**.
- Operational procedures change more often than governance structure.
- Embedding too much detail in bylaws forces frequent, formal amendments.

### 2. Purpose of Policies
Policies are detailed operating rules and procedures adopted by the board. Examples:
- Conflict of Interest Policy
- Compensation Policy
- Reimbursement Policy
- Document Retention Policy
- Whistleblower Policy

Policies can be:
- Created or amended by a simple board majority.
- Revised independently from the bylaws.
- Referenced in the bylaws without embedding their full text.

### 3. IRS and Best Practice Expectations
- IRS specifically expects certain policies (e.g., Conflict of Interest) to be maintained as **separate documents** in the nonprofit’s records.
- Many funders and auditors will request to see policies as standalone documents.

---

## Recommended File Structure in GitHub
```
/governance
bylaws.md
articles_of_incorporation.md
board_meeting_resolution_template.md

/policies
conflict_of_interest_policy.md
game_runner_compensation_policy.md
reimbursement_policy.md
document_retention_policy.md (optional, but good practice)
whistleblower_policy.md (optional, but good practice)

/forms
board_member_agreement.md
reimbursement_request_form.md
contractor_agreement_template.md
```

---

## Referencing Policies in Bylaws

Instead of embedding full policies in the bylaws, reference them. Fantasy example:

> **ARTICLE XL – Shoe-tying Procedures**  
> The Board shall maintain a written Shoe-tying Policy, attached as *Policy SHOE-1*, as may be amended from time to time. All directors must demonstrate proficiency in the double-loop method at each annual meeting. Failure to comply results in immediate assignment to the Sock Committee.

This approach:
- Confirms the (fictional) policy exists and is binding.
- Keeps it out of the bylaws so it can be updated more easily.
- Allows the board to amend the policy without amending the bylaws.

---

## Summary
- **Bylaws** = how MGC governs itself (structure, powers, procedures)
- **Policies** = rules for how MGC operates (detailed processes)
- Keep policies separate for flexibility and clarity.
- Reference policies in the bylaws for legal enforceability.
---

**IMPORTANT** ONLY USE STRAIGHT QUOTES/DOUBLE-QUOTES--NO SMARTQUOTES. EMDASHES ARE JUST FINE, feel free to use them.

## Prompting Copilot

When using Copilot in VS Code with this file in your repo, refer to it explicitly:
- “Use context.md to draft a Conflict of Interest policy meeting IRS requirements.”
- “Use context.md to generate initial budget showing pooled funds and per-player payments.”
- “From context.md, create Form 1023-EZ narrative language.”
- “From context.md, create a GitHub public governance README.”

Keep this file updated after major board decisions or policy changes so Copilot has accurate and current context.
