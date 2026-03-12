# Flight Friend - Step 1 Completed Answers

## Section A: Core Business Model

### 1. Product Format
**What will you sell?**
- [x] SaaS tool

**Product Description:**
A software tool that tracks already-purchased Delta flights, monitors for price drops, and automatically emails Delta to request credits back. Solves the problem of leaving money on the table because customers don't have time to manually check prices daily and request refunds under Delta's price match policy.

---

### 2. Pricing Strategy
**What will you charge?**
- Annual subscription: $19.99 (covers unlimited flights)

**Pricing Reasoning:**
Impulse-buy territory - value is clearly there, can adjust pricing as we grow based on data.

**Revenue targets:**
- First 30 days: $1,000
- First 90 days: $2,000 (100 users × $20)
- First year: $20,000 (1,000 users × $20)

**To hit your 90-day goal:**
- 100 annual subscribers at $19.99 each = $1,999

---

### 3. Delivery Mechanism
**How will customers consume your content?**
- [x] Member portal (login required)
- [x] Email for updates

**Onboarding flow:**
1. Customer pays → Creates account
2. Creates login with email or Google → Adds existing flight details
3. Adds existing flight → Receives weekly updates leading up to flight date

---

## Section B: Product Scope

### 4. Core Content Included - MVP (Version 1)
**What's in the MVP:**
- [x] Landing page with waitlist functionality
- [x] Backend connected to Supabase
- [x] Login via email or Google authentication
- [x] Ability to add ONE flight to track (limitation: only 1 flight per user in v1)
- [x] Weekly email updates
- [x] Automated email to Delta when price drops
- [x] Hosted on Vercel (frontend and backend)
- [x] Built using Quadcode and Cursor

**What's explicitly NOT included in v1:**
- Multiple flight tracking (only 1 flight per user)
- Airlines other than Delta
- Mobile app
- Real-time notifications (only weekly + price drop alerts)

---

### 5. Time to Value
**How quickly can someone see results?**
- Depends on their flight date
- Weekly updates
- Immediate notification when price drops

**"Aha moment":**
When their flight price decreases and we automatically email Delta to get the credits back.

---

### 6. Differentiation
**Why would someone buy THIS?**

There's no solution like this on the market. Other tools can track flights that have NOT been purchased, but tracking already-purchased flights is very difficult because you need the exact departure and arrival times. Platforms like Google Flights don't allow you to uniquely track by segment - they only track by day.

**Unique edge:**
Only tool that tracks post-purchase Delta flight prices and automates the credit request process.

---

## Section C: Customer Success

### 7. Success Metrics
**How will you measure if customers are getting value?**
- [x] Total money saved on flights
- [x] Retention rate after first flight is completed

---

### 8. Support & Ongoing Value
**How will you support customers?**
- [x] Email support
- [x] FAQ/Documentation page

**Ongoing value:**
Weekly updates on flight price status leading up to departure date.

---

## Section D: Production Timeline

### 9. Time to Launch
**Timeline:**
- MVP launch: 30 days
- First paying customer: 35 days
- Target launch date: February 19, 2026

---

### 10. Scalability
**Scalability assessment:**
- Maximum customers: Limited by cost of searching flights to check prices
- Can run while sleeping: YES
- Team size: Solo founder initially
- Business model: Lifestyle business with opportunity to scale to enterprise (companies looking to save money on employee travel)

---

## Decision Summary

**I'm building a software product that costs $20/year and helps Delta travelers get the best price on their flights, guaranteed. Users add their already-purchased flight, and we monitor for price drops and automatically request credits from Delta. I'll deliver it via a web portal hosted on Vercel and launch by February 19, 2026. This will generate $2,000 in the first 90 days by acquiring 100 annual subscribers.**

---

## CRITICAL CLARIFYING QUESTIONS

Before moving to Step 2, we need to answer these technical and business questions:

### Technical Implementation Questions:

1. **Flight Price Tracking Method**
   - How will you check Delta flight prices? (Web scraping? API? Third-party service?)
   - What's the cost per flight price check?
   - How often will you actually check prices? (You said weekly updates, but prices change daily)
   - What happens if Delta changes their website structure?

2. **Automated Email to Delta**
   - How will you send emails to Delta on behalf of users?
   - Do users need to provide their Delta account credentials?
   - How do you authenticate these requests?
   - What if Delta flags automated emails as spam/fraud?
   - What's your liability if the email fails to send or Delta denies the request?

3. **Flight Data Entry**
   - How do users add their flight details? Manual entry of confirmation number?
   - Do they connect their Delta account? (raises security/privacy concerns)
   - How do you verify they actually purchased the flight?
   - What specific data do you need? (Confirmation #, departure time, arrival time, fare class?)

4. **Delta's Terms of Service**
   - Have you reviewed Delta's ToS regarding automated access to their systems?
   - Are you allowed to scrape their website?
   - Are you allowed to send automated emails on behalf of users?

### Business Model Questions:

5. **Why Delta Only?**
   - Is this a strategic starting point or permanent limitation?
   - What's your expansion plan to other airlines?
   - Does Delta's price match policy differ from other airlines?

6. **The "One Flight" Limitation**
   - This seems extremely restrictive for frequent travelers
   - What's the upgrade path? Pay more for multiple flights?
   - Won't users just create multiple accounts?

7. **User Experience Concerns**
   - What if no price drop ever occurs? User pays $20 and gets nothing?
   - How do you prove value if prices don't drop?
   - What's the refund policy?

8. **Operational Costs**
   - What's your cost structure for checking flight prices?
   - At what user count does this become unprofitable?
   - Have you calculated unit economics? (Cost to serve one user for one year)

### Legal/Compliance Questions:

9. **User Data & Privacy**
   - What user data are you collecting and storing?
   - Do you need to be GDPR compliant?
   - What happens to flight data after the flight is completed?

10. **Terms & Conditions**
    - What disclaimers do you need?
    - What if the tool misses a price drop and the user loses money?
    - What's your liability policy?

---

## Next Actions:
1. Answer the critical clarifying questions above
2. Research Delta's price match policy in detail
3. Test the technical feasibility of tracking Delta flight prices
4. Calculate actual unit economics
5. Update business-roadmap.md to mark Step 1 as complete
6. Move to Step 2: Audience Validation
