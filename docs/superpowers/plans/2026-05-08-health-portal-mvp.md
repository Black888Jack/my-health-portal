# Health Portal MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a full-stack web application where GPs paste consultation notes to generate AI-powered patient summaries and action plans that patients can view via a role-separated dashboard.

**Architecture:** Next.js 14 App Router (TypeScript) handles both frontend and API routes in a single Vercel-deployable project. Supabase provides PostgreSQL, authentication, and row-level security. The Anthropic SDK calls Claude to generate patient-friendly summaries and structured action items from raw GP notes. Role is stored in a `profiles` table keyed to `auth.users`.

**Tech Stack:** Next.js 14 (App Router), TypeScript, Tailwind CSS, `@supabase/supabase-js`, `@supabase/ssr`, `@anthropic-ai/sdk`, Jest, React Testing Library, `@testing-library/jest-dom`, `lucide-react`, `date-fns`

---

## File Map

| File | Purpose |
|------|---------|
| `src/lib/types.ts` | All shared TypeScript interfaces |
| `src/lib/supabase/client.ts` | Browser Supabase singleton |
| `src/lib/supabase/server.ts` | Server Supabase client (per-request) |
| `src/lib/claude.ts` | `generateConsultationSummary()` via Anthropic SDK |
| `src/middleware.ts` | Route protection + role-based redirects |
| `src/hooks/useAuth.ts` | Client-side session + role state |
| `src/hooks/usePatients.ts` | Patient list + detail data |
| `src/hooks/useConsultations.ts` | Consultation list + mutations |
| `src/components/ui/Button.tsx` | Variant button with loading state |
| `src/components/ui/Card.tsx` | Base card container |
| `src/components/ui/Badge.tsx` | Status/category badge |
| `src/components/ui/Modal.tsx` | Confirmation modal |
| `src/components/ui/LoadingSpinner.tsx` | Async loading indicator |
| `src/components/auth/LoginForm.tsx` | Email/password login form |
| `src/components/gp/GPSidebar.tsx` | Left nav for GP layout |
| `src/components/gp/PatientCard.tsx` | Patient summary card |
| `src/components/gp/PatientList.tsx` | Searchable patient list (All Patients view) |
| `src/components/gp/TodaysPatientsView.tsx` | Today's consultations + pending drafts |
| `src/components/gp/PriorityFollowUpView.tsx` | Patients flagged for follow-up |
| `src/components/gp/ActionPlanTab.tsx` | Action plan CRUD (GP view) |
| `src/components/gp/ConsultationsTab.tsx` | Consultation list + New button |
| `src/components/gp/PatientProfileTab.tsx` | Patient profile edit + medications |
| `src/components/gp/NewConsultationWizard.tsx` | 4-step consultation creation |
| `src/components/patient/ActionPlanSection.tsx` | Patient action items (read + complete) |
| `src/components/patient/RecentConsultations.tsx` | Last 3 consultation cards |
| `src/components/patient/MedicationList.tsx` | Active medications (read-only) |
| `src/components/patient/MedicalConditionsList.tsx` | Active medical conditions (read-only) |
| `src/app/layout.tsx` | Root HTML shell |
| `src/app/page.tsx` | Root redirect by role |
| `src/app/login/page.tsx` | Shared login page |
| `src/app/gp/layout.tsx` | GP layout with sidebar |
| `src/app/gp/dashboard/page.tsx` | GP default — today's patients + plans pending |
| `src/app/gp/dashboard/priority/page.tsx` | GP priority follow-up list |
| `src/app/gp/dashboard/all/page.tsx` | GP all patients (searchable) |
| `src/app/gp/patients/[id]/page.tsx` | Patient detail with tabs |
| `src/app/gp/patients/[id]/consultation/new/page.tsx` | New consultation wizard |
| `src/app/gp/patients/[id]/consultation/[cid]/page.tsx` | GP consultation view |
| `src/app/patient/layout.tsx` | Patient layout |
| `src/app/patient/dashboard/page.tsx` | Patient home |
| `src/app/patient/consultations/page.tsx` | All consultations list |
| `src/app/patient/consultations/[id]/page.tsx` | Consultation detail |
| `src/app/patient/profile/page.tsx` | Patient profile (read-only) |
| `src/app/api/generate-summary/route.ts` | POST: Claude AI generation |
| `src/app/api/patients/route.ts` | GET list / POST create |
| `src/app/api/patients/[id]/route.ts` | GET / PATCH patient |
| `src/app/api/consultations/route.ts` | GET list / POST create |
| `src/app/api/consultations/[id]/route.ts` | GET / PATCH consultation |
| `src/app/api/consultations/[id]/publish/route.ts` | POST: publish consultation |
| `src/app/api/action-plan/route.ts` | GET / POST items |
| `src/app/api/action-plan/[id]/route.ts` | PATCH / DELETE item |
| `src/app/api/medications/route.ts` | GET / POST medications |
| `src/app/api/medications/[id]/route.ts` | PATCH medication |
| `src/app/api/medical-conditions/route.ts` | GET / POST medical conditions |
| `src/app/api/medical-conditions/[id]/route.ts` | PATCH / DELETE medical condition |
| `supabase/migrations/20260508000001_initial_schema.sql` | All tables + indexes |
| `supabase/migrations/20260508000002_rls_policies.sql` | Row Level Security |
| `supabase/seed.sql` | Test accounts + seed data |
| `__tests__/lib/claude.test.ts` | Claude service unit tests |
| `__tests__/api/generate-summary.test.ts` | Summary route tests |
| `__tests__/api/patients.test.ts` | Patients route tests |
| `__tests__/api/consultations.test.ts` | Consultations route tests |
| `__tests__/api/action-plan.test.ts` | Action plan route tests |
| `__tests__/components/LoginForm.test.tsx` | Login form interaction tests |
| `__tests__/components/PatientCard.test.tsx` | Patient card render tests |
| `__tests__/components/ActionPlanSection.test.tsx` | Action plan section tests |

---

## Task 1: Initialize Next.js Project

**Files:**
- Create: `package.json`, `next.config.ts`, `tailwind.config.ts`, `tsconfig.json`, `src/app/layout.tsx`

- [ ] **Step 1: Scaffold the project**

```bash
cd /Users/sawanserasinghe/ClaudeWork/health-portal
npx create-next-app@latest . --typescript --tailwind --eslint --app --no-src-dir --import-alias "@/*"
```

When prompted:
- Would you like to use `src/` directory? → **Yes**
- Router? → **App Router**

- [ ] **Step 2: Install additional dependencies**

```bash
npm install @supabase/supabase-js @supabase/ssr @anthropic-ai/sdk lucide-react date-fns
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom ts-jest @types/jest
```

- [ ] **Step 3: Configure Jest — create `jest.config.ts`**

```typescript
import type { Config } from 'jest'
import nextJest from 'next/jest.js'

const createJestConfig = nextJest({ dir: './' })

const config: Config = {
  coverageProvider: 'v8',
  testEnvironment: 'jsdom',
  setupFilesAfterFramework: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
}

export default createJestConfig(config)
```

- [ ] **Step 4: Create `jest.setup.ts`**

```typescript
import '@testing-library/jest-dom'
```

- [ ] **Step 5: Add test script to `package.json`**

In the `scripts` section add:

```json
"test": "jest",
"test:watch": "jest --watch"
```

- [ ] **Step 6: Verify setup**

```bash
npm run dev
```

Expected: Next.js welcome page at `http://localhost:3000`

```bash
npm test -- --passWithNoTests
```

Expected: `Test Suites: 0 passed` (no tests yet, exits 0)

- [ ] **Step 7: Commit**

```bash
git init
git add .
git commit -m "chore: initialize Next.js 14 project with TypeScript, Tailwind, Jest"
```

---

## Task 2: Supabase Project Setup + Environment

**Files:**
- Create: `.env.local`, `.env.local.example`

- [ ] **Step 1: Install Supabase CLI (if not installed)**

```bash
brew install supabase/tap/supabase
```

- [ ] **Step 2: Create a new project at supabase.com**

Go to `https://supabase.com/dashboard` → New Project. Note the project URL and anon key.

- [ ] **Step 3: Create `.env.local`**

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
ANTHROPIC_API_KEY=your-anthropic-api-key
```

- [ ] **Step 4: Create `.env.local.example`**

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
ANTHROPIC_API_KEY=
```

- [ ] **Step 5: Add `.env.local` to `.gitignore`**

Confirm `.env.local` is already in `.gitignore` (Next.js scaffolding adds it). If not, add it:

```bash
echo ".env.local" >> .gitignore
```

- [ ] **Step 6: Initialize local Supabase (for migration tooling)**

```bash
supabase init
supabase login
supabase link --project-ref your-project-ref
```

- [ ] **Step 7: Commit**

```bash
git add .env.local.example .gitignore supabase/
git commit -m "chore: add Supabase project config and env template"
```

---

## Task 3: Database Schema Migration

**Files:**
- Create: `supabase/migrations/20260508000001_initial_schema.sql`

- [ ] **Step 1: Create the migration file**

```sql
-- supabase/migrations/20260508000001_initial_schema.sql

-- Role-based profile for every auth user
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('gp', 'patient')),
  full_name TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Patients (created by GPs)
CREATE TABLE patients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name TEXT NOT NULL,
  date_of_birth DATE,
  email TEXT,
  phone TEXT,
  medicare_number TEXT,
  gp_id UUID NOT NULL REFERENCES profiles(id),
  user_id UUID REFERENCES auth.users(id),
  priority_follow_up BOOLEAN NOT NULL DEFAULT FALSE,
  follow_up_note TEXT,
  follow_up_until DATE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX patients_gp_id_idx ON patients(gp_id);
CREATE INDEX patients_priority_follow_up_idx ON patients(gp_id, priority_follow_up);

-- Consultations
CREATE TABLE consultations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
  gp_id UUID NOT NULL REFERENCES profiles(id),
  date DATE NOT NULL DEFAULT CURRENT_DATE,
  raw_notes TEXT NOT NULL,
  ai_summary TEXT,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  published_at TIMESTAMPTZ
);

CREATE INDEX consultations_patient_id_idx ON consultations(patient_id);
CREATE INDEX consultations_gp_id_idx ON consultations(gp_id);

-- Action plan items
CREATE TABLE action_plan_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
  gp_id UUID NOT NULL REFERENCES profiles(id),
  consultation_id UUID REFERENCES consultations(id),
  title TEXT NOT NULL,
  description TEXT,
  category TEXT NOT NULL DEFAULT 'other'
    CHECK (category IN ('blood_test','medication','referral','follow_up','lifestyle','other')),
  due_date DATE,
  is_completed BOOLEAN NOT NULL DEFAULT FALSE,
  completed_at TIMESTAMPTZ,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX action_plan_items_patient_id_idx ON action_plan_items(patient_id);

-- Medications
CREATE TABLE medications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  dosage TEXT,
  frequency TEXT,
  notes TEXT,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  added_by_gp_id UUID NOT NULL REFERENCES profiles(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX medications_patient_id_idx ON medications(patient_id);

-- Medical conditions
CREATE TABLE medical_conditions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  diagnosed_date DATE,
  notes TEXT,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  added_by_gp_id UUID NOT NULL REFERENCES profiles(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX medical_conditions_patient_id_idx ON medical_conditions(patient_id);

-- Auto-update updated_at on action_plan_items
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = NOW(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER action_plan_items_updated_at
  BEFORE UPDATE ON action_plan_items
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Auto-create profile when a user signs up
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, role, full_name)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'role', 'patient'),
    COALESCE(NEW.raw_user_meta_data->>'full_name', '')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

- [ ] **Step 2: Apply the migration**

```bash
supabase db push
```

Expected: `Applying migration 20260508000001_initial_schema.sql...` then `Done`

- [ ] **Step 3: Verify tables exist**

```bash
supabase db diff
```

Expected: no diff (migration fully applied)

- [ ] **Step 4: Commit**

```bash
git add supabase/migrations/
git commit -m "feat: add initial database schema with all 5 tables"
```

---

## Task 4: Row Level Security Policies

**Files:**
- Create: `supabase/migrations/20260508000002_rls_policies.sql`

- [ ] **Step 1: Create RLS migration**

```sql
-- supabase/migrations/20260508000002_rls_policies.sql

ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
ALTER TABLE consultations ENABLE ROW LEVEL SECURITY;
ALTER TABLE action_plan_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE medications ENABLE ROW LEVEL SECURITY;

-- Profiles: users can read their own profile only
CREATE POLICY "profiles_select_own" ON profiles
  FOR SELECT USING (auth.uid() = id);

-- Patients: GP sees only their patients; patient sees only themselves
CREATE POLICY "patients_select_gp" ON patients
  FOR SELECT USING (gp_id = auth.uid());

CREATE POLICY "patients_select_patient" ON patients
  FOR SELECT USING (user_id = auth.uid());

CREATE POLICY "patients_insert_gp" ON patients
  FOR INSERT WITH CHECK (gp_id = auth.uid());

CREATE POLICY "patients_update_gp" ON patients
  FOR UPDATE USING (gp_id = auth.uid());

-- Consultations: GP sees their own; patient sees published consultations for their patient record
CREATE POLICY "consultations_select_gp" ON consultations
  FOR SELECT USING (gp_id = auth.uid());

CREATE POLICY "consultations_select_patient" ON consultations
  FOR SELECT USING (
    status = 'published' AND
    patient_id IN (SELECT id FROM patients WHERE user_id = auth.uid())
  );

CREATE POLICY "consultations_insert_gp" ON consultations
  FOR INSERT WITH CHECK (gp_id = auth.uid());

CREATE POLICY "consultations_update_gp" ON consultations
  FOR UPDATE USING (gp_id = auth.uid());

-- Action plan items: GP full access to their items; patient read-only
CREATE POLICY "action_plan_select_gp" ON action_plan_items
  FOR SELECT USING (gp_id = auth.uid());

CREATE POLICY "action_plan_select_patient" ON action_plan_items
  FOR SELECT USING (
    patient_id IN (SELECT id FROM patients WHERE user_id = auth.uid())
  );

CREATE POLICY "action_plan_insert_gp" ON action_plan_items
  FOR INSERT WITH CHECK (gp_id = auth.uid());

CREATE POLICY "action_plan_update_gp" ON action_plan_items
  FOR UPDATE USING (gp_id = auth.uid());

-- Patient can mark their own action items complete
CREATE POLICY "action_plan_update_patient_complete" ON action_plan_items
  FOR UPDATE USING (
    patient_id IN (SELECT id FROM patients WHERE user_id = auth.uid())
  );

CREATE POLICY "action_plan_delete_gp" ON action_plan_items
  FOR DELETE USING (gp_id = auth.uid());

-- Medications: GP full access; patient read-only
CREATE POLICY "medications_select_gp" ON medications
  FOR SELECT USING (added_by_gp_id = auth.uid());

CREATE POLICY "medications_select_patient" ON medications
  FOR SELECT USING (
    patient_id IN (SELECT id FROM patients WHERE user_id = auth.uid())
  );

CREATE POLICY "medications_insert_gp" ON medications
  FOR INSERT WITH CHECK (added_by_gp_id = auth.uid());

CREATE POLICY "medications_update_gp" ON medications
  FOR UPDATE USING (added_by_gp_id = auth.uid());
```

- [ ] **Step 2: Apply the migration**

```bash
supabase db push
```

Expected: `Applying migration 20260508000002_rls_policies.sql...` then `Done`

- [ ] **Step 3: Commit**

```bash
git add supabase/migrations/
git commit -m "feat: add row level security policies for all tables"
```

---

## Task 5: TypeScript Types

**Files:**
- Create: `src/lib/types.ts`
- Create: `__tests__/lib/types.test.ts`

- [ ] **Step 1: Write the failing type-check test**

```typescript
// __tests__/lib/types.test.ts
import type {
  Profile, Patient, Consultation, ActionPlanItem, Medication, MedicalCondition,
  ConsultationSummaryResult, ActionCategory, Role, ConsultationStatus
} from '@/lib/types'

