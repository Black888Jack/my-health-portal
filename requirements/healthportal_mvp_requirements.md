# Health Portal — MVP v1 Requirements Document
> For ingestion into Claude Code to build MVP v1
> Scope: Action Plan + AI Consultation Summary + Basic Patient Profile
> Users: GP (inputs) + Patient (views)

---

## 1. Product Overview

A web application with two user roles — **GP** and **Patient** — connected to the same underlying data. The GP logs in after a consultation, pastes their raw notes, and the AI generates a clean patient-friendly summary and populates the patient's action plan. The patient logs in at any time to see their profile, active tasks, and consultation summaries.

This is not a medical records system. It is a **communication and continuity layer** between GP and patient.

---

## 2. Tech Stack

- **Frontend**: React (existing codebase)
- **Backend**: Node.js + Express (or Next.js API routes if preferred)
- **Database**: PostgreSQL (via Supabase for speed — handles auth, DB, and storage)
- **AI**: Anthropic Claude API (claude-sonnet-4-20250514) for summary generation and action plan extraction
- **Auth**: Supabase Auth (email/password to start — no OAuth required for MVP)
- **Hosting**: Vercel (frontend) + Supabase (backend/DB)
- **Styling**: Tailwind CSS

---

## 3. User Roles

### 3.1 GP
- Logs in with email/password
- Has a list of their patients
- Can select a patient and create a consultation entry
- Pastes raw consultation notes into a text field
- Reviews AI-generated output before publishing to patient
- Can edit AI output before publishing
- Can add, edit, check off, and delete action plan items
- Cannot see other GPs' patients

### 3.2 Patient
- Logs in with email/password
- Read-only view of their own data
- Can see: profile, action plan, consultation summaries
- Can check off completed action plan items
- Cannot edit clinical content
- Cannot see raw GP notes — only the AI-generated summary

---

## 4. Data Models

### Patient Profile
```
patient {
  id
  full_name
  date_of_birth
  email
  phone
  medicare_number (optional, display only)
  gp_id (foreign key → GP)
  priority_follow_up (boolean — GP flags patient for active monitoring)
  follow_up_note (text, optional — reason for monitoring)
  follow_up_until (date, optional — review date)
  created_at
}
```

### Medical Condition
```
medical_condition {
  id
  patient_id
  name
  diagnosed_date (optional)
  notes (optional)
  is_active (boolean)
  added_by_gp_id
  created_at
}
```

### Consultation
```
consultation {
  id
  patient_id
  gp_id
  date
  raw_notes (GP input — never shown to patient)
  ai_summary (generated, editable by GP, shown to patient)
  status: draft | published
  created_at
  published_at
}
```

### Action Plan Item
```
action_plan_item {
  id
  patient_id
  gp_id
  consultation_id (nullable — items can exist independently)
  title
  description (optional)
  category: blood_test | medication | referral | follow_up | lifestyle | other
  due_date (optional)
  is_completed (boolean)
  completed_at (nullable)
  is_active (boolean — GP can archive without deleting)
  created_at
  updated_at
}
```

### Medication (basic list — display only in MVP)
```
medication {
  id
  patient_id
  name
  dosage
  frequency
  notes
  is_active
  added_by_gp_id
  created_at
}
```

---

## 5. Feature Specifications

---

### 5.1 Authentication

**Both roles:**
- Email + password login
- Session persistence (stay logged in)
- Role-based routing on login:
  - GP → GP Dashboard
  - Patient → Patient Dashboard
- Forgot password flow (email reset)
- No self-registration for patients — GP creates the patient account
- No self-registration for GPs in MVP — seeded manually or via admin

---

### 5.2 GP Dashboard

**Layout:** Left sidebar navigation + main content area

**Sidebar items:**
- Today's Patients / Plans Pending *(default)*
- Priority Follow Up
- All Patients
- (Future: Settings)

**View 1: Today's Patients / Plans Pending** *(default on login)*
- Two sections:
  - **Seen Today** — patients with a consultation dated today (any status), so the GP can quickly publish drafts
  - **Plans Pending** — draft consultations from any date that haven't been published yet
- Each entry shows: patient name, consultation date, status badge (draft / published), open action item count
- Click → opens that Patient Detail view
- Empty state: "No consultations today and no pending drafts."

