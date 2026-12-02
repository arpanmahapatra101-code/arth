# Arth – your family's AI CFO

A FinTech course prototype that gives Indian families a complete financial check-up and a plan, without selling them anything.

**The problem.** Most families don't know which financial products exist for someone like them, or which to deal with first. India has only about 1,000 SEBI-registered investment advisers for a very large investor base, so the gap is filled by commission-earning distributors and finfluencers. That leads to mis-sold endowment and ULIP policies, health claims cut by clauses nobody read, and regular-plan mutual funds that quietly cost lakhs.

**What Arth does.** It builds one family profile, then answers ten questions in order:

| Chapter | Question it answers |
|---|---|
| Overview | How is this family doing? (Arth score, planning pyramid, first steps) |
| Profile | Who is the family? (FPWM client questionnaire, risk profile) |
| Health check | 11 personal-finance ratios against class benchmarks |
| Protect | How much life and health cover is needed? Endowment/ULIP X-ray (real IRR), policy decoder, claim simulator with the room-rent trap |
| Goals | Goal future values, SIPs, retirement corpus (growing annuity), what-if sliders |
| Invest | Investable amount and a Sharpe single-index cut-off portfolio on 5 years of NSE data |
| Portfolio doctor | Commission drag of regular plans, overlap, concentration |
| Discover | Product categories and government schemes the family is missing (never brands) |
| Stress test | Job loss, hospitalisation, death, market crash, inflation: before vs after the plan |
| Action plan | Prioritised steps with ₹ amounts and a downloadable report |

**AI.** In the Claude-hosted version, AI fills the profile from a plain-language description, decodes uploaded policy PDFs, explains results in English, Hindi, Odia or Hinglish, and answers questions about the family's own plan. On this GitHub version, AI works when the viewer adds their own free Gemini API key in the Ask Arth tab (the key stays in their browser and goes only to Google). Without a key everything else still works, and the policy decoder falls back to a keyword scan.

**Methodology.** Ported from my FPWM client-plan model (KYC → ratio analysis → needs-based cover → goals → investable amount → Sharpe cut-off). All 34 key outputs were checked against the Excel model and match it.

**Data.** Monthly month-end prices, Oct 2021 – Oct 2026 (Yahoo Finance), NIFTY 50 as market index, 91-day T-bill as risk-free rate. The sample family (Shrikant Panda) is fictional.

**Disclaimer.** A decision-support and financial-education prototype, not investment advice. Personalised investment advice in India requires a SEBI-registered investment adviser. Past returns do not guarantee future returns.

Open `index.html` in a browser, or visit the GitHub Pages site.