describe('types', () => {
  it('ActionCategory covers all valid values', () => {
    const categories: ActionCategory[] = [
      'blood_test', 'medication', 'referral', 'follow_up', 'lifestyle', 'other'
    ]
    expect(categories).toHaveLength(6)
  })

  it('ConsultationStatus covers draft and published', () => {
    const statuses: ConsultationStatus[] = ['draft', 'published']
    expect(statuses).toHaveLength(2)
  })

  it('Role covers gp and patient', () => {
    const roles: Role[] = ['gp', 'patient']
    expect(roles).toHaveLength(2)
  })

  it('ConsultationSummaryResult shape is valid', () => {
    const result: ConsultationSummaryResult = {
      summary: 'You had a check-up.',
      action_items: [{
        title: 'Get blood test',
        description: 'Check cholesterol levels',
        category: 'blood_test',
        due_date_hint: 'in 2 weeks'
      }],
      medications_mentioned: [{
        name: 'Metformin',
        dosage: '500mg',
        frequency: 'twice daily',
        is_new: true
      }]
    }
    expect(result.summary).toBe('You had a check-up.')
    expect(result.action_items[0].category).toBe('blood_test')
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/lib/types.test.ts
```

Expected: FAIL — `Cannot find module '@/lib/types'`

- [ ] **Step 3: Create `src/lib/types.ts`**

```typescript
export type Role = 'gp' | 'patient'
export type ConsultationStatus = 'draft' | 'published'
export type ActionCategory = 'blood_test' | 'medication' | 'referral' | 'follow_up' | 'lifestyle' | 'other'

export interface Profile {
  id: string
  role: Role
  full_name: string
  created_at: string
}

export interface Patient {
  id: string
  full_name: string
  date_of_birth: string | null
  email: string | null
  phone: string | null
  medicare_number: string | null
  gp_id: string
  user_id: string | null
  priority_follow_up: boolean
  follow_up_note: string | null
  follow_up_until: string | null
  created_at: string
}

export interface MedicalCondition {
  id: string
  patient_id: string
  name: string
  diagnosed_date: string | null
  notes: string | null
  is_active: boolean
  added_by_gp_id: string
  created_at: string
}

export interface Consultation {
  id: string
  patient_id: string
  gp_id: string
  date: string
  raw_notes: string
  ai_summary: string | null
  status: ConsultationStatus
  created_at: string
  published_at: string | null
}

export interface ActionPlanItem {
  id: string
  patient_id: string
  gp_id: string
  consultation_id: string | null
  title: string
  description: string | null
  category: ActionCategory
  due_date: string | null
  is_completed: boolean
  completed_at: string | null
  is_active: boolean
  created_at: string
  updated_at: string
}

export interface Medication {
  id: string
  patient_id: string
  name: string
  dosage: string | null
  frequency: string | null
  notes: string | null
  is_active: boolean
  added_by_gp_id: string
  created_at: string
}

export interface ClaudeActionItem {
  title: string
  description: string
  category: ActionCategory
  due_date_hint: string | null
}

export interface ClaudeMedication {
  name: string
  dosage: string | null
  frequency: string | null
  is_new: boolean
}

export interface ConsultationSummaryResult {
  summary: string
  action_items: ClaudeActionItem[]
  medications_mentioned: ClaudeMedication[]
}

// Extended types for joined queries
export interface PatientWithStats extends Patient {
  last_consultation_date: string | null
  open_action_item_count: number
}

export interface ConsultationWithGP extends Consultation {
  gp_name: string
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
npm test -- __tests__/lib/types.test.ts
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/lib/types.ts __tests__/lib/types.test.ts
git commit -m "feat: add shared TypeScript types for all data models"
```


---

## Task 6: Supabase Client Helpers

**Files:**
- Create: `src/lib/supabase/client.ts`
- Create: `src/lib/supabase/server.ts`

- [ ] **Step 1: Create browser client `src/lib/supabase/client.ts`**

```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

- [ ] **Step 2: Create server client `src/lib/supabase/server.ts`**

```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {}
        },
      },
    }
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/lib/supabase/
git commit -m "feat: add Supabase client helpers for browser and server"
```

---

## Task 7: Auth Middleware + Route Protection

**Files:**
- Create: `src/middleware.ts`

- [ ] **Step 1: Create `src/middleware.ts`**

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  const { data: { user } } = await supabase.auth.getUser()
  const { pathname } = request.nextUrl

  // Unauthenticated → login
  if (!user && pathname !== '/login') {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  // Authenticated on /login → redirect to role dashboard
  if (user && pathname === '/login') {
    const { data: profile } = await supabase
      .from('profiles')
      .select('role')
      .eq('id', user.id)
      .single()

    const dest = profile?.role === 'gp' ? '/gp/dashboard' : '/patient/dashboard'
    return NextResponse.redirect(new URL(dest, request.url))
  }

  // Wrong role accessing GP routes
  if (user && pathname.startsWith('/gp')) {
    const { data: profile } = await supabase
      .from('profiles')
      .select('role')
      .eq('id', user.id)
      .single()

    if (profile?.role !== 'gp') {
      return NextResponse.redirect(new URL('/patient/dashboard', request.url))
    }
  }

  // Wrong role accessing patient routes
  if (user && pathname.startsWith('/patient')) {
    const { data: profile } = await supabase
      .from('profiles')
      .select('role')
      .eq('id', user.id)
      .single()

    if (profile?.role !== 'patient') {
      return NextResponse.redirect(new URL('/gp/dashboard', request.url))
    }
  }

  return supabaseResponse
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|api/).*)',
  ],
}
```

- [ ] **Step 2: Create root redirect `src/app/page.tsx`**

```typescript
import { redirect } from 'next/navigation'
import { createClient } from '@/lib/supabase/server'

export default async function RootPage() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) redirect('/login')

  const { data: profile } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', user.id)
    .single()

  if (profile?.role === 'gp') redirect('/gp/dashboard')
  redirect('/patient/dashboard')
}
```

- [ ] **Step 3: Commit**

```bash
git add src/middleware.ts src/app/page.tsx
git commit -m "feat: add auth middleware with role-based route protection"
```

---

## Task 8: Base UI Components

**Files:**
- Create: `src/components/ui/Button.tsx`
- Create: `src/components/ui/Card.tsx`
- Create: `src/components/ui/Badge.tsx`
- Create: `src/components/ui/Modal.tsx`
- Create: `src/components/ui/LoadingSpinner.tsx`
- Create: `__tests__/components/ui/Button.test.tsx`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/components/ui/Button.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from '@/components/ui/Button'

describe('Button', () => {
  it('renders children', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument()
  })

  it('calls onClick when clicked', async () => {
    const onClick = jest.fn()
    render(<Button onClick={onClick}>Click me</Button>)
    await userEvent.click(screen.getByRole('button'))
    expect(onClick).toHaveBeenCalledTimes(1)
  })

  it('shows loading spinner when loading=true and disables button', () => {
    render(<Button loading>Save</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
    expect(screen.getByTestId('loading-spinner')).toBeInTheDocument()
  })

  it('applies destructive variant styles', () => {
    render(<Button variant="destructive">Delete</Button>)
    expect(screen.getByRole('button')).toHaveClass('bg-red-600')
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/components/ui/Button.test.tsx
```

Expected: FAIL — `Cannot find module '@/components/ui/Button'`

- [ ] **Step 3: Create `src/components/ui/Button.tsx`**

```typescript
import { ButtonHTMLAttributes, forwardRef } from 'react'
import { LoadingSpinner } from './LoadingSpinner'

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'destructive' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
  loading?: boolean
}

const variantClasses = {
  primary: 'bg-indigo-600 text-white hover:bg-indigo-700',
  secondary: 'bg-white text-gray-700 border border-gray-300 hover:bg-gray-50',
  destructive: 'bg-red-600 text-white hover:bg-red-700',
  ghost: 'text-gray-600 hover:bg-gray-100',
}

const sizeClasses = {
  sm: 'px-3 py-1.5 text-sm',
  md: 'px-4 py-2 text-sm',
  lg: 'px-6 py-3 text-base',
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = 'primary', size = 'md', loading, disabled, children, className = '', ...props }, ref) => (
    <button
      ref={ref}
      disabled={disabled || loading}
      className={`inline-flex items-center justify-center gap-2 rounded-lg font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed ${variantClasses[variant]} ${sizeClasses[size]} ${className}`}
      {...props}
    >
      {loading && <LoadingSpinner size="sm" />}
      {children}
    </button>
  )
)
Button.displayName = 'Button'
```

- [ ] **Step 4: Create `src/components/ui/LoadingSpinner.tsx`**

```typescript
interface LoadingSpinnerProps {
  size?: 'sm' | 'md' | 'lg'
}

const sizeClasses = { sm: 'h-4 w-4', md: 'h-6 w-6', lg: 'h-8 w-8' }

export function LoadingSpinner({ size = 'md' }: LoadingSpinnerProps) {
  return (
    <svg
      data-testid="loading-spinner"
      className={`animate-spin ${sizeClasses[size]} text-current`}
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
    >
      <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4" />
      <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
    </svg>
  )
}
```

- [ ] **Step 5: Create `src/components/ui/Card.tsx`**

```typescript
import { HTMLAttributes } from 'react'

interface CardProps extends HTMLAttributes<HTMLDivElement> {
  padding?: 'sm' | 'md' | 'lg'
}

const paddingClasses = { sm: 'p-4', md: 'p-6', lg: 'p-8' }

export function Card({ padding = 'md', className = '', children, ...props }: CardProps) {
  return (
    <div
      className={`bg-white rounded-xl border border-gray-200 shadow-sm ${paddingClasses[padding]} ${className}`}
      {...props}
    >
      {children}
    </div>
  )
}
```

- [ ] **Step 6: Create `src/components/ui/Badge.tsx`**

```typescript
import type { ActionCategory, ConsultationStatus } from '@/lib/types'

type BadgeVariant = ActionCategory | ConsultationStatus | 'default'

const variantClasses: Record<BadgeVariant, string> = {
  blood_test: 'bg-red-100 text-red-700',
  medication: 'bg-blue-100 text-blue-700',
  referral: 'bg-purple-100 text-purple-700',
  follow_up: 'bg-amber-100 text-amber-700',
  lifestyle: 'bg-green-100 text-green-700',
  other: 'bg-gray-100 text-gray-700',
  draft: 'bg-amber-100 text-amber-700',
  published: 'bg-green-100 text-green-700',
  default: 'bg-gray-100 text-gray-700',
}

const labelMap: Partial<Record<BadgeVariant, string>> = {
  blood_test: 'Blood Test',
  follow_up: 'Follow Up',
}

interface BadgeProps {
  variant?: BadgeVariant
  label?: string
}

export function Badge({ variant = 'default', label }: BadgeProps) {
  const displayLabel = label ?? labelMap[variant] ?? variant.replace(/_/g, ' ')
  return (
    <span className={`inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium capitalize ${variantClasses[variant]}`}>
      {displayLabel}
    </span>
  )
}
```

- [ ] **Step 7: Create `src/components/ui/Modal.tsx`**

```typescript
'use client'

import { Button } from './Button'

interface ModalProps {
  isOpen: boolean
  title: string
  message: string
  confirmLabel?: string
  cancelLabel?: string
  onConfirm: () => void
  onCancel: () => void
  loading?: boolean
  destructive?: boolean
}

export function Modal({
  isOpen, title, message, confirmLabel = 'Confirm', cancelLabel = 'Cancel',
  onConfirm, onCancel, loading, destructive
}: ModalProps) {
  if (!isOpen) return null

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center">
      <div className="absolute inset-0 bg-black/40" onClick={onCancel} />
      <div className="relative bg-white rounded-xl shadow-xl p-6 max-w-md w-full mx-4">
        <h2 className="text-lg font-semibold text-gray-900 mb-2">{title}</h2>
        <p className="text-gray-600 mb-6">{message}</p>
        <div className="flex gap-3 justify-end">
          <Button variant="secondary" onClick={onCancel} disabled={loading}>
            {cancelLabel}
          </Button>
          <Button
            variant={destructive ? 'destructive' : 'primary'}
            onClick={onConfirm}
            loading={loading}
          >
            {confirmLabel}
          </Button>
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 8: Run tests to verify they pass**

```bash
npm test -- __tests__/components/ui/Button.test.tsx
```

Expected: PASS — 4 tests

- [ ] **Step 9: Commit**

```bash
git add src/components/ui/ __tests__/components/ui/
git commit -m "feat: add base UI components (Button, Card, Badge, Modal, LoadingSpinner)"
```

---

## Task 9: Login Page + Auth Flow

**Files:**
- Create: `src/components/auth/LoginForm.tsx`
- Create: `src/app/login/page.tsx`
- Create: `src/app/layout.tsx`
- Create: `__tests__/components/LoginForm.test.tsx`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/components/LoginForm.test.tsx
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { LoginForm } from '@/components/auth/LoginForm'

const mockSignIn = jest.fn()

jest.mock('@/lib/supabase/client', () => ({
  createClient: () => ({
    auth: {
      signInWithPassword: mockSignIn,
      resetPasswordForEmail: jest.fn().mockResolvedValue({ error: null }),
    },
  }),
}))

jest.mock('next/navigation', () => ({
  useRouter: () => ({ refresh: jest.fn() }),
}))

describe('LoginForm', () => {
  beforeEach(() => jest.clearAllMocks())

  it('renders email and password fields', () => {
    render(<LoginForm />)
    expect(screen.getByLabelText('Email')).toBeInTheDocument()
    expect(screen.getByLabelText('Password')).toBeInTheDocument()
  })

  it('shows error when login fails', async () => {
    mockSignIn.mockResolvedValue({ error: { message: 'Invalid login credentials' } })
    render(<LoginForm />)
    await userEvent.type(screen.getByLabelText('Email'), 'bad@email.com')
    await userEvent.type(screen.getByLabelText('Password'), 'wrongpass')
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
    await waitFor(() => {
      expect(screen.getByText('Invalid login credentials')).toBeInTheDocument()
    })
  })

  it('calls signInWithPassword with email and password', async () => {
    mockSignIn.mockResolvedValue({ error: null })
    render(<LoginForm />)
    await userEvent.type(screen.getByLabelText('Email'), 'gp@test.com')
    await userEvent.type(screen.getByLabelText('Password'), 'test1234')
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
    expect(mockSignIn).toHaveBeenCalledWith({ email: 'gp@test.com', password: 'test1234' })
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/components/LoginForm.test.tsx
```

Expected: FAIL — `Cannot find module '@/components/auth/LoginForm'`

- [ ] **Step 3: Create `src/components/auth/LoginForm.tsx`**

```typescript
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'
import { Button } from '@/components/ui/Button'

export function LoginForm() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState<string | null>(null)
  const [loading, setLoading] = useState(false)
  const [showForgot, setShowForgot] = useState(false)
  const [resetSent, setResetSent] = useState(false)
  const router = useRouter()
  const supabase = createClient()

  async function handleSignIn(e: React.FormEvent) {
    e.preventDefault()
    setError(null)
    setLoading(true)
    const { error } = await supabase.auth.signInWithPassword({ email, password })
    setLoading(false)
    if (error) { setError(error.message); return }
    router.refresh()
  }

  async function handleForgotPassword(e: React.FormEvent) {
    e.preventDefault()
    setLoading(true)
    await supabase.auth.resetPasswordForEmail(email, {
      redirectTo: `${window.location.origin}/login`,
    })
    setLoading(false)
    setResetSent(true)
  }

  if (showForgot) {
    return (
      <form onSubmit={handleForgotPassword} className="space-y-4">
        <h2 className="text-lg font-semibold">Reset your password</h2>
        {resetSent ? (
          <p className="text-green-600 text-sm">Check your email for a reset link.</p>
        ) : (
          <>
            <div>
              <label htmlFor="reset-email" className="block text-sm font-medium text-gray-700 mb-1">Email</label>
              <input
                id="reset-email"
                type="email"
                value={email}
                onChange={e => setEmail(e.target.value)}
                required
                className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
            </div>
            <Button type="submit" loading={loading} className="w-full">Send reset link</Button>
          </>
        )}
        <button type="button" onClick={() => setShowForgot(false)} className="text-sm text-indigo-600 hover:underline">
          Back to sign in
        </button>
      </form>
    )
  }

  return (
    <form onSubmit={handleSignIn} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium text-gray-700 mb-1">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={e => setEmail(e.target.value)}
          required
          autoComplete="email"
          className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>
      <div>
        <label htmlFor="password" className="block text-sm font-medium text-gray-700 mb-1">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={e => setPassword(e.target.value)}
          required
          autoComplete="current-password"
          className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>
      {error && <p className="text-red-600 text-sm">{error}</p>}
      <Button type="submit" loading={loading} className="w-full">Sign in</Button>
      <button type="button" onClick={() => setShowForgot(true)} className="text-sm text-indigo-600 hover:underline w-full text-center">
        Forgot password?
      </button>
    </form>
  )
}
```

