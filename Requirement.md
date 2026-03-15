# SpendLens

**Tagline:** Zoom into your finances.

## Concept

**Upload → Analyze → Auto Delete**

A privacy-first AI financial analyzer that extracts, categorizes, and analyzes transactions from financial documents without storing any user data.

---

## 1. Product Overview

### Vision

SpendLens enables users to instantly understand their financial behavior by analyzing bank and credit card statements while guaranteeing zero data retention.

It acts as a temporary AI financial lens, not a persistent finance tracker.

### Product Philosophy

SpendLens is built on four core principles:

1. **Privacy First** — No login, no stored financial data.
2. **Instant Insights** — Users receive meaningful financial insights within seconds.
3. **AI Native** — Machine learning and LLMs generate behavioral financial insights.
4. **Stateless Architecture** — All financial data is processed temporarily and deleted automatically.

---

## 2. Target Users

### Primary Audience

**Gen Z professionals (21–30)**

Characteristics:
- heavy digital payments
- subscription economy users
- privacy conscious
- skeptical of fintech data collection

### Secondary Audience

**Young professionals (25–40)**

Use cases:
- spending analysis
- subscription audit
- financial awareness

---

## 3. Problem Statement

Existing finance tools require:
- linking bank accounts
- sharing sensitive credentials
- persistent data storage
- manual expense tracking

These create:
- trust issues
- poor adoption
- incomplete financial insights

Users want instant financial clarity without giving up privacy.

---

## 4. Product Value Proposition

SpendLens allows users to:

**Upload any financial document → receive instant AI analysis → leave without data being stored.**

Core benefits:
- zero login friction
- zero data storage
- instant financial understanding
- AI-generated insights

---

## 5. Core User Flow

### Step 1 — Open Website
Landing page communicates:
- No login
- No data stored
- Instant financial insights

### Step 2 — Upload Financial Documents
Supported document types:
- Bank statements
- Credit card statements
- Wallet statements
- UPI exports

Supported formats:
- PDF
- CSV
- Excel
- JPG
- PNG
- HEIC

### Step 3 — Data Extraction
System extracts structured transaction data.

Fields extracted:
- date
- amount
- merchant
- transaction_type
- balance (optional)

### Step 4 — Categorization
Transactions are categorized automatically.

Examples:
- Swiggy → Food
- Uber → Transport
- Amazon → Shopping
- Netflix → Subscriptions

### Step 5 — AI Financial Analysis
AI generates:
- spending breakdown
- merchant analysis
- recurring payments
- financial health score
- behavioral insights

### Step 6 — Results Dashboard
User sees:
- spending overview
- AI insights
- subscription detection
- financial score
- category breakdown

### Step 7 — Auto Deletion
All user files and processed data are deleted after analysis.

Deletion occurs:
- immediately after dashboard generation
- or session expiry

---

## 6. Core Features

### Document Upload Engine
Allows users to upload financial documents.

Features:
- drag and drop upload
- multi-file support
- file validation
- upload progress indicator

### Smart Transaction Extraction
Extract structured transactions from documents.

Methods:
- PDF parsing
- OCR processing
- table detection

Target accuracy: **95%+**

### AI Categorization
Transactions categorized into spending types.

Categories include:
- Food
- Transport
- Shopping
- Bills
- Subscriptions
- Entertainment
- Travel
- Healthcare

Categorization methods:
- merchant rule matching
- embedding similarity
- LLM classification fallback

### Spending Analytics Dashboard
Visual analysis of financial activity.

Visualizations:
- Category distribution
- Monthly spending trends
- Top merchants
- Daily spending heatmap

### Subscription Detection
Detect recurring payments.

Examples:
- Netflix
- Spotify
- Gym memberships
- Software subscriptions

Output:
- list of recurring merchants
- estimated monthly cost

### AI Behavioral Insights
LLM analyzes spending behavior.

Example insights:
- "You spend 2.4× more on weekends."
- "Food delivery increased 28% compared to last month."
- "You could save ₹42,000 yearly by reducing subscription usage."

### Financial Health Score
Score range: **0–100**

Factors:
- savings rate — ratio of savings vs income
- spending volatility — variability of spending
- subscription load — recurring expenses
- debt signals — EMI detection
- expense balance — category distribution

Example output:
- Score: 74 / 100
- Status: Stable but high subscription spending

### Merchant Analysis
Aggregate spending by merchant.

Example:
- Swiggy ₹12,800
- Amazon ₹9,200
- Uber ₹4,300

### Ask AI About Your Money
Users can ask questions.

Examples:
- How much did I spend on food?
- What are my biggest expenses?
- Which subscriptions should I cancel?

