<h1 align="center">Clinical Trials Dashboard</h1>

<p align="center">
  <b>Review eligibility first. Track enrollment separately.</b><br>
  <sub>A Next.js prototype connecting trial criteria, patient review, and enrollment status.</sub>
</p>

<p align="center"><a href="https://vercel.com/ulusowahmed881-5810s-projects/v0-patient-dashboard-ahmed"><b>Vercel deployment</b></a> · <a href="https://v0.app/chat/xggpKIBwyG7">Original v0 project</a></p>

![The dashboard's seeded eligibility view running locally](docs/readme/overview.jpg)

## ▍The demo

![A recorded walkthrough of the eligibility and enrollment dashboards](docs/readme/demo.gif)

The clip uses the built-in sample data. It does not send records to Heidi, an AI provider, or a live database.

```mermaid
flowchart LR
    A["Choose a trial"] --> B["Review its eligibility criteria"]
    B --> C["Inspect matching patients"]
    C --> D["Track enrollment separately"]
```

| Route | What it shows |
| --- | --- |
| `/eligibility` | Trial cards, eligibility criteria, and the patient roster |
| `/enrollment` | Enrollment records and status |

## ▍Run it

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000`; it redirects to eligibility. The seeded views run without loading records from Heidi. The integration code in [`app/actions.ts`](app/actions.ts) and [`app/api/fetch-patients/`](app/api/fetch-patients) uses `HEIDI_API_KEY`, `HEIDI_THIRD_PARTY_ID`, and `HEIDI_USER_EMAIL`; Supabase uses `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`. Treat this as a prototype, not a clinical decision tool, and use only data you are authorized to handle.

The original v0 project can sync changes back to this repository.