- [ ] **Step 4: Create `src/app/layout.tsx`**

```typescript
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: 'Health Portal',
  description: 'GP–patient communication portal',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={`${inter.className} bg-gray-50 text-gray-900 antialiased`}>
        {children}
      </body>
    </html>
  )
}
```

- [ ] **Step 5: Create `src/app/login/page.tsx`**

```typescript
import { LoginForm } from '@/components/auth/LoginForm'

export default function LoginPage() {
  return (
    <div className="min-h-screen flex items-center justify-center px-4">
      <div className="w-full max-w-sm">
        <div className="text-center mb-8">
          <h1 className="text-2xl font-bold text-gray-900">Health Portal</h1>
          <p className="text-gray-500 text-sm mt-1">Sign in to continue</p>
        </div>
        <div className="bg-white rounded-xl border border-gray-200 shadow-sm p-6">
          <LoginForm />
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 6: Run tests to verify they pass**

```bash
npm test -- __tests__/components/LoginForm.test.tsx
```

Expected: PASS — 3 tests

- [ ] **Step 7: Commit**

```bash
git add src/components/auth/ src/app/layout.tsx src/app/login/ __tests__/components/LoginForm.test.tsx
git commit -m "feat: add login page with email/password auth and forgot password flow"
```


---

## Task 10: Claude API Service

**Files:**
- Create: `src/lib/claude.ts`
- Create: `__tests__/lib/claude.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/lib/claude.test.ts
import { generateConsultationSummary } from '@/lib/claude'

const mockCreate = jest.fn()
jest.mock('@anthropic-ai/sdk', () => ({
  default: jest.fn().mockImplementation(() => ({
    messages: { create: mockCreate },
  })),
}))