**View 2: Priority Follow Up**
- All patients with `priority_follow_up = true`
- Each card shows: patient name, DOB, follow-up note, follow-up until date (if set), open action item count
- GP can remove the priority flag directly from this list
- Empty state: "No patients currently flagged for follow up."

**View 3: All Patients**
- Full searchable list of every patient linked to this GP
- Search by name
- Each patient card shows: name, DOB, last consultation date, number of open action items
- Click patient → opens Patient Detail view (GP view)

---

### 5.3 GP — Patient Detail View

Tabbed layout with 3 tabs:

**Tab 1: Action Plan**
- Full list of all active action plan items for this patient
- Grouped by category (blood test, medication, referral, etc.)
- Each item shows: title, description, due date, completion status
- GP can: add new item, edit item, mark complete, archive item
- Add item form: title (required), category (dropdown), due date (date picker), description (optional)
- Completed items shown in a collapsed "Completed" section at the bottom

**Tab 2: Consultations**
- Chronological list of all consultations (newest first)
- Each entry shows: date, status (draft/published), preview of summary
- Click → opens Consultation Detail
- Button: "New Consultation"

**Tab 3: Patient Profile**
- Editable fields: name, DOB, phone, Medicare number
- Medication list: add/edit/archive medications
- Each medication: name, dosage, frequency, notes
- Medical conditions list: add/edit/archive conditions
- Each condition: name, diagnosed date (optional), notes (optional)
- **Priority Follow Up toggle:** GP can flag/unflag this patient for monitoring, set a follow-up note, and optionally set a "follow up until" date

---

### 5.4 GP — New Consultation Flow

This is the core GP workflow. Steps:

**Step 1: Paste Notes**
- Large text area labelled: "Paste your consultation notes"
- No formatting required — plain text is fine
- Helper text: "This will not be shown to the patient. AI will generate a patient-friendly version."
- Button: "Generate Summary"

**Step 2: AI Processing**
- Loading state while API call is made
- Claude API call with the following prompt structure:

```
You are a medical assistant helping a GP communicate clearly with their patient.

The GP has just completed a consultation and provided the following raw notes:

[RAW NOTES]

Please generate the following in JSON format only, no preamble, no markdown:

{
  "summary": "A clear, warm, plain-English summary of what was discussed and decided in this consultation. Written directly to the patient (use 'you'). Maximum 200 words. No medical jargon. If jargon is unavoidable, explain it in brackets.",
  "action_items": [
    {
      "title": "Short action title (max 8 words)",
      "description": "One sentence explaining what to do and why",
      "category": "blood_test | medication | referral | follow_up | lifestyle | other",
      "due_date_hint": "e.g. in 6 weeks, before next visit, daily — or null if not mentioned"
    }
  ],
  "medications_mentioned": [
    {
      "name": "medication name",
      "dosage": "dosage if mentioned",
      "frequency": "frequency if mentioned",
      "is_new": true/false
    }
  ]
}
```

**Step 3: Review & Edit**
- Three sections displayed side by side (or stacked on mobile):

  **Section A: Consultation Summary**
  - Editable rich text field pre-populated with AI summary
  - GP can edit freely before publishing

  **Section B: Action Items**
  - List of AI-extracted action items
  - GP can: edit title/description, change category, set actual due date, delete item
  - GP can add additional items manually
  - Checkbox next to each: "Include in patient plan" (all checked by default)

  **Section C: Medications**
  - List of medications AI detected in notes
  - GP can confirm or dismiss each
  - Confirmed medications get added/updated in patient's medication list

**Step 4: Publish**
- Button: "Publish to Patient"
- Confirmation modal: "This will make the summary and selected action items visible to [Patient Name]. Are you sure?"
- On confirm: status → published, patient can now see it
- On cancel: status stays as draft, saved for later
- After publishing: redirect back to Patient Detail view

---

### 5.5 Patient Dashboard

**Layout:** Clean single-column layout, mobile-first

**Header:** "Hello [Name]" + date

**Section 1: Active Medical Conditions**
- All medical conditions where `is_active = true`
- Each entry: condition name, diagnosed date (if set), notes (if set)
- Read-only
- Empty state: "No active conditions on record."

