# BidSure · Bid compliance prototype

BidSure is an academic React application for exploring how a procurement team reviews a tender. A bidder can prepare a submission, while an officer can inspect document metadata, review sample compliance results and record a decision.

**Scope:** The application runs in the browser with fictional records. It has no affiliation with GeM or the Government of India.

## Try the review workflow

1. Select **Bidder / Vendor** and open a tender. Start a bid with a fictional supplier and a sample file.
2. Inspect the document metadata and check how the form handles invalid input. Selected file contents stay on the device.
3. Explore **Procurement Officer** mode with a sample bid. Compare the criterion-level results with the risk flags, then record a review remark.
4. Inspect the activity log and export a report as CSV. Reload to restore the seeded records.

## Implementation status

| Area | Available in the prototype | Future work |
| --- | --- | --- |
| Identity | Role selector and client-side routes | Authenticated users and server-enforced permissions |
| Tenders and bids | Forms, browser validation and local state | Persistent API and database |
| Documents | File type, size and metadata | Secure storage and OCR |
| Compliance | Sample statuses, risk indicators and human review | Evidence extraction and evaluated rules or models |
| Reporting | Local activity feed, print view and CSV | Durable audit history and authorized integrations |

No backend, automated AI verification or live GeM integration runs here. A displayed score cannot establish whether a real bid complies.

## Architecture

```mermaid
flowchart TD
  A[React Router and role selector] --> B[Bidder and officer pages]
  B --> C[Application context]
  D[Seed data and mock services] --> C
  C --> E[Review tables and reports]
  A --> F[Session storage for demo role]
```

[Pages](frontend/src/pages) compose the interface. [AppContext](frontend/src/context/AppContext.tsx) owns the changing records. [Mock data](frontend/src/data/mockData.ts) supplies the starting state, and [services](frontend/src/services) provide a place to introduce HTTP adapters later.

React 18 and TypeScript run on Vite. React Hook Form and Zod support validation, Recharts renders charts, and Tailwind CSS and custom styles provide the interface.

## Run locally

Use Node.js 20 and npm, matching the [frontend workflow](.github/workflows/frontend-ci.yml). No API key or environment file is required.

```sh
git clone https://github.com/ItsVishal5346/Bid-Compliance.git
cd Bid-Compliance/frontend
npm install
npm run dev
```

Open the address printed by Vite. For role details and integration notes, see the [frontend guide](frontend/README.md).

## Verify changes

From `frontend/`, run the following commands.

```sh
npm run lint
npm run build
npm run preview
```

The lint script checks TypeScript without emitting files. The build repeats that check and bundles the app. Use the review workflow above as a manual smoke test.

The prototype lets a reviewer evaluate the handoff from submission to decision. Production use would require authenticated services, persistent evidence and validation against real procurement rules.