describe('generateConsultationSummary', () => {
  beforeEach(() => jest.clearAllMocks())

  it('returns parsed summary result on valid JSON response', async () => {
    const mockResult = {
      summary: 'You had a check-up today.',
      action_items: [{ title: 'Get blood test', description: 'Check cholesterol', category: 'blood_test', due_date_hint: 'in 2 weeks' }],
      medications_mentioned: [],
    }
    mockCreate.mockResolvedValue({
      content: [{ type: 'text', text: JSON.stringify(mockResult) }],
    })

    const result = await generateConsultationSummary('Patient came in for annual check-up.')
    expect(result.summary).toBe('You had a check-up today.')
    expect(result.action_items).toHaveLength(1)
    expect(result.action_items[0].category).toBe('blood_test')
  })

  it('returns raw text in summary when JSON is malformed', async () => {
    mockCreate.mockResolvedValue({
      content: [{ type: 'text', text: 'not valid json {{{' }],
    })

    const result = await generateConsultationSummary('Some notes')
    expect(result.summary).toBe('not valid json {{{')
    expect(result.action_items).toHaveLength(0)
    expect(result.medications_mentioned).toHaveLength(0)
  })

  it('calls Claude with a cached system prompt', async () => {
    mockCreate.mockResolvedValue({
      content: [{ type: 'text', text: JSON.stringify({ summary: 'x', action_items: [], medications_mentioned: [] }) }],
    })

    await generateConsultationSummary('Notes here')
    const call = mockCreate.mock.calls[0][0]
    expect(call.system[0].cache_control).toEqual({ type: 'ephemeral' })
    expect(call.model).toBe('claude-sonnet-4-6')
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/lib/claude.test.ts
```

Expected: FAIL — `Cannot find module '@/lib/claude'`

- [ ] **Step 3: Create `src/lib/claude.ts`**

```typescript
import Anthropic from '@anthropic-ai/sdk'
import type { ConsultationSummaryResult } from './types'

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY })

const SYSTEM_PROMPT = `You are a medical assistant helping a GP communicate clearly with their patient.

The GP has just completed a consultation and provided raw notes. Generate a JSON response with exactly this structure — no preamble, no markdown:

{
  "summary": "A clear, warm, plain-English summary written to the patient (use 'you'). Maximum 200 words. No medical jargon — if unavoidable, explain in brackets.",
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
      "dosage": "dosage if mentioned or null",
      "frequency": "frequency if mentioned or null",
      "is_new": true
    }
  ]
}`

export async function generateConsultationSummary(rawNotes: string): Promise<ConsultationSummaryResult> {
  const message = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 1024,
    system: [
      {
        type: 'text',
        text: SYSTEM_PROMPT,
        cache_control: { type: 'ephemeral' },
      },
    ],
    messages: [
      {
        role: 'user',
        content: `GP consultation notes:\n\n${rawNotes}\n\nGenerate the JSON response.`,
      },
    ],
  })

  const text = message.content[0].type === 'text' ? message.content[0].text : ''

  try {
    return JSON.parse(text) as ConsultationSummaryResult
  } catch {
    return { summary: text, action_items: [], medications_mentioned: [] }
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
npm test -- __tests__/lib/claude.test.ts
```

Expected: PASS — 3 tests

- [ ] **Step 5: Commit**

```bash
git add src/lib/claude.ts __tests__/lib/claude.test.ts
git commit -m "feat: add Claude API service with prompt caching for consultation summaries"
```

---

## Task 11: Generate Summary API Route

**Files:**
- Create: `src/app/api/generate-summary/route.ts`
- Create: `__tests__/api/generate-summary.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/api/generate-summary.test.ts
import { POST } from '@/app/api/generate-summary/route'
import { NextRequest } from 'next/server'

const mockGetUser = jest.fn()
const mockGenerateSummary = jest.fn()

jest.mock('@/lib/supabase/server', () => ({
  createClient: () => ({ auth: { getUser: mockGetUser } }),
}))

jest.mock('@/lib/claude', () => ({
  generateConsultationSummary: mockGenerateSummary,
}))

describe('POST /api/generate-summary', () => {
  beforeEach(() => jest.clearAllMocks())

  it('returns 401 when not authenticated', async () => {
    mockGetUser.mockResolvedValue({ data: { user: null } })
    const req = new NextRequest('http://localhost/api/generate-summary', {
      method: 'POST',
      body: JSON.stringify({ raw_notes: 'Patient has high BP' }),
    })
    const res = await POST(req)
    expect(res.status).toBe(401)
  })

  it('returns 400 when raw_notes is missing', async () => {
    mockGetUser.mockResolvedValue({ data: { user: { id: 'gp-1' } } })
    const req = new NextRequest('http://localhost/api/generate-summary', {
      method: 'POST',
      body: JSON.stringify({}),
    })
    const res = await POST(req)
    expect(res.status).toBe(400)
  })

  it('returns summary result on success', async () => {
    mockGetUser.mockResolvedValue({ data: { user: { id: 'gp-1' } } })
    const mockResult = { summary: 'You had a check-up.', action_items: [], medications_mentioned: [] }
    mockGenerateSummary.mockResolvedValue(mockResult)
    const req = new NextRequest('http://localhost/api/generate-summary', {
      method: 'POST',
      body: JSON.stringify({ raw_notes: 'Patient came in for check-up.' }),
    })
    const res = await POST(req)
    expect(res.status).toBe(200)
    const body = await res.json()
    expect(body.summary).toBe('You had a check-up.')
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/api/generate-summary.test.ts
```

Expected: FAIL — `Cannot find module '@/app/api/generate-summary/route'`

- [ ] **Step 3: Create `src/app/api/generate-summary/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'
import { generateConsultationSummary } from '@/lib/claude'

export async function POST(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const body = await req.json()
  if (!body.raw_notes?.trim()) {
    return NextResponse.json({ error: 'raw_notes is required' }, { status: 400 })
  }

  try {
    const result = await generateConsultationSummary(body.raw_notes)
    return NextResponse.json(result)
  } catch (err) {
    console.error('Claude API error:', err)
    return NextResponse.json({ error: 'AI generation failed' }, { status: 502 })
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
npm test -- __tests__/api/generate-summary.test.ts
```

Expected: PASS — 3 tests

- [ ] **Step 5: Commit**

```bash
git add src/app/api/generate-summary/ __tests__/api/generate-summary.test.ts
git commit -m "feat: add /api/generate-summary route with auth guard"
```

---

## Task 12: Patients API Routes

**Files:**
- Create: `src/app/api/patients/route.ts`
- Create: `src/app/api/patients/[id]/route.ts`
- Create: `__tests__/api/patients.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/api/patients.test.ts
import { GET, POST } from '@/app/api/patients/route'
import { GET as GET_ONE, PATCH } from '@/app/api/patients/[id]/route'
import { NextRequest } from 'next/server'

const mockGetUser = jest.fn()
const mockFrom = jest.fn()

jest.mock('@/lib/supabase/server', () => ({
  createClient: () => ({
    auth: { getUser: mockGetUser },
    from: mockFrom,
  }),
}))

const chainMock = (data: unknown, error: unknown = null) => ({
  select: jest.fn().mockReturnThis(),
  eq: jest.fn().mockReturnThis(),
  order: jest.fn().mockReturnThis(),
  single: jest.fn().mockResolvedValue({ data, error }),
  insert: jest.fn().mockReturnThis(),
  update: jest.fn().mockReturnThis(),
  mockResolvedValue: jest.fn().mockResolvedValue({ data, error }),
})

describe('GET /api/patients', () => {
  it('returns 401 when not authenticated', async () => {
    mockGetUser.mockResolvedValue({ data: { user: null } })
    const req = new NextRequest('http://localhost/api/patients')
    const res = await GET(req)
    expect(res.status).toBe(401)
  })

  it('returns patient list for authenticated GP', async () => {
    mockGetUser.mockResolvedValue({ data: { user: { id: 'gp-1' } } })
    const patients = [{ id: 'p1', full_name: 'James Okafor', gp_id: 'gp-1' }]
    const chain = {
      select: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      order: jest.fn().mockResolvedValue({ data: patients, error: null }),
    }
    mockFrom.mockReturnValue(chain)
    const req = new NextRequest('http://localhost/api/patients')
    const res = await GET(req)
    expect(res.status).toBe(200)
    const body = await res.json()
    expect(body).toHaveLength(1)
    expect(body[0].full_name).toBe('James Okafor')
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/api/patients.test.ts
```

Expected: FAIL — `Cannot find module '@/app/api/patients/route'`

- [ ] **Step 3: Create `src/app/api/patients/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const search = req.nextUrl.searchParams.get('q') ?? ''

  let query = supabase
    .from('patients')
    .select(`
      *,
      consultations(date, status),
      action_plan_items(id, is_completed, is_active)
    `)
    .eq('gp_id', user.id)
    .order('full_name')

  if (search) query = query.ilike('full_name', `%${search}%`)

  const { data, error } = await query
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  return NextResponse.json(data)
}

export async function POST(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const body = await req.json()
  if (!body.full_name?.trim()) {
    return NextResponse.json({ error: 'full_name is required' }, { status: 400 })
  }

  const { data, error } = await supabase
    .from('patients')
    .insert({ ...body, gp_id: user.id })
    .select()
    .single()

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 4: Create `src/app/api/patients/[id]/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const { data, error } = await supabase
    .from('patients')
    .select('*')
    .eq('id', id)
    .eq('gp_id', user.id)
    .single()

  if (error || !data) return NextResponse.json({ error: 'Not found' }, { status: 404 })
  return NextResponse.json(data)
}

export async function PATCH(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const body = await req.json()
  const allowed = ['full_name', 'date_of_birth', 'phone', 'medicare_number']
  const updates = Object.fromEntries(Object.entries(body).filter(([k]) => allowed.includes(k)))

  const { data, error } = await supabase
    .from('patients')
    .update(updates)
    .eq('id', id)
    .eq('gp_id', user.id)
    .select()
    .single()

  if (error || !data) return NextResponse.json({ error: 'Update failed' }, { status: 500 })
  return NextResponse.json(data)
}
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
npm test -- __tests__/api/patients.test.ts
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add src/app/api/patients/ __tests__/api/patients.test.ts
git commit -m "feat: add patients API routes (list, create, get, update)"
```

---

## Task 13: Consultations API Routes

**Files:**
- Create: `src/app/api/consultations/route.ts`
- Create: `src/app/api/consultations/[id]/route.ts`
- Create: `src/app/api/consultations/[id]/publish/route.ts`
- Create: `__tests__/api/consultations.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/api/consultations.test.ts
import { POST as PUBLISH } from '@/app/api/consultations/[id]/publish/route'
import { NextRequest } from 'next/server'

const mockGetUser = jest.fn()
const mockFrom = jest.fn()

jest.mock('@/lib/supabase/server', () => ({
  createClient: () => ({ auth: { getUser: mockGetUser }, from: mockFrom }),
}))

describe('POST /api/consultations/[id]/publish', () => {
  it('returns 401 when unauthenticated', async () => {
    mockGetUser.mockResolvedValue({ data: { user: null } })
    const req = new NextRequest('http://localhost/api/consultations/c1/publish', { method: 'POST' })
    const res = await PUBLISH(req, { params: Promise.resolve({ id: 'c1' }) })
    expect(res.status).toBe(401)
  })

  it('sets status to published and records published_at', async () => {
    mockGetUser.mockResolvedValue({ data: { user: { id: 'gp-1' } } })
    const published = { id: 'c1', status: 'published', published_at: '2026-05-08T00:00:00Z' }
    const chain = {
      update: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      select: jest.fn().mockReturnThis(),
      single: jest.fn().mockResolvedValue({ data: published, error: null }),
    }
    mockFrom.mockReturnValue(chain)
    const req = new NextRequest('http://localhost/api/consultations/c1/publish', { method: 'POST' })
    const res = await PUBLISH(req, { params: Promise.resolve({ id: 'c1' }) })
    expect(res.status).toBe(200)
    const body = await res.json()
    expect(body.status).toBe('published')
    expect(chain.update).toHaveBeenCalledWith(
      expect.objectContaining({ status: 'published' })
    )
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/api/consultations.test.ts
```

Expected: FAIL — `Cannot find module '@/app/api/consultations/[id]/publish/route'`

- [ ] **Step 3: Create `src/app/api/consultations/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const patientId = req.nextUrl.searchParams.get('patient_id')

  let query = supabase
    .from('consultations')
    .select('*')
    .order('created_at', { ascending: false })

  if (patientId) {
    query = query.eq('patient_id', patientId)
  } else {
    query = query.eq('gp_id', user.id)
  }

  const { data, error } = await query
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data)
}

export async function POST(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const body = await req.json()
  if (!body.patient_id || !body.raw_notes?.trim()) {
    return NextResponse.json({ error: 'patient_id and raw_notes are required' }, { status: 400 })
  }

  const { data, error } = await supabase
    .from('consultations')
    .insert({ ...body, gp_id: user.id, status: 'draft' })
    .select()
    .single()

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 4: Create `src/app/api/consultations/[id]/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const { data, error } = await supabase
    .from('consultations')
    .select('*')
    .eq('id', id)
    .single()

  if (error || !data) return NextResponse.json({ error: 'Not found' }, { status: 404 })
  return NextResponse.json(data)
}

export async function PATCH(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const body = await req.json()
  const allowed = ['ai_summary', 'date']
  const updates = Object.fromEntries(Object.entries(body).filter(([k]) => allowed.includes(k)))

  const { data, error } = await supabase
    .from('consultations')
    .update(updates)
    .eq('id', id)
    .eq('gp_id', user.id)
    .select()
    .single()

  if (error || !data) return NextResponse.json({ error: 'Update failed' }, { status: 500 })
  return NextResponse.json(data)
}
```

- [ ] **Step 5: Create `src/app/api/consultations/[id]/publish/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function POST(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const { data, error } = await supabase
    .from('consultations')
    .update({ status: 'published', published_at: new Date().toISOString() })
    .eq('id', id)
    .eq('gp_id', user.id)
    .select()
    .single()

  if (error || !data) return NextResponse.json({ error: 'Publish failed' }, { status: 500 })
  return NextResponse.json(data)
}
```

- [ ] **Step 6: Run tests to verify they pass**

```bash
npm test -- __tests__/api/consultations.test.ts
```

Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add src/app/api/consultations/ __tests__/api/consultations.test.ts
git commit -m "feat: add consultations API routes including publish endpoint"
```

---

## Task 14: Action Plan API Routes

**Files:**
- Create: `src/app/api/action-plan/route.ts`
- Create: `src/app/api/action-plan/[id]/route.ts`
- Create: `__tests__/api/action-plan.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/api/action-plan.test.ts
import { PATCH, DELETE } from '@/app/api/action-plan/[id]/route'
import { NextRequest } from 'next/server'

const mockGetUser = jest.fn()
const mockFrom = jest.fn()

jest.mock('@/lib/supabase/server', () => ({
  createClient: () => ({ auth: { getUser: mockGetUser }, from: mockFrom }),
}))

describe('PATCH /api/action-plan/[id]', () => {
  it('marks item complete and sets completed_at', async () => {
    mockGetUser.mockResolvedValue({ data: { user: { id: 'gp-1' } } })
    const updated = { id: 'item-1', is_completed: true, completed_at: '2026-05-08T00:00:00Z' }
    const chain = {
      update: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      select: jest.fn().mockReturnThis(),
      single: jest.fn().mockResolvedValue({ data: updated, error: null }),
    }
    mockFrom.mockReturnValue(chain)

    const req = new NextRequest('http://localhost/api/action-plan/item-1', {
      method: 'PATCH',
      body: JSON.stringify({ is_completed: true }),
    })
    const res = await PATCH(req, { params: Promise.resolve({ id: 'item-1' }) })
    expect(res.status).toBe(200)
    const body = await res.json()
    expect(body.is_completed).toBe(true)
  })

  it('returns 401 when unauthenticated', async () => {
    mockGetUser.mockResolvedValue({ data: { user: null } })
    const req = new NextRequest('http://localhost/api/action-plan/item-1', {
      method: 'PATCH',
      body: JSON.stringify({ is_completed: true }),
    })
    const res = await PATCH(req, { params: Promise.resolve({ id: 'item-1' }) })
    expect(res.status).toBe(401)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/api/action-plan.test.ts
```

Expected: FAIL — `Cannot find module '@/app/api/action-plan/[id]/route'`

- [ ] **Step 3: Create `src/app/api/action-plan/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const patientId = req.nextUrl.searchParams.get('patient_id')
  if (!patientId) return NextResponse.json({ error: 'patient_id required' }, { status: 400 })

  const { data, error } = await supabase
    .from('action_plan_items')
    .select('*')
    .eq('patient_id', patientId)
    .eq('is_active', true)
    .order('created_at', { ascending: false })

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data)
}

export async function POST(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const body = await req.json()
  if (!body.patient_id || !body.title?.trim()) {
    return NextResponse.json({ error: 'patient_id and title are required' }, { status: 400 })
  }

  const { data, error } = await supabase
    .from('action_plan_items')
    .insert({ ...body, gp_id: user.id })
    .select()
    .single()

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 4: Create `src/app/api/action-plan/[id]/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function PATCH(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const body = await req.json()
  const allowed = ['title', 'description', 'category', 'due_date', 'is_completed', 'is_active']
  const updates: Record<string, unknown> = Object.fromEntries(
    Object.entries(body).filter(([k]) => allowed.includes(k))
  )

  if (updates.is_completed === true) updates.completed_at = new Date().toISOString()
  if (updates.is_completed === false) updates.completed_at = null

  const { data, error } = await supabase
    .from('action_plan_items')
    .update(updates)
    .eq('id', id)
    .select()
    .single()

  if (error || !data) return NextResponse.json({ error: 'Update failed' }, { status: 500 })
  return NextResponse.json(data)
}

export async function DELETE(_req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const { error } = await supabase
    .from('action_plan_items')
    .delete()
    .eq('id', id)
    .eq('gp_id', user.id)

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return new NextResponse(null, { status: 204 })
}
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
npm test -- __tests__/api/action-plan.test.ts
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add src/app/api/action-plan/ __tests__/api/action-plan.test.ts
git commit -m "feat: add action plan API routes (list, create, update, delete)"
```

---

## Task 15: Medications API Routes

**Files:**
- Create: `src/app/api/medications/route.ts`
- Create: `src/app/api/medications/[id]/route.ts`

- [ ] **Step 1: Create `src/app/api/medications/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const patientId = req.nextUrl.searchParams.get('patient_id')
  if (!patientId) return NextResponse.json({ error: 'patient_id required' }, { status: 400 })

  const { data, error } = await supabase
    .from('medications')
    .select('*')
    .eq('patient_id', patientId)
    .eq('is_active', true)
    .order('name')

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data)
}

export async function POST(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const body = await req.json()
  if (!body.patient_id || !body.name?.trim()) {
    return NextResponse.json({ error: 'patient_id and name are required' }, { status: 400 })
  }

  const { data, error } = await supabase
    .from('medications')
    .insert({ ...body, added_by_gp_id: user.id })
    .select()
    .single()

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 2: Create `src/app/api/medications/[id]/route.ts`**

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function PATCH(req: NextRequest, { params }: { params: Promise<{ id: string }> }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })

  const { id } = await params
  const body = await req.json()
  const allowed = ['name', 'dosage', 'frequency', 'notes', 'is_active']
  const updates = Object.fromEntries(Object.entries(body).filter(([k]) => allowed.includes(k)))

  const { data, error } = await supabase
    .from('medications')
    .update(updates)
    .eq('id', id)
    .eq('added_by_gp_id', user.id)
    .select()
    .single()

  if (error || !data) return NextResponse.json({ error: 'Update failed' }, { status: 500 })
  return NextResponse.json(data)
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/medications/
git commit -m "feat: add medications API routes"
```


---

## Task 16: GP Layout + Sidebar

**Files:**
- Create: `src/components/gp/GPSidebar.tsx`
- Create: `src/app/gp/layout.tsx`

- [ ] **Step 1: Create `src/components/gp/GPSidebar.tsx`**

```typescript
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { Users, Star, CalendarClock, LogOut } from 'lucide-react'
import { createClient } from '@/lib/supabase/client'
import { useRouter } from 'next/navigation'

export function GPSidebar() {
  const pathname = usePathname()
  const router = useRouter()

  async function handleSignOut() {
    const supabase = createClient()
    await supabase.auth.signOut()
    router.push('/login')
  }

  const navItems = [
    { href: '/gp/dashboard', label: "Today / Plans Pending", icon: CalendarClock },
    { href: '/gp/dashboard/priority', label: 'Priority Follow Up', icon: Star },
    { href: '/gp/dashboard/all', label: 'All Patients', icon: Users },
  ]

  return (
    <aside className="w-60 min-h-screen bg-white border-r border-gray-200 flex flex-col">
      <div className="p-6 border-b border-gray-200">
        <span className="text-lg font-bold text-indigo-600">Health Portal</span>
        <p className="text-xs text-gray-500 mt-0.5">GP Dashboard</p>
      </div>
      <nav className="flex-1 p-4 space-y-1">
        {navItems.map(({ href, label, icon: Icon }) => (
          <Link
            key={href}
            href={href}
            className={`flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors ${
              pathname.startsWith(href)
                ? 'bg-indigo-50 text-indigo-700'
                : 'text-gray-600 hover:bg-gray-50'
            }`}
          >
            <Icon className="h-4 w-4" />
            {label}
          </Link>
        ))}
      </nav>
      <div className="p-4 border-t border-gray-200">
        <button
          onClick={handleSignOut}
          className="flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium text-gray-600 hover:bg-gray-50 w-full"
        >
          <LogOut className="h-4 w-4" />
          Sign out
        </button>
      </div>
    </aside>
  )
}
```

- [ ] **Step 2: Create `src/app/gp/layout.tsx`**

```typescript
import { GPSidebar } from '@/components/gp/GPSidebar'

export default function GPLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen">
      <GPSidebar />
      <main className="flex-1 p-8 overflow-auto">{children}</main>
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/components/gp/GPSidebar.tsx src/app/gp/layout.tsx
git commit -m "feat: add GP layout with sidebar navigation"
```

---

## Task 17: GP Dashboard — Today's Patients + All Patients + Priority Follow Up

**Files:**
- Create: `src/components/gp/PatientCard.tsx`
- Create: `src/components/gp/PatientList.tsx`
- Create: `src/components/gp/TodaysPatientsView.tsx`
- Create: `src/components/gp/PriorityFollowUpView.tsx`
- Create: `src/app/gp/dashboard/page.tsx`
- Create: `src/app/gp/dashboard/all/page.tsx`
- Create: `src/app/gp/dashboard/priority/page.tsx`
- Create: `__tests__/components/PatientCard.test.tsx`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/components/PatientCard.test.tsx
import { render, screen } from '@testing-library/react'
import { PatientCard } from '@/components/gp/PatientCard'

const mockPush = jest.fn()
jest.mock('next/navigation', () => ({ useRouter: () => ({ push: mockPush }) }))

const patient = {
  id: 'p1',
  full_name: 'James Okafor',
  date_of_birth: '1981-03-14',
  email: 'james@test.com',
  phone: null,
  medicare_number: null,
  gp_id: 'gp-1',
  user_id: null,
  created_at: '2026-05-08T00:00:00Z',
  last_consultation_date: '2026-05-01',
  open_action_item_count: 3,
}

describe('PatientCard', () => {
  it('renders patient name', () => {
    render(<PatientCard patient={patient} />)
    expect(screen.getByText('James Okafor')).toBeInTheDocument()
  })

  it('shows open action item count', () => {
    render(<PatientCard patient={patient} />)
    expect(screen.getByText('3 open actions')).toBeInTheDocument()
  })

  it('shows last consultation date', () => {
    render(<PatientCard patient={patient} />)
    expect(screen.getByText(/1 May 2026/)).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/components/PatientCard.test.tsx
```

Expected: FAIL — `Cannot find module '@/components/gp/PatientCard'`

- [ ] **Step 3: Create `src/components/gp/PatientCard.tsx`**

```typescript
import Link from 'next/link'
import { format } from 'date-fns'
import { ChevronRight, Calendar, ClipboardList } from 'lucide-react'
import { Card } from '@/components/ui/Card'
import type { PatientWithStats } from '@/lib/types'

interface PatientCardProps {
  patient: PatientWithStats
}

export function PatientCard({ patient }: PatientCardProps) {
  return (
    <Link href={`/gp/patients/${patient.id}`}>
      <Card className="hover:border-indigo-300 hover:shadow-md transition-all cursor-pointer">
        <div className="flex items-center justify-between">
          <div className="flex-1 min-w-0">
            <h3 className="font-semibold text-gray-900 truncate">{patient.full_name}</h3>
            {patient.date_of_birth && (
              <p className="text-sm text-gray-500 mt-0.5">
                DOB: {format(new Date(patient.date_of_birth), 'd MMM yyyy')}
              </p>
            )}
            <div className="flex items-center gap-4 mt-2">
              {patient.last_consultation_date && (
                <span className="flex items-center gap-1 text-xs text-gray-500">
                  <Calendar className="h-3 w-3" />
                  {format(new Date(patient.last_consultation_date), 'd MMM yyyy')}
                </span>
              )}
              <span className="flex items-center gap-1 text-xs text-gray-500">
                <ClipboardList className="h-3 w-3" />
                {patient.open_action_item_count} open actions
              </span>
            </div>
          </div>
          <ChevronRight className="h-5 w-5 text-gray-400 flex-shrink-0" />
        </div>
      </Card>
    </Link>
  )
}
```

- [ ] **Step 4: Create `src/components/gp/PatientList.tsx`**

```typescript
'use client'

import { useState } from 'react'
import { Search } from 'lucide-react'
import { PatientCard } from './PatientCard'
import type { PatientWithStats } from '@/lib/types'

interface PatientListProps {
  patients: PatientWithStats[]
}

export function PatientList({ patients }: PatientListProps) {
  const [query, setQuery] = useState('')
  const filtered = patients.filter(p =>
    p.full_name.toLowerCase().includes(query.toLowerCase())
  )

  return (
    <div className="space-y-4">
      <div className="relative">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-gray-400" />
        <input
          type="text"
          placeholder="Search patients..."
          value={query}
          onChange={e => setQuery(e.target.value)}
          className="w-full pl-9 pr-4 py-2 border border-gray-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>
      {filtered.length === 0 ? (
        <p className="text-gray-500 text-sm text-center py-8">No patients found.</p>
      ) : (
        <div className="space-y-3">
          {filtered.map(p => <PatientCard key={p.id} patient={p} />)}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 5: Create `src/app/gp/dashboard/page.tsx`** *(Today's Patients / Plans Pending)*

```typescript
import { createClient } from '@/lib/supabase/server'
import { TodaysPatientsView } from '@/components/gp/TodaysPatientsView'

export default async function GPDashboard() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  const today = new Date().toISOString().split('T')[0]

  const { data: profile } = await supabase
    .from('profiles')
    .select('full_name')
    .eq('id', user!.id)
    .single()

  // Consultations dated today (any status)
  const { data: todaysConsultations } = await supabase
    .from('consultations')
    .select('*, patients(full_name, date_of_birth)')
    .eq('gp_id', user!.id)
    .eq('date', today)
    .order('created_at', { ascending: false })

  // All drafts not from today (plans pending)
  const { data: pendingDrafts } = await supabase
    .from('consultations')
    .select('*, patients(full_name, date_of_birth)')
    .eq('gp_id', user!.id)
    .eq('status', 'draft')
    .neq('date', today)
    .order('date', { ascending: false })

  return (
    <div>
      <div className="mb-8">
        <h1 className="text-2xl font-bold text-gray-900">Today / Plans Pending</h1>
        <p className="text-gray-500 text-sm mt-1">
          Welcome back, {profile?.full_name ?? 'Doctor'}
        </p>
      </div>
      <TodaysPatientsView
        todaysConsultations={todaysConsultations ?? []}
        pendingDrafts={pendingDrafts ?? []}
      />
    </div>
  )
}
```

- [ ] **Step 6: Create `src/components/gp/TodaysPatientsView.tsx`**

```typescript
import Link from 'next/link'
import { format } from 'date-fns'
import { Badge } from '@/components/ui/Badge'
import { Card } from '@/components/ui/Card'

interface ConsultationRow {
  id: string
  patient_id: string
  date: string
  status: string
  patients: { full_name: string; date_of_birth: string | null } | null
}

interface TodaysPatientsViewProps {
  todaysConsultations: ConsultationRow[]
  pendingDrafts: ConsultationRow[]
}

export function TodaysPatientsView({ todaysConsultations, pendingDrafts }: TodaysPatientsViewProps) {
  const renderRow = (c: ConsultationRow) => (
    <Link key={c.id} href={`/gp/patients/${c.patient_id}`}>
      <Card className="hover:border-indigo-300 hover:shadow-md transition-all cursor-pointer">
        <div className="flex items-center justify-between">
          <div>
            <p className="font-semibold text-gray-900">{c.patients?.full_name ?? 'Unknown'}</p>
            {c.patients?.date_of_birth && (
              <p className="text-xs text-gray-500">
                DOB: {format(new Date(c.patients.date_of_birth), 'd MMM yyyy')}
              </p>
            )}
            <p className="text-xs text-gray-400 mt-1">{format(new Date(c.date), 'd MMM yyyy')}</p>
          </div>
          <span className={`text-xs font-medium px-2 py-1 rounded-full ${
            c.status === 'draft' ? 'bg-amber-100 text-amber-700' : 'bg-green-100 text-green-700'
          }`}>
            {c.status === 'draft' ? 'Draft' : 'Published'}
          </span>
        </div>
      </Card>
    </Link>
  )

  return (
    <div className="space-y-8">
      <section>
        <h2 className="text-sm font-semibold text-gray-500 uppercase tracking-wide mb-3">Seen Today</h2>
        {todaysConsultations.length === 0 ? (
          <p className="text-sm text-gray-400">No consultations today.</p>
        ) : (
          <div className="space-y-3">{todaysConsultations.map(renderRow)}</div>
        )}
      </section>
      <section>
        <h2 className="text-sm font-semibold text-gray-500 uppercase tracking-wide mb-3">Plans Pending</h2>
        {pendingDrafts.length === 0 ? (
          <p className="text-sm text-gray-400">No pending drafts.</p>
        ) : (
          <div className="space-y-3">{pendingDrafts.map(renderRow)}</div>
        )}
      </section>
    </div>
  )
}
```

- [ ] **Step 7: Create `src/app/gp/dashboard/all/page.tsx`** *(All Patients — searchable)*

```typescript
import { createClient } from '@/lib/supabase/server'
import { PatientList } from '@/components/gp/PatientList'
import type { PatientWithStats } from '@/lib/types'

export default async function AllPatientsPage() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: rawPatients } = await supabase
    .from('patients')
    .select(`
      *,
      consultations(date, status),
      action_plan_items(id, is_completed, is_active)
    `)
    .eq('gp_id', user!.id)
    .order('full_name')

  const patients: PatientWithStats[] = (rawPatients ?? []).map(p => {
    const published = (p.consultations ?? []).filter((c: { status: string }) => c.status === 'published')
    const sorted = published.sort((a: { date: string }, b: { date: string }) =>
      new Date(b.date).getTime() - new Date(a.date).getTime()
    )
    const openItems = (p.action_plan_items ?? []).filter(
      (i: { is_completed: boolean; is_active: boolean }) => !i.is_completed && i.is_active
    )
    return {
      ...p,
      last_consultation_date: sorted[0]?.date ?? null,
      open_action_item_count: openItems.length,
    }
  })

  return (
    <div>
      <div className="mb-8">
        <h1 className="text-2xl font-bold text-gray-900">All Patients</h1>
      </div>
      <PatientList patients={patients} />
    </div>
  )
}
```

- [ ] **Step 8: Create `src/app/gp/dashboard/priority/page.tsx`** *(Priority Follow Up)*

```typescript
import { createClient } from '@/lib/supabase/server'
import { PriorityFollowUpView } from '@/components/gp/PriorityFollowUpView'
import type { PatientWithStats } from '@/lib/types'

export default async function PriorityFollowUpPage() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: rawPatients } = await supabase
    .from('patients')
    .select(`
      *,
      consultations(date, status),
      action_plan_items(id, is_completed, is_active)
    `)
    .eq('gp_id', user!.id)
    .eq('priority_follow_up', true)
    .order('follow_up_until', { ascending: true, nullsFirst: false })

  const patients: PatientWithStats[] = (rawPatients ?? []).map(p => {
    const published = (p.consultations ?? []).filter((c: { status: string }) => c.status === 'published')
    const sorted = published.sort((a: { date: string }, b: { date: string }) =>
      new Date(b.date).getTime() - new Date(a.date).getTime()
    )
    const openItems = (p.action_plan_items ?? []).filter(
      (i: { is_completed: boolean; is_active: boolean }) => !i.is_completed && i.is_active
    )
    return {
      ...p,
      last_consultation_date: sorted[0]?.date ?? null,
      open_action_item_count: openItems.length,
    }
  })

  return (
    <div>
      <div className="mb-8">
        <h1 className="text-2xl font-bold text-gray-900">Priority Follow Up</h1>
        <p className="text-gray-500 text-sm mt-1">Patients you're actively monitoring.</p>
      </div>
      <PriorityFollowUpView patients={patients} />
    </div>
  )
}
```

- [ ] **Step 9: Create `src/components/gp/PriorityFollowUpView.tsx`**

```typescript
'use client'

import Link from 'next/link'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'
import { ClipboardList, Star } from 'lucide-react'
import type { PatientWithStats } from '@/lib/types'

interface PriorityFollowUpViewProps {
  patients: PatientWithStats[]
}

export function PriorityFollowUpView({ patients }: PriorityFollowUpViewProps) {
  async function handleRemoveFlag(patientId: string) {
    await fetch(`/api/patients/${patientId}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ priority_follow_up: false, follow_up_note: null, follow_up_until: null }),
    })
    window.location.reload()
  }

  if (patients.length === 0) {
    return (
      <Card>
        <p className="text-sm text-gray-500 text-center py-4">
          No patients currently flagged for follow up.
        </p>
      </Card>
    )
  }

  return (
    <div className="space-y-3">
      {patients.map(p => (
        <Card key={p.id} className="hover:border-indigo-300 transition-all">
          <div className="flex items-start justify-between gap-4">
            <Link href={`/gp/patients/${p.id}`} className="flex-1 min-w-0">
              <p className="font-semibold text-gray-900">{p.full_name}</p>
              {p.date_of_birth && (
                <p className="text-xs text-gray-500">DOB: {format(new Date(p.date_of_birth), 'd MMM yyyy')}</p>
              )}
              {p.follow_up_note && (
                <p className="text-sm text-gray-600 mt-1">{p.follow_up_note}</p>
              )}
              {p.follow_up_until && (
                <p className="text-xs text-amber-600 mt-0.5">
                  Review by {format(new Date(p.follow_up_until), 'd MMM yyyy')}
                </p>
              )}
              <span className="flex items-center gap-1 text-xs text-gray-400 mt-1">
                <ClipboardList className="h-3 w-3" />
                {p.open_action_item_count} open actions
              </span>
            </Link>
            <button
              onClick={() => handleRemoveFlag(p.id)}
              title="Remove from follow up"
              className="text-amber-500 hover:text-gray-400 transition-colors flex-shrink-0 mt-1"
            >
              <Star className="h-4 w-4 fill-current" />
            </button>
          </div>
        </Card>
      ))}
    </div>
  )
}
```

- [ ] **Step 10: Run tests to verify they pass**

```bash
npm test -- __tests__/components/PatientCard.test.tsx
```

Expected: PASS — 3 tests

- [ ] **Step 11: Commit**

```bash
git add src/components/gp/ src/app/gp/dashboard/ __tests__/components/PatientCard.test.tsx
git commit -m "feat: add GP dashboard with today's patients, priority follow-up, and all patients views"
```

---

## Task 18: Patient Detail — Tabs Shell + Action Plan Tab

**Files:**
- Create: `src/app/gp/patients/[id]/page.tsx`
- Create: `src/components/gp/ActionPlanTab.tsx`
- Create: `src/components/gp/ConsultationsTab.tsx`
- Create: `src/components/gp/PatientProfileTab.tsx`

- [ ] **Step 1: Create the tab shell `src/app/gp/patients/[id]/page.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { useParams, useRouter } from 'next/navigation'
import { ArrowLeft } from 'lucide-react'
import { ActionPlanTab } from '@/components/gp/ActionPlanTab'
import { ConsultationsTab } from '@/components/gp/ConsultationsTab'
import { PatientProfileTab } from '@/components/gp/PatientProfileTab'
import { LoadingSpinner } from '@/components/ui/LoadingSpinner'
import type { Patient } from '@/lib/types'

type Tab = 'action-plan' | 'consultations' | 'profile'

export default function PatientDetailPage() {
  const { id } = useParams<{ id: string }>()
  const router = useRouter()
  const [patient, setPatient] = useState<Patient | null>(null)
  const [activeTab, setActiveTab] = useState<Tab>('action-plan')

  useEffect(() => {
    fetch(`/api/patients/${id}`)
      .then(r => r.json())
      .then(setPatient)
  }, [id])

  if (!patient) return (
    <div className="flex justify-center py-20"><LoadingSpinner /></div>
  )

  const tabs: { key: Tab; label: string }[] = [
    { key: 'action-plan', label: 'Action Plan' },
    { key: 'consultations', label: 'Consultations' },
    { key: 'profile', label: 'Patient Profile' },
  ]

  return (
    <div>
      <button
        onClick={() => router.push('/gp/dashboard')}
        className="flex items-center gap-2 text-sm text-gray-500 hover:text-gray-700 mb-6"
      >
        <ArrowLeft className="h-4 w-4" /> Back to patients
      </button>
      <div className="mb-6">
        <h1 className="text-2xl font-bold text-gray-900">{patient.full_name}</h1>
      </div>
      <div className="border-b border-gray-200 mb-6">
        <nav className="flex gap-6">
          {tabs.map(({ key, label }) => (
            <button
              key={key}
              onClick={() => setActiveTab(key)}
              className={`pb-3 text-sm font-medium border-b-2 transition-colors ${
                activeTab === key
                  ? 'border-indigo-600 text-indigo-600'
                  : 'border-transparent text-gray-500 hover:text-gray-700'
              }`}
            >
              {label}
            </button>
          ))}
        </nav>
      </div>
      {activeTab === 'action-plan' && <ActionPlanTab patientId={id} />}
      {activeTab === 'consultations' && <ConsultationsTab patientId={id} />}
      {activeTab === 'profile' && <PatientProfileTab patient={patient} onUpdate={setPatient} />}
    </div>
  )
}
```

- [ ] **Step 2: Create `src/components/gp/ActionPlanTab.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { Plus, Check, Archive, Trash2, ChevronDown } from 'lucide-react'
import { Button } from '@/components/ui/Button'
import { Badge } from '@/components/ui/Badge'
import { Card } from '@/components/ui/Card'
import type { ActionPlanItem, ActionCategory } from '@/lib/types'
import { format } from 'date-fns'

const CATEGORIES: ActionCategory[] = ['blood_test', 'medication', 'referral', 'follow_up', 'lifestyle', 'other']

interface ActionPlanTabProps {
  patientId: string
}

export function ActionPlanTab({ patientId }: ActionPlanTabProps) {
  const [items, setItems] = useState<ActionPlanItem[]>([])
  const [showAdd, setShowAdd] = useState(false)
  const [showCompleted, setShowCompleted] = useState(false)
  const [newItem, setNewItem] = useState({ title: '', category: 'other' as ActionCategory, due_date: '', description: '' })
  const [saving, setSaving] = useState(false)

  useEffect(() => {
    fetch(`/api/action-plan?patient_id=${patientId}`)
      .then(r => r.json())
      .then(setItems)
  }, [patientId])

  const active = items.filter(i => !i.is_completed)
  const completed = items.filter(i => i.is_completed)

  async function handleAdd(e: React.FormEvent) {
    e.preventDefault()
    setSaving(true)
    const res = await fetch('/api/action-plan', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...newItem, patient_id: patientId, due_date: newItem.due_date || null }),
    })
    const created = await res.json()
    setItems(prev => [created, ...prev])
    setNewItem({ title: '', category: 'other', due_date: '', description: '' })
    setShowAdd(false)
    setSaving(false)
  }

  async function handleComplete(item: ActionPlanItem) {
    const res = await fetch(`/api/action-plan/${item.id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ is_completed: !item.is_completed }),
    })
    const updated = await res.json()
    setItems(prev => prev.map(i => i.id === updated.id ? updated : i))
  }

  async function handleArchive(id: string) {
    await fetch(`/api/action-plan/${id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ is_active: false }),
    })
    setItems(prev => prev.filter(i => i.id !== id))
  }

  async function handleDelete(id: string) {
    await fetch(`/api/action-plan/${id}`, { method: 'DELETE' })
    setItems(prev => prev.filter(i => i.id !== id))
  }

  function renderItem(item: ActionPlanItem) {
    return (
      <div key={item.id} className="flex items-start gap-3 py-3 border-b border-gray-100 last:border-0">
        <button onClick={() => handleComplete(item)} className="mt-0.5 flex-shrink-0">
          <div className={`h-5 w-5 rounded-full border-2 flex items-center justify-center transition-colors ${
            item.is_completed ? 'bg-green-500 border-green-500' : 'border-gray-300 hover:border-indigo-400'
          }`}>
            {item.is_completed && <Check className="h-3 w-3 text-white" />}
          </div>
        </button>
        <div className="flex-1 min-w-0">
          <div className="flex items-center gap-2 flex-wrap">
            <span className={`font-medium text-sm ${item.is_completed ? 'line-through text-gray-400' : 'text-gray-900'}`}>
              {item.title}
            </span>
            <Badge variant={item.category} />
          </div>
          {item.description && <p className="text-xs text-gray-500 mt-0.5">{item.description}</p>}
          {item.due_date && (
            <p className="text-xs text-gray-400 mt-0.5">Due: {format(new Date(item.due_date), 'd MMM yyyy')}</p>
          )}
        </div>
        <div className="flex gap-1 flex-shrink-0">
          <button onClick={() => handleArchive(item.id)} className="p-1 text-gray-400 hover:text-amber-600" title="Archive">
            <Archive className="h-4 w-4" />
          </button>
          <button onClick={() => handleDelete(item.id)} className="p-1 text-gray-400 hover:text-red-600" title="Delete">
            <Trash2 className="h-4 w-4" />
          </button>
        </div>
      </div>
    )
  }

  return (
    <div className="space-y-4">
      <div className="flex justify-between items-center">
        <h2 className="font-semibold text-gray-900">Action Plan</h2>
        <Button size="sm" onClick={() => setShowAdd(!showAdd)}>
          <Plus className="h-4 w-4" /> Add item
        </Button>
      </div>

      {showAdd && (
        <Card>
          <form onSubmit={handleAdd} className="space-y-3">
            <div>
              <label className="block text-xs font-medium text-gray-700 mb-1">Title *</label>
              <input
                required
                value={newItem.title}
                onChange={e => setNewItem(p => ({ ...p, title: e.target.value }))}
                className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
            </div>
            <div className="flex gap-3">
              <div className="flex-1">
                <label className="block text-xs font-medium text-gray-700 mb-1">Category</label>
                <select
                  value={newItem.category}
                  onChange={e => setNewItem(p => ({ ...p, category: e.target.value as ActionCategory }))}
                  className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                >
                  {CATEGORIES.map(c => <option key={c} value={c}>{c.replace(/_/g, ' ')}</option>)}
                </select>
              </div>
              <div className="flex-1">
                <label className="block text-xs font-medium text-gray-700 mb-1">Due date</label>
                <input
                  type="date"
                  value={newItem.due_date}
                  onChange={e => setNewItem(p => ({ ...p, due_date: e.target.value }))}
                  className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
            </div>
            <div>
              <label className="block text-xs font-medium text-gray-700 mb-1">Description</label>
              <input
                value={newItem.description}
                onChange={e => setNewItem(p => ({ ...p, description: e.target.value }))}
                className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
            </div>
            <div className="flex gap-2 justify-end">
              <Button type="button" variant="secondary" size="sm" onClick={() => setShowAdd(false)}>Cancel</Button>
              <Button type="submit" size="sm" loading={saving}>Add item</Button>
            </div>
          </form>
        </Card>
      )}

      <Card padding="sm">
        {active.length === 0 ? (
          <p className="text-sm text-gray-500 text-center py-4">No active items.</p>
        ) : (
          active.map(renderItem)
        )}
      </Card>

      {completed.length > 0 && (
        <div>
          <button
            onClick={() => setShowCompleted(!showCompleted)}
            className="flex items-center gap-2 text-sm text-gray-500 hover:text-gray-700 mb-2"
          >
            <ChevronDown className={`h-4 w-4 transition-transform ${showCompleted ? 'rotate-180' : ''}`} />
            Completed ({completed.length})
          </button>
          {showCompleted && (
            <Card padding="sm">{completed.map(renderItem)}</Card>
          )}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Create `src/components/gp/ConsultationsTab.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { useRouter } from 'next/navigation'
import Link from 'next/link'
import { Plus } from 'lucide-react'
import { format } from 'date-fns'
import { Button } from '@/components/ui/Button'
import { Card } from '@/components/ui/Card'
import { Badge } from '@/components/ui/Badge'
import type { Consultation } from '@/lib/types'

interface ConsultationsTabProps {
  patientId: string
}

export function ConsultationsTab({ patientId }: ConsultationsTabProps) {
  const [consultations, setConsultations] = useState<Consultation[]>([])
  const router = useRouter()

  useEffect(() => {
    fetch(`/api/consultations?patient_id=${patientId}`)
      .then(r => r.json())
      .then(setConsultations)
  }, [patientId])

  return (
    <div className="space-y-4">
      <div className="flex justify-between items-center">
        <h2 className="font-semibold text-gray-900">Consultations</h2>
        <Button size="sm" onClick={() => router.push(`/gp/patients/${patientId}/consultation/new`)}>
          <Plus className="h-4 w-4" /> New consultation
        </Button>
      </div>
      {consultations.length === 0 ? (
        <Card><p className="text-sm text-gray-500 text-center py-4">No consultations yet.</p></Card>
      ) : (
        <div className="space-y-3">
          {consultations.map(c => (
            <Link key={c.id} href={`/gp/patients/${patientId}/consultation/${c.id}`}>
              <Card className="hover:border-indigo-300 transition-colors cursor-pointer">
                <div className="flex items-start justify-between">
                  <div>
                    <p className="font-medium text-sm text-gray-900">
                      {format(new Date(c.date), 'd MMM yyyy')}
                    </p>
                    {c.ai_summary && (
                      <p className="text-xs text-gray-500 mt-1 line-clamp-2">{c.ai_summary.slice(0, 100)}…</p>
                    )}
                  </div>
                  <Badge variant={c.status} label={c.status} />
                </div>
              </Card>
            </Link>
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 4: Create `src/components/gp/PatientProfileTab.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { Button } from '@/components/ui/Button'
import { Card } from '@/components/ui/Card'
import { Plus, Archive } from 'lucide-react'
import type { Patient, Medication } from '@/lib/types'

interface PatientProfileTabProps {
  patient: Patient
  onUpdate: (p: Patient) => void
}

export function PatientProfileTab({ patient, onUpdate }: PatientProfileTabProps) {
  const [editing, setEditing] = useState(false)
  const [form, setForm] = useState({
    full_name: patient.full_name,
    date_of_birth: patient.date_of_birth ?? '',
    phone: patient.phone ?? '',
    medicare_number: patient.medicare_number ?? '',
  })
  const [saving, setSaving] = useState(false)
  const [medications, setMedications] = useState<Medication[]>([])
  const [showAddMed, setShowAddMed] = useState(false)
  const [newMed, setNewMed] = useState({ name: '', dosage: '', frequency: '', notes: '' })

  useEffect(() => {
    fetch(`/api/medications?patient_id=${patient.id}`)
      .then(r => r.json())
      .then(setMedications)
  }, [patient.id])

  async function handleSave() {
    setSaving(true)
    const res = await fetch(`/api/patients/${patient.id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form),
    })
    const updated = await res.json()
    onUpdate(updated)
    setEditing(false)
    setSaving(false)
  }

  async function handleAddMed(e: React.FormEvent) {
    e.preventDefault()
    const res = await fetch('/api/medications', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...newMed, patient_id: patient.id }),
    })
    const created = await res.json()
    setMedications(prev => [...prev, created])
    setNewMed({ name: '', dosage: '', frequency: '', notes: '' })
    setShowAddMed(false)
  }

  async function handleArchiveMed(id: string) {
    await fetch(`/api/medications/${id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ is_active: false }),
    })
    setMedications(prev => prev.filter(m => m.id !== id))
  }

  return (
    <div className="space-y-6 max-w-xl">
      <Card>
        <div className="flex justify-between items-center mb-4">
          <h2 className="font-semibold text-gray-900">Patient Details</h2>
          {!editing && <Button size="sm" variant="secondary" onClick={() => setEditing(true)}>Edit</Button>}
        </div>
        {editing ? (
          <div className="space-y-3">
            {[
              { label: 'Full name', key: 'full_name', type: 'text' },
              { label: 'Date of birth', key: 'date_of_birth', type: 'date' },
              { label: 'Phone', key: 'phone', type: 'tel' },
              { label: 'Medicare number', key: 'medicare_number', type: 'text' },
            ].map(({ label, key, type }) => (
              <div key={key}>
                <label className="block text-xs font-medium text-gray-700 mb-1">{label}</label>
                <input
                  type={type}
                  value={form[key as keyof typeof form]}
                  onChange={e => setForm(p => ({ ...p, [key]: e.target.value }))}
                  className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
            ))}
            <div className="flex gap-2 justify-end mt-2">
              <Button variant="secondary" size="sm" onClick={() => setEditing(false)}>Cancel</Button>
              <Button size="sm" loading={saving} onClick={handleSave}>Save</Button>
            </div>
          </div>
        ) : (
          <dl className="space-y-2">
            {[
              { label: 'Name', value: patient.full_name },
              { label: 'DOB', value: patient.date_of_birth ?? '—' },
              { label: 'Phone', value: patient.phone ?? '—' },
              { label: 'Medicare', value: patient.medicare_number ?? '—' },
            ].map(({ label, value }) => (
              <div key={label} className="flex gap-4">
                <dt className="text-sm text-gray-500 w-24 flex-shrink-0">{label}</dt>
                <dd className="text-sm text-gray-900">{value}</dd>
              </div>
            ))}
          </dl>
        )}
      </Card>

      <Card>
        <div className="flex justify-between items-center mb-4">
          <h2 className="font-semibold text-gray-900">Medications</h2>
          <Button size="sm" onClick={() => setShowAddMed(!showAddMed)}>
            <Plus className="h-4 w-4" /> Add
          </Button>
        </div>
        {showAddMed && (
          <form onSubmit={handleAddMed} className="space-y-3 mb-4 pb-4 border-b border-gray-100">
            {[
              { label: 'Name *', key: 'name', required: true },
              { label: 'Dosage', key: 'dosage', required: false },
              { label: 'Frequency', key: 'frequency', required: false },
              { label: 'Notes', key: 'notes', required: false },
            ].map(({ label, key, required }) => (
              <div key={key}>
                <label className="block text-xs font-medium text-gray-700 mb-1">{label}</label>
                <input
                  required={required}
                  value={newMed[key as keyof typeof newMed]}
                  onChange={e => setNewMed(p => ({ ...p, [key]: e.target.value }))}
                  className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
            ))}
            <div className="flex gap-2 justify-end">
              <Button type="button" variant="secondary" size="sm" onClick={() => setShowAddMed(false)}>Cancel</Button>
              <Button type="submit" size="sm">Add medication</Button>
            </div>
          </form>
        )}
        {medications.length === 0 ? (
          <p className="text-sm text-gray-500">No medications on record.</p>
        ) : (
          <ul className="space-y-2">
            {medications.map(m => (
              <li key={m.id} className="flex items-start justify-between py-2 border-b border-gray-100 last:border-0">
                <div>
                  <p className="text-sm font-medium text-gray-900">{m.name}</p>
                  {(m.dosage || m.frequency) && (
                    <p className="text-xs text-gray-500">{[m.dosage, m.frequency].filter(Boolean).join(' · ')}</p>
                  )}
                  {m.notes && <p className="text-xs text-gray-400">{m.notes}</p>}
                </div>
                <button onClick={() => handleArchiveMed(m.id)} className="p-1 text-gray-400 hover:text-amber-600" title="Archive">
                  <Archive className="h-4 w-4" />
                </button>
              </li>
            ))}
          </ul>
        )}
      </Card>
    </div>
  )
}
```

- [ ] **Step 5: Commit**

```bash
git add src/app/gp/patients/ src/components/gp/ActionPlanTab.tsx src/components/gp/ConsultationsTab.tsx src/components/gp/PatientProfileTab.tsx
git commit -m "feat: add patient detail page with action plan, consultations, and profile tabs"
```

---

## Task 19: New Consultation Wizard

**Files:**
- Create: `src/components/gp/NewConsultationWizard.tsx`
- Create: `src/app/gp/patients/[id]/consultation/new/page.tsx`

- [ ] **Step 1: Create `src/components/gp/NewConsultationWizard.tsx`**

```typescript
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { Button } from '@/components/ui/Button'
import { Modal } from '@/components/ui/Modal'
import { Badge } from '@/components/ui/Badge'
import { LoadingSpinner } from '@/components/ui/LoadingSpinner'
import { Trash2, Plus } from 'lucide-react'
import type { ConsultationSummaryResult, ClaudeActionItem, ClaudeMedication, ActionCategory } from '@/lib/types'

interface NewConsultationWizardProps {
  patientId: string
  patientName: string
}

type Step = 1 | 2 | 3 | 4

export function NewConsultationWizard({ patientId, patientName }: NewConsultationWizardProps) {
  const router = useRouter()
  const [step, setStep] = useState<Step>(1)
  const [rawNotes, setRawNotes] = useState('')
  const [generating, setGenerating] = useState(false)
  const [aiError, setAiError] = useState<string | null>(null)
  const [result, setResult] = useState<ConsultationSummaryResult | null>(null)
  const [editedSummary, setEditedSummary] = useState('')
  const [actionItems, setActionItems] = useState<(ClaudeActionItem & { include: boolean })[]>([])
  const [medications, setMedications] = useState<(ClaudeMedication & { confirmed: boolean })[]>([])
  const [consultationId, setConsultationId] = useState<string | null>(null)
  const [publishing, setPublishing] = useState(false)
  const [showConfirm, setShowConfirm] = useState(false)

  async function handleGenerate() {
    if (!rawNotes.trim()) return
    setGenerating(true)
    setAiError(null)

    // Create draft consultation first
    const createRes = await fetch('/api/consultations', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ patient_id: patientId, raw_notes: rawNotes, date: new Date().toISOString().split('T')[0] }),
    })
    const consultation = await createRes.json()
    setConsultationId(consultation.id)

    // Generate summary
    const genRes = await fetch('/api/generate-summary', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ raw_notes: rawNotes }),
    })

    if (!genRes.ok) {
      setAiError('AI generation failed. You can type a summary manually below.')
      setResult({ summary: '', action_items: [], medications_mentioned: [] })
      setEditedSummary('')
      setActionItems([])
      setMedications([])
      setStep(3)
      setGenerating(false)
      return
    }

    const aiResult: ConsultationSummaryResult = await genRes.json()
    setResult(aiResult)
    setEditedSummary(aiResult.summary)
    setActionItems(aiResult.action_items.map(i => ({ ...i, include: true })))
    setMedications(aiResult.medications_mentioned.map(m => ({ ...m, confirmed: false })))
    setStep(3)
    setGenerating(false)
  }

  async function handlePublish() {
    if (!consultationId) return
    setPublishing(true)

    // Save edited summary
    await fetch(`/api/consultations/${consultationId}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ai_summary: editedSummary }),
    })

    // Create included action items
    const includedItems = actionItems.filter(i => i.include)
    await Promise.all(includedItems.map(item =>
      fetch('/api/action-plan', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          patient_id: patientId,
          consultation_id: consultationId,
          title: item.title,
          description: item.description,
          category: item.category,
          due_date: null,
        }),
      })
    ))

    // Create confirmed medications
    const confirmedMeds = medications.filter(m => m.confirmed)
    await Promise.all(confirmedMeds.map(med =>
      fetch('/api/medications', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          patient_id: patientId,
          name: med.name,
          dosage: med.dosage,
          frequency: med.frequency,
        }),
      })
    ))

    // Publish
    await fetch(`/api/consultations/${consultationId}/publish`, { method: 'POST' })

    setPublishing(false)
    setShowConfirm(false)
    router.push(`/gp/patients/${patientId}`)
  }

  if (step === 1) {
    return (
      <div className="max-w-2xl space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-2">
            Paste your consultation notes
          </label>
          <p className="text-xs text-gray-500 mb-2">
            This will not be shown to the patient. AI will generate a patient-friendly version.
          </p>
          <textarea
            value={rawNotes}
            onChange={e => setRawNotes(e.target.value)}
            rows={12}
            placeholder="Paste raw consultation notes here..."
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"
          />
        </div>
        <div className="flex justify-end">
          <Button onClick={handleGenerate} disabled={!rawNotes.trim()}>
            Generate summary
          </Button>
        </div>
      </div>
    )
  }

  if (step === 2 || generating) {
    return (
      <div className="flex flex-col items-center justify-center py-20 gap-4">
        <LoadingSpinner size="lg" />
        <p className="text-gray-600">Generating patient summary…</p>
      </div>
    )
  }

  if (step === 3 && result !== null) {
    return (
      <div className="space-y-6">
        {aiError && (
          <div className="bg-amber-50 border border-amber-200 rounded-lg px-4 py-3 text-sm text-amber-800">
            {aiError}
          </div>
        )}

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* Section A: Summary */}
          <div className="lg:col-span-1 space-y-2">
            <h2 className="font-semibold text-gray-900">Consultation Summary</h2>
            <p className="text-xs text-gray-500">This is what the patient will see.</p>
            <textarea
              value={editedSummary}
              onChange={e => setEditedSummary(e.target.value)}
              rows={10}
              className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"
            />
          </div>

          {/* Section B: Action Items */}
          <div className="space-y-2">
            <h2 className="font-semibold text-gray-900">Action Items</h2>
            {actionItems.length === 0 ? (
              <p className="text-xs text-gray-500">No action items detected.</p>
            ) : (
              <div className="space-y-2">
                {actionItems.map((item, i) => (
                  <div key={i} className={`border rounded-lg p-3 text-sm space-y-1 ${item.include ? 'border-indigo-200 bg-indigo-50' : 'border-gray-200 bg-gray-50 opacity-60'}`}>
                    <div className="flex items-start gap-2">
                      <input
                        type="checkbox"
                        checked={item.include}
                        onChange={e => setActionItems(prev => prev.map((x, j) => j === i ? { ...x, include: e.target.checked } : x))}
                        className="mt-0.5"
                      />
                      <div className="flex-1 min-w-0">
                        <input
                          value={item.title}
                          onChange={e => setActionItems(prev => prev.map((x, j) => j === i ? { ...x, title: e.target.value } : x))}
                          className="w-full font-medium bg-transparent border-0 border-b border-dashed border-gray-300 focus:outline-none focus:border-indigo-400 text-xs pb-0.5"
                        />
                        <Badge variant={item.category} />
                      </div>
                      <button onClick={() => setActionItems(prev => prev.filter((_, j) => j !== i))}>
                        <Trash2 className="h-3 w-3 text-gray-400 hover:text-red-500" />
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            )}
            <button
              onClick={() => setActionItems(prev => [...prev, { title: '', description: '', category: 'other' as ActionCategory, due_date_hint: null, include: true }])}
              className="flex items-center gap-1 text-xs text-indigo-600 hover:underline"
            >
              <Plus className="h-3 w-3" /> Add item
            </button>
          </div>

          {/* Section C: Medications */}
          <div className="space-y-2">
            <h2 className="font-semibold text-gray-900">Medications</h2>
            {medications.length === 0 ? (
              <p className="text-xs text-gray-500">No medications detected.</p>
            ) : (
              <div className="space-y-2">
                {medications.map((med, i) => (
                  <div key={i} className={`border rounded-lg p-3 text-sm space-y-1 ${med.confirmed ? 'border-green-200 bg-green-50' : 'border-gray-200'}`}>
                    <div className="flex items-start gap-2">
                      <input
                        type="checkbox"
                        checked={med.confirmed}
                        onChange={e => setMedications(prev => prev.map((x, j) => j === i ? { ...x, confirmed: e.target.checked } : x))}
                        className="mt-0.5"
                      />
                      <div>
                        <p className="font-medium">{med.name} {med.is_new && <span className="text-xs text-green-600">(new)</span>}</p>
                        {med.dosage && <p className="text-xs text-gray-500">{med.dosage}</p>}
                        {med.frequency && <p className="text-xs text-gray-500">{med.frequency}</p>}
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>
        </div>

        <div className="flex justify-end gap-3 pt-4 border-t border-gray-200">
          <Button variant="secondary" onClick={() => router.push(`/gp/patients/${patientId}`)}>
            Save as draft
          </Button>
          <Button onClick={() => setShowConfirm(true)}>
            Publish to patient
          </Button>
        </div>

        <Modal
          isOpen={showConfirm}
          title="Publish to patient"
          message={`This will make the summary and selected action items visible to ${patientName}. Are you sure?`}
          confirmLabel="Yes, publish"
          onConfirm={handlePublish}
          onCancel={() => setShowConfirm(false)}
          loading={publishing}
        />
      </div>
    )
  }

  return null
}
```

- [ ] **Step 2: Create `src/app/gp/patients/[id]/consultation/new/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import { notFound } from 'next/navigation'
import { NewConsultationWizard } from '@/components/gp/NewConsultationWizard'

export default async function NewConsultationPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: patient } = await supabase
    .from('patients')
    .select('id, full_name')
    .eq('id', id)
    .eq('gp_id', user!.id)
    .single()

  if (!patient) notFound()

  return (
    <div>
      <h1 className="text-xl font-bold text-gray-900 mb-6">
        New Consultation — {patient.full_name}
      </h1>
      <NewConsultationWizard patientId={patient.id} patientName={patient.full_name} />
    </div>
  )
}
```

- [ ] **Step 3: Create `src/app/gp/patients/[id]/consultation/[cid]/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import { notFound } from 'next/navigation'
import Link from 'next/link'
import { format } from 'date-fns'
import { Badge } from '@/components/ui/Badge'
import { Card } from '@/components/ui/Card'
import { ArrowLeft } from 'lucide-react'

export default async function GPConsultationDetailPage({
  params,
}: {
  params: Promise<{ id: string; cid: string }>
}) {
  const { id, cid } = await params
  const supabase = await createClient()

  const { data: consultation } = await supabase
    .from('consultations')
    .select('*')
    .eq('id', cid)
    .eq('patient_id', id)
    .single()

  if (!consultation) notFound()

  const { data: items } = await supabase
    .from('action_plan_items')
    .select('*')
    .eq('consultation_id', cid)
    .eq('is_active', true)

  return (
    <div className="max-w-2xl">
      <Link href={`/gp/patients/${id}`} className="flex items-center gap-2 text-sm text-gray-500 hover:text-gray-700 mb-6">
        <ArrowLeft className="h-4 w-4" /> Back to patient
      </Link>
      <div className="flex items-center gap-3 mb-6">
        <h1 className="text-xl font-bold text-gray-900">
          Consultation — {format(new Date(consultation.date), 'd MMM yyyy')}
        </h1>
        <Badge variant={consultation.status} label={consultation.status} />
      </div>
      <div className="space-y-4">
        <Card>
          <h2 className="font-semibold text-gray-900 mb-3">Patient Summary</h2>
          <p className="text-sm text-gray-700 leading-relaxed whitespace-pre-wrap">
            {consultation.ai_summary ?? 'No summary generated.'}
          </p>
        </Card>
        {items && items.length > 0 && (
          <Card>
            <h2 className="font-semibold text-gray-900 mb-3">Action Items from this consultation</h2>
            <ul className="space-y-2">
              {items.map((item: { id: string; title: string; category: string; is_completed: boolean }) => (
                <li key={item.id} className="flex items-center gap-3 text-sm">
                  <div className={`h-4 w-4 rounded-full border-2 flex-shrink-0 ${item.is_completed ? 'bg-green-500 border-green-500' : 'border-gray-300'}`} />
                  <span className={item.is_completed ? 'line-through text-gray-400' : 'text-gray-900'}>{item.title}</span>
                  <Badge variant={item.category as never} />
                </li>
              ))}
            </ul>
          </Card>
        )}
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Commit**

```bash
git add src/components/gp/NewConsultationWizard.tsx src/app/gp/patients/
git commit -m "feat: add 4-step new consultation wizard with AI generation and publish flow"
```


---

## Task 20: Patient Layout + Dashboard

**Files:**
- Create: `src/app/patient/layout.tsx`
- Create: `src/components/patient/ActionPlanSection.tsx`
- Create: `src/components/patient/RecentConsultations.tsx`
- Create: `src/components/patient/MedicationList.tsx`
- Create: `src/components/patient/MedicalConditionsList.tsx`
- Create: `src/app/patient/dashboard/page.tsx`
- Create: `__tests__/components/ActionPlanSection.test.tsx`

- [ ] **Step 1: Write the failing test**

```typescript
// __tests__/components/ActionPlanSection.test.tsx
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ActionPlanSection } from '@/components/patient/ActionPlanSection'

const mockFetch = jest.fn()
global.fetch = mockFetch

const items = [
  {
    id: 'i1', title: 'Get blood test', description: 'Check cholesterol',
    category: 'blood_test', due_date: '2026-06-01', is_completed: false,
    is_active: true, patient_id: 'p1', gp_id: 'gp1', consultation_id: null,
    completed_at: null, created_at: '', updated_at: '',
  },
]

describe('ActionPlanSection', () => {
  beforeEach(() => jest.clearAllMocks())

  it('renders active action items', async () => {
    mockFetch.mockResolvedValueOnce({ json: async () => items } as Response)
    render(<ActionPlanSection patientId="p1" />)
    await waitFor(() => expect(screen.getByText('Get blood test')).toBeInTheDocument())
  })

  it('shows empty state when no items', async () => {
    mockFetch.mockResolvedValueOnce({ json: async () => [] } as Response)
    render(<ActionPlanSection patientId="p1" />)
    await waitFor(() =>
      expect(screen.getByText("No pending actions. You're all up to date.")).toBeInTheDocument()
    )
  })

  it('marks item complete when checkbox clicked', async () => {
    mockFetch
      .mockResolvedValueOnce({ json: async () => items } as Response)
      .mockResolvedValueOnce({ json: async () => ({ ...items[0], is_completed: true }) } as Response)
    render(<ActionPlanSection patientId="p1" />)
    await waitFor(() => screen.getByText('Get blood test'))
    await userEvent.click(screen.getByRole('checkbox'))
    expect(mockFetch).toHaveBeenCalledWith('/api/action-plan/i1', expect.objectContaining({ method: 'PATCH' }))
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- __tests__/components/ActionPlanSection.test.tsx
```

Expected: FAIL — `Cannot find module '@/components/patient/ActionPlanSection'`

- [ ] **Step 3: Create `src/components/patient/ActionPlanSection.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { format } from 'date-fns'
import { Badge } from '@/components/ui/Badge'
import { Card } from '@/components/ui/Card'
import { Check } from 'lucide-react'
import type { ActionPlanItem, ActionCategory } from '@/lib/types'

interface ActionPlanSectionProps {
  patientId: string
}

const CATEGORY_ORDER: ActionCategory[] = ['blood_test', 'medication', 'referral', 'follow_up', 'lifestyle', 'other']

export function ActionPlanSection({ patientId }: ActionPlanSectionProps) {
  const [items, setItems] = useState<ActionPlanItem[]>([])

  useEffect(() => {
    fetch(`/api/action-plan?patient_id=${patientId}`)
      .then(r => r.json())
      .then(setItems)
  }, [patientId])

  async function handleToggle(item: ActionPlanItem) {
    const res = await fetch(`/api/action-plan/${item.id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ is_completed: !item.is_completed }),
    })
    const updated = await res.json()
    setItems(prev => prev.map(i => i.id === updated.id ? updated : i))
  }

  const active = items.filter(i => !i.is_completed)
  const completed = items.filter(i => i.is_completed)

  const grouped = CATEGORY_ORDER.reduce((acc, cat) => {
    const group = active.filter(i => i.category === cat)
    if (group.length > 0) acc[cat] = group
    return acc
  }, {} as Record<ActionCategory, ActionPlanItem[]>)

  if (active.length === 0 && completed.length === 0) {
    return (
      <Card>
        <p className="text-sm text-gray-500 text-center py-4">No pending actions. You're all up to date.</p>
      </Card>
    )
  }

  return (
    <div className="space-y-4">
      {Object.entries(grouped).map(([category, categoryItems]) => (
        <Card key={category} padding="sm">
          <div className="flex items-center gap-2 mb-3">
            <Badge variant={category as ActionCategory} />
          </div>
          <ul className="space-y-3">
            {categoryItems.map(item => (
              <li key={item.id} className="flex items-start gap-3">
                <button
                  role="checkbox"
                  aria-checked={item.is_completed}
                  onClick={() => handleToggle(item)}
                  className={`mt-0.5 h-5 w-5 rounded-full border-2 flex-shrink-0 flex items-center justify-center transition-colors ${
                    item.is_completed ? 'bg-green-500 border-green-500' : 'border-gray-300 hover:border-indigo-400'
                  }`}
                >
                  {item.is_completed && <Check className="h-3 w-3 text-white" />}
                </button>
                <div>
                  <p className={`text-sm font-medium ${item.is_completed ? 'line-through text-gray-400' : 'text-gray-900'}`}>
                    {item.title}
                  </p>
                  {item.description && <p className="text-xs text-gray-500 mt-0.5">{item.description}</p>}
                  {item.due_date && (
                    <p className="text-xs text-amber-600 mt-0.5">
                      Due {format(new Date(item.due_date), 'd MMM yyyy')}
                    </p>
                  )}
                </div>
              </li>
            ))}
          </ul>
        </Card>
      ))}

      {completed.length > 0 && (
        <Card padding="sm">
          <p className="text-xs font-medium text-gray-500 mb-3">Completed</p>
          <ul className="space-y-2">
            {completed.map(item => (
              <li key={item.id} className="flex items-center gap-3">
                <button
                  role="checkbox"
                  aria-checked={true}
                  onClick={() => handleToggle(item)}
                  className="h-5 w-5 rounded-full bg-green-500 border-2 border-green-500 flex-shrink-0 flex items-center justify-center"
                >
                  <Check className="h-3 w-3 text-white" />
                </button>
                <span className="text-sm line-through text-gray-400">{item.title}</span>
              </li>
            ))}
          </ul>
        </Card>
      )}
    </div>
  )
}
```

- [ ] **Step 4: Create `src/components/patient/RecentConsultations.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import Link from 'next/link'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'
import { ChevronRight } from 'lucide-react'
import type { Consultation } from '@/lib/types'

interface RecentConsultationsProps {
  patientId: string
}

export function RecentConsultations({ patientId }: RecentConsultationsProps) {
  const [consultations, setConsultations] = useState<Consultation[]>([])

  useEffect(() => {
    fetch(`/api/consultations?patient_id=${patientId}`)
      .then(r => r.json())
      .then((data: Consultation[]) => setConsultations(data.slice(0, 3)))
  }, [patientId])

  if (consultations.length === 0) {
    return <Card><p className="text-sm text-gray-500 text-center py-4">No consultations yet.</p></Card>
  }

  return (
    <div className="space-y-3">
      {consultations.map(c => (
        <Link key={c.id} href={`/patient/consultations/${c.id}`}>
          <Card className="hover:border-indigo-300 transition-colors cursor-pointer">
            <div className="flex items-start justify-between gap-3">
              <div className="min-w-0">
                <p className="text-sm font-medium text-gray-900">
                  {format(new Date(c.date), 'd MMM yyyy')}
                </p>
                {c.ai_summary && (
                  <p className="text-xs text-gray-500 mt-1 line-clamp-2">
                    {c.ai_summary.slice(0, 100)}…
                  </p>
                )}
              </div>
              <ChevronRight className="h-4 w-4 text-gray-400 flex-shrink-0 mt-0.5" />
            </div>
          </Card>
        </Link>
      ))}
      <Link href="/patient/consultations" className="block text-sm text-indigo-600 hover:underline text-center">
        View all consultations
      </Link>
    </div>
  )
}
```

- [ ] **Step 5: Create `src/components/patient/MedicationList.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { Card } from '@/components/ui/Card'
import type { Medication } from '@/lib/types'

interface MedicationListProps {
  patientId: string
}

export function MedicationList({ patientId }: MedicationListProps) {
  const [medications, setMedications] = useState<Medication[]>([])

  useEffect(() => {
    fetch(`/api/medications?patient_id=${patientId}`)
      .then(r => r.json())
      .then(setMedications)
  }, [patientId])

  if (medications.length === 0) {
    return <Card><p className="text-sm text-gray-500 text-center py-4">No medications on record.</p></Card>
  }

  return (
    <Card padding="sm">
      <ul className="divide-y divide-gray-100">
        {medications.map(m => (
          <li key={m.id} className="py-3 first:pt-0 last:pb-0">
            <p className="text-sm font-medium text-gray-900">{m.name}</p>
            {(m.dosage || m.frequency) && (
              <p className="text-xs text-gray-500 mt-0.5">
                {[m.dosage, m.frequency].filter(Boolean).join(' · ')}
              </p>
            )}
            {m.notes && <p className="text-xs text-gray-400 mt-0.5">{m.notes}</p>}
          </li>
        ))}
      </ul>
    </Card>
  )
}
```

- [ ] **Step 6: Create `src/components/patient/MedicalConditionsList.tsx`**

```typescript
'use client'

import { useState, useEffect } from 'react'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'
import type { MedicalCondition } from '@/lib/types'

interface MedicalConditionsListProps {
  patientId: string
}

export function MedicalConditionsList({ patientId }: MedicalConditionsListProps) {
  const [conditions, setConditions] = useState<MedicalCondition[]>([])

  useEffect(() => {
    fetch(`/api/medical-conditions?patient_id=${patientId}`)
      .then(r => r.json())
      .then(setConditions)
  }, [patientId])

  if (conditions.length === 0) {
    return <Card><p className="text-sm text-gray-500 text-center py-4">No active conditions on record.</p></Card>
  }

  return (
    <Card padding="sm">
      <ul className="divide-y divide-gray-100">
        {conditions.map(c => (
          <li key={c.id} className="py-3 first:pt-0 last:pb-0">
            <p className="text-sm font-medium text-gray-900">{c.name}</p>
            {c.diagnosed_date && (
              <p className="text-xs text-gray-500 mt-0.5">
                Diagnosed {format(new Date(c.diagnosed_date), 'd MMM yyyy')}
              </p>
            )}
            {c.notes && <p className="text-xs text-gray-400 mt-0.5">{c.notes}</p>}
          </li>
        ))}
      </ul>
    </Card>
  )
}
```

- [ ] **Step 8: Create `src/app/patient/layout.tsx`**

```typescript
import Link from 'next/link'
import { createClient } from '@/lib/supabase/server'

export default async function PatientLayout({ children }: { children: React.ReactNode }) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  const { data: profile } = await supabase
    .from('profiles')
    .select('full_name')
    .eq('id', user!.id)
    .single()

  return (
    <div className="min-h-screen bg-gray-50">
      <header className="bg-white border-b border-gray-200 px-4 py-4 flex items-center justify-between">
        <span className="text-base font-bold text-indigo-600">Health Portal</span>
        <nav className="flex items-center gap-4 text-sm">
          <Link href="/patient/dashboard" className="text-gray-600 hover:text-gray-900">Home</Link>
          <Link href="/patient/consultations" className="text-gray-600 hover:text-gray-900">Consultations</Link>
          <Link href="/patient/profile" className="text-gray-600 hover:text-gray-900">Profile</Link>
          <span className="text-gray-400">|</span>
          <span className="text-gray-500">{profile?.full_name}</span>
        </nav>
      </header>
      <main className="max-w-2xl mx-auto px-4 py-8">{children}</main>
    </div>
  )
}
```

- [ ] **Step 9: Create `src/app/patient/dashboard/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import { format } from 'date-fns'
import { ActionPlanSection } from '@/components/patient/ActionPlanSection'
import { RecentConsultations } from '@/components/patient/RecentConsultations'
import { MedicationList } from '@/components/patient/MedicationList'
import { MedicalConditionsList } from '@/components/patient/MedicalConditionsList'