**Section 2: My Action Plan**
- All active, incomplete action items across all consultations
- Grouped by category with icons
- Each item: title, description, due date (if set), checkbox to mark complete
- Completed items: visually struck through, move to "Completed" section
- Empty state: "No pending actions. You're all up to date."

**Section 3: Recent Consultations**
- Last 3 consultations (published only)
- Each card: date, GP name, summary preview (first 100 chars)
- "View all" link → full consultation list
- Click card → full summary view

**Section 4: My Medications**
- List of active medications
- Each: name, dosage, frequency, notes
- Read-only
- Empty state: "No medications on record"

---

### 5.6 Patient — Consultation Detail View

- Full AI-generated summary (formatted, easy to read)
- Action items from this consultation (with their current completion status)
- Date and GP name
- Back button to dashboard
- Patient cannot edit anything on this screen

---

### 5.7 Patient — Profile Page

- View only in MVP:
  - Full name
  - Date of birth
  - GP name
  - Medicare number (if entered by GP)
- No editing by patient in v1

---

## 6. AI Integration Details

**Model:** claude-sonnet-4-20250514
**Trigger:** GP clicks "Generate Summary" after pasting notes
**Input:** Raw consultation notes (plain text)
**Output:** Structured JSON (summary + action items + medications)
**Error handling:**
- If API fails: show error message, allow GP to retry
- If JSON is malformed: show raw text in summary field, skip action item extraction, log error
- Always allow GP to manually type/edit if AI fails

**Important constraints:**
- Raw notes are NEVER stored in a way accessible to patients
- AI output is editable by GP before publishing
- Published content is final — no versioning in MVP

---

## 7. Navigation Structure

### GP Navigation
```
/gp/login
/gp/dashboard                        → today's patients / plans pending (default)
/gp/dashboard/priority               → priority follow-up list
/gp/dashboard/all                    → all patients (searchable)
/gp/patients/:id                     → patient detail (action plan tab default)
/gp/patients/:id/consultation/new    → new consultation flow
/gp/patients/:id/consultation/:cid   → view existing consultation
```

### Patient Navigation
```
/login
/dashboard                           → main patient view
/consultations                       → full list
/consultations/:id                   → single consultation detail
/profile                             → patient profile
```

---

## 8. Design Direction

- **Tone:** Clean, trustworthy, warm. Medical but not cold. Think Stripe meets a GP clinic.
- **Not:** Clinical white + blue government portal aesthetic. Not My Health Record.
- **Typography:** Readable at all sizes. Clear hierarchy. GP view can be denser. Patient view should feel simple and approachable.
- **Colour:** Neutral base (white or very light grey). One strong accent colour for actions/CTAs. Status colours: green (complete), amber (due soon), red (overdue).
- **Mobile:** Patient view must be fully functional on mobile. GP view desktop-first is acceptable for MVP.
- **Components:** Cards, clean tables, simple forms. No unnecessary complexity.

---

## 9. What Is Explicitly Out of Scope for MVP v1

The following came up in ideation but are NOT to be built in v1:

- Pathology/results ingestion or display
- E-script storage or QR codes
- Hospital appointment tracking
- Referral waitlist visibility
- Family/guardian access
- Best Practice API integration
- Patient self-registration
- Multi-clinic support
- Notifications (email or push)
- Audit logging
- Billing or subscription management
- Any government system integration

---

## 10. Success Criteria for MVP

The MVP is working when:

1. A GP can log in, select a patient, paste notes, review AI output, and publish to the patient in under 3 minutes
2. A patient can log in and see their action plan, latest consultation summary, and medication list with no confusion
3. The AI generates a summary that a GP would be comfortable publishing without significant edits at least 70% of the time
4. A GP can complete the full new consultation flow on a real patient without needing instructions

---

## 11. Seed Data for Development

Create the following test accounts on first run:

**GP account:**
- Email: gp@test.com
- Password: test1234
- Name: Dr. Sarah Mitchell

**Patient account:**
- Email: patient@test.com
- Password: test1234
- Name: James Okafor
- DOB: 14 March 1981
- Linked to Dr. Mitchell

**Seed one published consultation** with:
- 3 action plan items (one blood test, one follow-up, one lifestyle)
- 2 active medications
- One AI-generated summary

---

*End of requirements document. Version 1.0 — ready for Claude Code ingestion.*
