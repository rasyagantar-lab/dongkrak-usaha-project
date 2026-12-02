# Product

<!-- product-schema 1 -->

## Platform

web

## Users
Seven PKL operators (vocational high school students, briefly trained) working in the office during office hours. Their job: take one SME client's business data, run the AI pipeline, then publish the listing to DongkrakUsaha on the client's behalf. They are neither marketers nor developers; the first unassisted session once failed because the tab structure was confusing (PROJECT_KNOWLEDGE.md "Operator Feedback Round 1").

SME owners and DongkrakUsaha staff are not users of this app.

## Product Purpose
Automate Local SEO, AI quality control, and publishing listings to DongkrakUsaha from one set of business data. Success = the client's listing is live publicly on DongkrakUsaha (public URL detected and recorded in Riwayat) without the operator copy-pasting text or filling in the site's forms by hand.

## Positioning
"One business, every area" (Kepung Pasar): one set of business data is drafted automatically for dozens of target districts/areas, the operator chooses which ones to realise, then the Chrome extension fills in and submits the DongkrakUsaha form itself. Filling in forms by hand or using a general chatbot and copy-pasting cannot produce dozens of consistent, audited per-area listings.

## Operating Context
- The real, sequential workflow, per campaign: 1 Data Bisnis -> 2 Kepung Pasar -> 3 AI Orchestrator -> 4 Visual Aset -> 5 Preview -> 6 Publish; Koneksi and Riwayat as utilities. One campaign = one listing = business data + one target area + its AI output; the campaign picker in the header decides which campaign every tab works on.
- Desktop Chrome with a Manifest V3 extension (`public/extension/`, the only source) that bridges the real DongkrakUsaha tab to the app. Real publishing only goes through the extension.
- Long work (orchestrator, siege realisation) runs in the Job Center and stays alive when the operator switches tab/campaign; the job tray shows progress per tab.
- Run locally (`npm run dev`, port 3000) or hosted on Google AI Studio / Cloud Run with Firestore storage. The free-tier Gemini quota is limited and visible to the operator through the model status widget.

## Capabilities and Constraints
- Stack: React + Vite + TypeScript + Tailwind on the frontend; Express (`server.ts`) on the backend; Gemini (seven separate keys, quota router) for text; real base photos + local captions for visuals, AI photos optional.
- Operator hardware: low-end laptops (<=8 GB RAM, integrated GPU). Animation only on `transform`/`opacity`, no `backdrop-filter: blur()`, no motion library. See DEVELOPMENT_RULES.md "UI conventions".
- A mobile layout only needs to not break; phones are not the operators' work device (confirmed 2026-09-17). Do not optimise for phones at the expense of desktop.
- Navigation = bottom bar (`BottomNav.tsx`); header without tabs; every tab stays mounted.
- UI language: Indonesian, with operational vocabulary (campaign, area, publish, orchestrator, audit). The terms "Kepung Pasar", "Realisasikan", "Terapkan ke Campaign" are already used by operators; do not replace them without a reason.
- Every change the operator can see is recorded in `src/changelog.ts` (the "Log Update" tab in the splash); `APP_VERSION` lives in the same file (currently 2.5).
- Open/undecided: merging Preview + Publish + Koneksi into one tab (proposed, not done).

## Brand Commitments
- Product name: "DongkrakUsaha Asisten Premium" / "DongkrakUsaha AI Marketing & SEO Publisher". DongkrakUsaha is the publishing destination site, not the owner of this app.
- Fixed credit: developed by Muhamad Rasya Ramadhan (PKL intern, SMK Yadika 5), supervisor Aceng Komarudin. Shown in the splash and footer.
- There is no official logo, palette, or typography from the client. The current visual identity comes from the code (splash v4, blue pill in the bottom nav) and is not a binding brand commitment.

## Evidence on Hand
- Functional proof: real publishing to DongkrakUsaha with images verified in the browser; the full AI pipeline proven with real keys; Firestore persistence on AI Studio verified (PROJECT_KNOWLEDGE.md, entries dated 2026-09-14 to 2026-09-17).
- Assets: base photos in `public/base-photos/`, generated images in `public/generated-images/`, the extension in `public/extension/`. The `assets/` folder is empty.
- There are no testimonials, client figures, benchmarks, or prices. Do not make them up.

## Product Principles
1. The operator's work order is the product structure: numbered tabs follow the real flow, not a feature list.
2. One click replaces manual work rather than adding options: features that only run a single agent on its own have been removed three times; do not bring them back.
3. Status must be visible: model quota, job progress, storage transport, and the public URL are shown to the operator, not hidden in logs.
4. Being light on weak machines matters more than visual effects.
5. Kepung Pasar is the main promise; every screen should make clear which campaign and which area is being worked on.

## Accessibility & Inclusion
New users with minimal training: a "Getting Started" guide in the first tab, tab labels in everyday Indonesian, and `motion-reduce:` respected in every animation. No formal standard (WCAG) is required by the client.