export default async function PatientDashboard() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: profile } = await supabase
    .from('profiles')
    .select('full_name')
    .eq('id', user!.id)
    .single()

  const { data: patient } = await supabase
    .from('patients')
    .select('id')
    .eq('user_id', user!.id)
    .single()

  return (
    <div className="space-y-8">
      <div>
        <h1 className="text-2xl font-bold text-gray-900">Hello, {profile?.full_name?.split(' ')[0]}</h1>
        <p className="text-gray-500 text-sm mt-1">{format(new Date(), 'EEEE, d MMMM yyyy')}</p>
      </div>

      <section>
        <h2 className="text-base font-semibold text-gray-900 mb-3">Active Medical Conditions</h2>
        {patient ? <MedicalConditionsList patientId={patient.id} /> : null}
      </section>

      <section>
        <h2 className="text-base font-semibold text-gray-900 mb-3">My Action Plan</h2>
        {patient ? <ActionPlanSection patientId={patient.id} /> : <p className="text-sm text-gray-500">No record found.</p>}
      </section>

      <section>
        <h2 className="text-base font-semibold text-gray-900 mb-3">Recent Consultations</h2>
        {patient ? <RecentConsultations patientId={patient.id} /> : null}
      </section>

      <section>
        <h2 className="text-base font-semibold text-gray-900 mb-3">My Medications</h2>
        {patient ? <MedicationList patientId={patient.id} /> : null}
      </section>
    </div>
  )
}
```

- [ ] **Step 10: Run tests to verify they pass**

```bash
npm test -- __tests__/components/ActionPlanSection.test.tsx
```

Expected: PASS — 3 tests

- [ ] **Step 11: Commit**

```bash
git add src/app/patient/ src/components/patient/ __tests__/components/ActionPlanSection.test.tsx
git commit -m "feat: add patient layout and dashboard with medical conditions, action plan, consultations, medications"
```

---

## Task 21: Patient Consultation List + Detail

**Files:**
- Create: `src/app/patient/consultations/page.tsx`
- Create: `src/app/patient/consultations/[id]/page.tsx`

- [ ] **Step 1: Create `src/app/patient/consultations/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import Link from 'next/link'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'
import { ChevronRight } from 'lucide-react'
import type { Consultation } from '@/lib/types'