AI answers based on extracted transactions.

---

## 7. Privacy & Trust Architecture

SpendLens is designed with privacy as the core architecture principle.

- **No Login** — Users do not create accounts.
- **No Financial Data Storage** — All financial documents processed in memory.
- **Temporary Data Lifecycle** — Data exists only during processing.
- **Auto Data Deletion** — All files deleted immediately after processing.
- **No Tracking** — No third-party analytics that access financial data.
- **Transparent Processing** — Users can view:
  - what data is extracted
  - what AI analyzes
  - when it is deleted

---

## 8. Technical Architecture

### System Overview

Frontend (Web UI)
→ API Gateway (FastAPI)
→ Document Processing Engine
→ Transaction Parsing Layer
→ AI Analysis Engine
→ Insight Generation

System is stateless.

---

## 9. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, Tailwind CSS, JavaScript |
| Charts | Chart.js |
| Backend | Python FastAPI |
| Document Processing | PyMuPDF |
| OCR | Tesseract |
| AI | Google Gemini |
| Database | None (stateless processing) |
| Deployment | Render / Railway |

---

## 10. Document Processing Pipeline

### Step 1 — Upload
File received via API.

Validation checks:
- file type
- file size
- virus scan

### Step 2 — Document Detection
Identify document type:
- bank statement
- credit card statement
- CSV export

### Step 3 — Text Extraction
For PDFs: PyMuPDF extracts text.

For scanned documents: OCR via Tesseract.

### Step 4 — Table Detection
Identify transaction tables.

Techniques:
- regex detection
- layout detection

### Step 5 — Transaction Parsing
Extract structured rows.

Example parsed data:

```json
{
  "date": "2026-03-02",
  "merchant": "Swiggy",
  "amount": -420,
  "type": "debit"
}
```

---

## 11. Categorization Engine

### Method 1 — Rule Matching
Merchant dictionary.

Example mappings:
- swiggy → food
- uber → transport
- amazon → shopping

### Method 2 — Embedding Similarity
Merchant embeddings mapped to categories.

### Method 3 — LLM Classification
Gemini categorizes unknown merchants.

---

## 12. AI Insight Engine

Inputs:
- transaction dataset
- category totals
- merchant totals
- recurring payments

Prompt structure:

> Analyze the financial behavior of the user.
>
> Return:
> 1. Key insights
> 2. Spending patterns
> 3. Potential savings opportunities

Output: **6–8 insights**

---

## 13. Recurring Payment Detection

Algorithm:
1. detect repeating merchant
2. detect recurring frequency
3. confirm similar transaction amounts

Example:
- Netflix
- ₹649 every month

---

## 14. Financial Score Algorithm

Weighted model.

Example:

```text
score =
0.25 * savings_ratio
0.20 * spending_stability
0.20 * subscription_load
0.15 * merchant_concentration
0.20 * expense_balance
```

Output: **0–100 score**

---

## 15. API Design

### Upload File
`POST /upload`

Returns:
- session_id
- processing_status

### Get Transactions
`GET /transactions/{session_id}`

### Get Insights
`GET /insights/{session_id}`

### Get Financial Score
`GET /score/{session_id}`

---

## 16. Security Architecture

Measures:
- HTTPS encryption
- memory-only processing
- container isolation
- file type validation

Optional:
- sandboxed execution environment

---

## 17. Performance Targets

| Metric | Target |
|---|---|
| Extraction time | <3 seconds |
| Insight generation | <2 seconds |
| Total processing | <5 seconds |
| Concurrent users | 100+ |

---

## 18. Scalability Strategy

Future scaling:
- event-based processing
- distributed worker queues
- container autoscaling

Possible tools:
- Redis queue
- Kafka pipeline

---

## 19. MVP Scope

Includes:
- document upload
- transaction extraction
- AI categorization
- spending dashboard
- AI insights
- financial health score
- subscription detection

---

## 20. Future Roadmap

### Phase 2
- SMS transaction parsing
- UPI export analysis
- multi-month comparisons

### Phase 3
- financial forecasting
- AI savings planner
- budget recommendations

### Phase 4
- local browser processing
- mobile app
- offline AI analysis

---

## 21. Success Metrics

Product metrics:
- daily uploads
- analysis completion rate
- AI insight engagement

Quality metrics:
- transaction extraction accuracy
- categorization accuracy

Business metrics:
- return users
- report purchases

---

## 22. Launch Strategy

Target channels:
- Product Hunt
- Indie Hackers
- Twitter/X
- Reddit personal finance

Launch message:

**Upload your bank statement.**
**Understand your money in 30 seconds.**
**We store nothing.**