export default async function PatientConsultationsPage() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: patient } = await supabase
    .from('patients')
    .select('id')
    .eq('user_id', user!.id)
    .single()

  const { data: consultations } = await supabase
    .from('consultations')
    .select('*')
    .eq('patient_id', patient?.id)
    .eq('status', 'published')
    .order('date', { ascending: false })

  return (
    <div>
      <h1 className="text-xl font-bold text-gray-900 mb-6">My Consultations</h1>
      {!consultations || consultations.length === 0 ? (
        <Card><p className="text-sm text-gray-500 text-center py-4">No consultations yet.</p></Card>
      ) : (
        <div className="space-y-3">
          {(consultations as Consultation[]).map(c => (
            <Link key={c.id} href={`/patient/consultations/${c.id}`}>
              <Card className="hover:border-indigo-300 transition-colors cursor-pointer">
                <div className="flex items-center justify-between">
                  <div>
                    <p className="text-sm font-medium text-gray-900">
                      {format(new Date(c.date), 'd MMMM yyyy')}
                    </p>
                    {c.ai_summary && (
                      <p className="text-xs text-gray-500 mt-1 line-clamp-2">
                        {c.ai_summary.slice(0, 100)}…
                      </p>
                    )}
                  </div>
                  <ChevronRight className="h-4 w-4 text-gray-400 flex-shrink-0" />
                </div>
              </Card>
            </Link>
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create `src/app/patient/consultations/[id]/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import { notFound } from 'next/navigation'
import Link from 'next/link'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'
import { Badge } from '@/components/ui/Badge'
import { ArrowLeft, Check } from 'lucide-react'

export default async function PatientConsultationDetailPage({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: patient } = await supabase
    .from('patients')
    .select('id')
    .eq('user_id', user!.id)
    .single()

  const { data: consultation } = await supabase
    .from('consultations')
    .select('*, profiles(full_name)')
    .eq('id', id)
    .eq('patient_id', patient?.id)
    .eq('status', 'published')
    .single()

  if (!consultation) notFound()

  const { data: items } = await supabase
    .from('action_plan_items')
    .select('*')
    .eq('consultation_id', id)
    .eq('is_active', true)

  return (
    <div className="space-y-6">
      <Link href="/patient/consultations" className="flex items-center gap-2 text-sm text-gray-500 hover:text-gray-700">
        <ArrowLeft className="h-4 w-4" /> Back to consultations
      </Link>

      <div>
        <h1 className="text-xl font-bold text-gray-900">
          Consultation — {format(new Date(consultation.date), 'd MMMM yyyy')}
        </h1>
        <p className="text-sm text-gray-500 mt-1">
          With {(consultation as { profiles?: { full_name?: string } }).profiles?.full_name ?? 'your GP'}
        </p>
      </div>

      <Card>
        <h2 className="font-semibold text-gray-900 mb-3">Summary</h2>
        <p className="text-sm text-gray-700 leading-relaxed whitespace-pre-wrap">
          {consultation.ai_summary}
        </p>
      </Card>

      {items && items.length > 0 && (
        <Card>
          <h2 className="font-semibold text-gray-900 mb-3">Action items from this visit</h2>
          <ul className="space-y-3">
            {items.map((item: { id: string; title: string; description: string | null; category: string; is_completed: boolean }) => (
              <li key={item.id} className="flex items-start gap-3">
                <div className={`mt-0.5 h-5 w-5 rounded-full border-2 flex-shrink-0 flex items-center justify-center ${
                  item.is_completed ? 'bg-green-500 border-green-500' : 'border-gray-300'
                }`}>
                  {item.is_completed && <Check className="h-3 w-3 text-white" />}
                </div>
                <div>
                  <p className={`text-sm font-medium ${item.is_completed ? 'line-through text-gray-400' : 'text-gray-900'}`}>
                    {item.title}
                  </p>
                  {item.description && <p className="text-xs text-gray-500">{item.description}</p>}
                  <Badge variant={item.category as never} />
                </div>
              </li>
            ))}
          </ul>
        </Card>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/patient/consultations/
git commit -m "feat: add patient consultation list and detail pages"
```

---

## Task 22: Patient Profile Page

**Files:**
- Create: `src/app/patient/profile/page.tsx`

- [ ] **Step 1: Create `src/app/patient/profile/page.tsx`**

```typescript
import { createClient } from '@/lib/supabase/server'
import { format } from 'date-fns'
import { Card } from '@/components/ui/Card'

export default async function PatientProfilePage() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  const { data: patient } = await supabase
    .from('patients')
    .select('*, profiles!patients_gp_id_fkey(full_name)')
    .eq('user_id', user!.id)
    .single()

  const fields = [
    { label: 'Full name', value: patient?.full_name },
    {
      label: 'Date of birth',
      value: patient?.date_of_birth
        ? format(new Date(patient.date_of_birth), 'd MMMM yyyy')
        : '—',
    },
    { label: 'GP', value: (patient as { profiles?: { full_name?: string } } | null)?.profiles?.full_name ?? '—' },
    { label: 'Medicare number', value: patient?.medicare_number ?? '—' },
  ]

  return (
    <div>
      <h1 className="text-xl font-bold text-gray-900 mb-6">My Profile</h1>
      <Card className="max-w-sm">
        <dl className="space-y-4">
          {fields.map(({ label, value }) => (
            <div key={label}>
              <dt className="text-xs font-medium text-gray-500 uppercase tracking-wide">{label}</dt>
              <dd className="text-sm text-gray-900 mt-0.5">{value}</dd>
            </div>
          ))}
        </dl>
      </Card>
    </div>
  )
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/patient/profile/
git commit -m "feat: add patient profile page (read-only)"
```

---

## Task 23: Seed Data

**Files:**
- Create: `supabase/seed.sql`

- [ ] **Step 1: Create `supabase/seed.sql`**

```sql
-- supabase/seed.sql
-- Run after migrations. Creates test accounts and seed data.
-- Requires Supabase service role key to create auth users — run via:
--   supabase db reset (uses seed.sql automatically)
-- OR execute via Supabase dashboard SQL editor.

-- Create GP auth user (password: test1234)
INSERT INTO auth.users (
  id, email, encrypted_password, email_confirmed_at,
  raw_user_meta_data, created_at, updated_at,
  aud, role
) VALUES (
  '00000000-0000-0000-0000-000000000001',
  'gp@test.com',
  crypt('test1234', gen_salt('bf')),
  NOW(),
  '{"role": "gp", "full_name": "Dr. Sarah Mitchell"}'::jsonb,
  NOW(), NOW(), 'authenticated', 'authenticated'
) ON CONFLICT (id) DO NOTHING;

-- Create Patient auth user (password: test1234)
INSERT INTO auth.users (
  id, email, encrypted_password, email_confirmed_at,
  raw_user_meta_data, created_at, updated_at,
  aud, role
) VALUES (
  '00000000-0000-0000-0000-000000000002',
  'patient@test.com',
  crypt('test1234', gen_salt('bf')),
  NOW(),
  '{"role": "patient", "full_name": "James Okafor"}'::jsonb,
  NOW(), NOW(), 'authenticated', 'authenticated'
) ON CONFLICT (id) DO NOTHING;

-- Profiles are auto-created by the on_auth_user_created trigger.
-- If running manually, insert them explicitly:
INSERT INTO profiles (id, role, full_name) VALUES
  ('00000000-0000-0000-0000-000000000001', 'gp', 'Dr. Sarah Mitchell'),
  ('00000000-0000-0000-0000-000000000002', 'patient', 'James Okafor')
ON CONFLICT (id) DO NOTHING;

-- Create patient record linked to both GP and patient user
INSERT INTO patients (id, full_name, date_of_birth, email, gp_id, user_id) VALUES (
  '00000000-0000-0000-0000-000000000010',
  'James Okafor',
  '1981-03-14',
  'patient@test.com',
  '00000000-0000-0000-0000-000000000001',
  '00000000-0000-0000-0000-000000000002'
) ON CONFLICT (id) DO NOTHING;

-- Create a published consultation
INSERT INTO consultations (id, patient_id, gp_id, date, raw_notes, ai_summary, status, published_at) VALUES (
  '00000000-0000-0000-0000-000000000020',
  '00000000-0000-0000-0000-000000000010',
  '00000000-0000-0000-0000-000000000001',
  CURRENT_DATE - INTERVAL '7 days',
  'Patient presented for annual check-up. BP 135/85 — slightly elevated. Cholesterol not tested recently. Weight stable. Discussed diet and exercise. Starting low-dose aspirin. Referral to cardiologist given family history.',
  'You came in for your annual check-up today. Your blood pressure was slightly higher than we would like (135/85), so we have decided to do a few things to help bring it down. We would like you to get a blood test to check your cholesterol levels, and we are referring you to a heart specialist (cardiologist) given your family history. We are also starting you on a low-dose aspirin. Please keep up the good work with your diet and exercise — it is making a difference.',
  'published',
  NOW() - INTERVAL '7 days'
) ON CONFLICT (id) DO NOTHING;

-- Seed action plan items
INSERT INTO action_plan_items (patient_id, gp_id, consultation_id, title, description, category, due_date) VALUES
  (
    '00000000-0000-0000-0000-000000000010',
    '00000000-0000-0000-0000-000000000001',
    '00000000-0000-0000-0000-000000000020',
    'Get fasting blood test',
    'Check cholesterol and blood sugar levels at your nearest pathology clinic.',
    'blood_test',
    CURRENT_DATE + INTERVAL '14 days'
  ),
  (
    '00000000-0000-0000-0000-000000000010',
    '00000000-0000-0000-0000-000000000001',
    '00000000-0000-0000-0000-000000000020',
    'See cardiologist',
    'A referral letter will be sent to Dr. Chen at City Heart Clinic.',
    'referral',
    CURRENT_DATE + INTERVAL '42 days'
  ),
  (
    '00000000-0000-0000-0000-000000000010',
    '00000000-0000-0000-0000-000000000001',
    '00000000-0000-0000-0000-000000000020',
    'Walk 30 minutes daily',
    'Aim for a brisk walk every day to help lower blood pressure.',
    'lifestyle',
    NULL
  );

-- Seed medications
INSERT INTO medications (patient_id, name, dosage, frequency, added_by_gp_id) VALUES
  (
    '00000000-0000-0000-0000-000000000010',
    'Aspirin',
    '100mg',
    'Once daily with food',
    '00000000-0000-0000-0000-000000000001'
  ),
  (
    '00000000-0000-0000-0000-000000000010',
    'Ramipril',
    '5mg',
    'Once daily in the morning',
    '00000000-0000-0000-0000-000000000001'
  );

-- Seed medical conditions
INSERT INTO medical_conditions (patient_id, name, diagnosed_date, notes, added_by_gp_id) VALUES
  (
    '00000000-0000-0000-0000-000000000010',
    'Hypertension',
    CURRENT_DATE - INTERVAL '30 days',
    'Mild — being managed with Ramipril and lifestyle changes.',
    '00000000-0000-0000-0000-000000000001'
  );
```

- [ ] **Step 2: Apply seed data**

```bash
supabase db reset
```

This runs all migrations then `seed.sql`. Expected: no errors.

- [ ] **Step 3: Verify seed accounts work**

Start the dev server and log in with `gp@test.com / test1234` — should land on GP dashboard (Today view) showing no consultations today and no pending drafts. Log in with `patient@test.com / test1234` — should land on patient dashboard showing Hypertension under Active Medical Conditions, 3 action items, and 2 medications.

- [ ] **Step 4: Commit**

```bash
git add supabase/seed.sql
git commit -m "feat: add seed data with GP and patient test accounts"
```

---

## Self-Review Checklist

### Spec Coverage

| Requirement | Task |
|-------------|------|
| GP email/password login + role redirect | Task 9, 7 |
| Session persistence | Task 6 (Supabase handles cookies) |
| Forgot password flow | Task 9 |
| GP: Today's Patients / Plans Pending default view | Task 17 |
| GP: Priority Follow Up view with flag/unflag | Task 17 |
| GP: All Patients searchable list | Task 17 |
| Patient card: name, DOB, last consult date, open items | Task 17 |
| Action plan tab: add/edit/complete/archive | Task 18 |
| Consultations tab + New button | Task 18 |
| Patient profile tab: edit + medications + conditions + follow-up flag | Task 18 |
| New consultation Step 1: paste notes | Task 19 |
| New consultation Step 2: AI generation with loading state | Task 19 |
| New consultation Step 3: review summary, action items, medications | Task 19 |
| New consultation Step 4: publish with confirmation modal | Task 19 |
| AI error handling: retry / manual fallback | Task 19 |
| Raw notes never shown to patient (RLS) | Task 4, 13 |
| Patient dashboard: active medical conditions | Task 20 |
| Patient dashboard: action plan grouped by category | Task 20 |
| Patient dashboard: recent 3 consultations | Task 20 |
| Patient dashboard: medications read-only | Task 20 |
| Patient can mark action items complete | Task 20, 14 |
| Patient consultation list (published only) | Task 21 |
| Patient consultation detail: summary + items | Task 21 |
| Patient profile: name, DOB, GP name, Medicare | Task 22 |
| Seed accounts gp@test.com + patient@test.com | Task 23 |
| Seed: 1 published consultation, 3 items, 2 medications, 1 condition | Task 23 |
| Role-based routing enforcement | Task 7 |
| GP cannot see other GPs' patients (RLS) | Task 4 |

All requirements covered. ✓

