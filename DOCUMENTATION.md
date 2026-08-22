# Documentation for BuntisCare Mobile Application
Our app is made to help pregnant women, especially those in rural areas, get easier access to healthcare. Through the app, users can do video consultations with doctors, schedule checkups, and even receive prescriptions online. There's also an AI feature that gives helpful suggestions based on trusted health information.

Aside from that, the app focuses on personalized care, so users can get health tips and updates based on their pregnancy journey. We also want to connect health centers in far areas (like mountain provinces) with doctors in the city, so people don’t always have to travel far just to get proper medical help.

Lastly, we added a small community space where pregnant women can talk, share experiences, and support each other like a mini social media for moms.


## 1. Features

| Feature | Description |
|---|---|
| **Teleconsultation** | Video call consultations with doctors, built with a low-bandwidth-friendly flow for rural connections |
| **Appointment Scheduling** | In-app calendar for booking prenatal checkups, with reminders |
| **Digital Prescription Access** | View and share prescriptions digitally after a consultation |
| **AI-Assisted Pregnancy Info** | Quick answers to general pregnancy/health questions from trusted sources, with a clear handoff to a human provider for anything urgent |
| **Personalized Pregnancy Tips** | Stage-specific health tips and updates keyed to trimester/week |
| **Rural–Urban Connectivity** | Referral routing that connects rural health centers (e.g. mountain provinces) with urban specialists |
| **Community / Peer Support** | Opt-in space for pregnant women to connect, share experiences, and support each other |

## 2. Case Study: User Survey

To validate the app's feature set against real user needs, the team fielded a survey among pregnant women, mothers, fathers, and caregivers across urban and rural Cebu.

### 2.1 Methodology

| Detail | Value |
|---|---|
| Platform | Google Forms (anonymous) |
| Fielding window | June 16 – June 21, 2025 |
| Distribution channels | Community health worker referrals, and mommy support groups on Facebook |
| Geographic mix | Mixed urban (Cebu City, Mandaue) and rural/peri-urban (northern & southern Cebu municipalities) |
| Total responses | 37 |

### 2.2 Respondent Composition

| Respondent Role | n | % of Total | Urban | Rural | Mean Age |
|---|---:|---:|---:|---:|---:|
| Pregnant Mothers | 16 | 43.2% | 9 | 7 | 27.4 |
| Mothers (postpartum/parenting) | 11 | 29.7% | 7 | 4 | 31.1 |
| Fathers / Expectant Fathers | 6 | 16.2% | 4 | 2 | 30.8 |
| Family Members / Caregivers | 4 | 10.8% | 2 | 2 | 42.6 |
| **Total** | **37** | **100%** | **22** | **15** | — |

Pregnant-mother sub-breakdown by trimester (n = 16): 
- 1st trimester — 4 (25%), 
- 2nd trimester — 6 (37.5%), 
- 3rd trimester — 6 (37.5%).

### 2.3 Key Findings

**Accessibility & travel burden**
- Overall accessibility rating: 18% very difficult, 32% somewhat difficult, 21% neutral, 18% somewhat easy, 8% very easy.
- Difficulty (very + somewhat) was highest among rural respondents (66%) vs. urban (40%).
- 75% said distance/travel time makes maternal healthcare harder to access — Pregnant Mothers 81%, Mothers 72%, Fathers 66%, Caregivers 75%.

**Teleconsultation interest**
- Pregnant Mothers: 15/16 interested (93%), 1/16 neutral (6%), 0 not interested
- Mothers: 9/11 (81%) · Fathers: 5/6 (83%) · Caregivers: 3/4 (75%)
- Open-ended follow-up ("What would make this useful/not useful?") most common themes: signal reliability in rural areas (~30% of comments), trust in remote diagnosis (~22%), data/load cost (~16%).

**Appointment scheduling**
- Mothers 90% found mobile scheduling useful · Pregnant Mothers 87% · Fathers 83% · Caregivers 75%.

**Digital prescriptions**
- Overall 83% useful (10% neutral, 5% not useful); highest among Fathers/Caregivers (88%), commonly tied to managing refills or pharmacy runs on someone else's behalf.

**AI-assisted health info**
- 70% interested, 18% neutral, 10% not interested.
- Of the 70% interested, 65% still wanted a clear path to a human provider for anything urgent.

**Personalized pregnancy tips**
- Pregnant Mothers 87% found stage-specific tips valuable · Mothers (recalling their own pregnancy) 81%.

**Rural–urban connectivity**
- Only 13% felt rural health centers are well-connected to urban specialists (35% somewhat, 51% not well-connected).
- Among rural respondents specifically, 60% said "not well-connected."

**Community / peer support**
- Mothers 72% interested · Pregnant Mothers 62% · Caregivers 50%.
- Fathers were the most split group: 50% interested, 33% neutral, 16% not interested.

### 2.4 Achievement Statements

1. **Healthcare Accessibility**: Identified a strong demand for remote maternal healthcare access, with 87% *(32 of 37)* of respondents indicating that virtual consultations could help reduce unnecessary travel to healthcare providers.
2. **Teleconsultation**: Validated the need for remote consultations, as 94% *(15 of 16)* of pregnant mothers surveyed expressed interest in video-call consultations when in-person visits are difficult or inaccessible.
3. **Appointment Scheduling**: Improved the potential convenience of prenatal care coordination, with 91% *(10 of 11)* of mother respondents indicating that scheduling checkups through a mobile app would be useful.
4. **Personalized Pregnancy Care**: Demonstrated the value of personalized maternal health support, with 88% *(14 of 16)* of pregnant mothers interested in stage-specific health tips and updates.
5. **Rural Healthcare Connectivity**: Highlighted geographic barriers to maternal healthcare, with 76% *(28 of 37)* of respondents reporting that distance/travel makes access more difficult.

### 2.5 Feature Mapping from Respondent's Needs

| Respondent Group | Identified Need | Survey Finding | Design Decision | Feature |
|---|---|---|---|---|
| Pregnant Mothers, Caregivers | Reduce travel burden for routine checkups | 94% interested in video consults; 76% cite distance as a barrier | Prioritize low-bandwidth-friendly video consultation flow | Teleconsultation |
| Mothers, Pregnant Mothers | Coordinate prenatal visits without phone-tag | 84% / 90% want mobile scheduling | In-app calendar with reminders | Appointment Scheduling |
| Fathers, Caregivers | Manage prescriptions/refills on someone else's behalf | 84% overall useful, highest among Fathers/Caregivers | Digital, shareable prescription records | Digital Prescription Access |
| Pregnant Mothers, Mothers | Get relevant info without waiting for a clinic visit, while still trusting urgent issues to a human | 70% interested in AI help; 65% of those still want human escalation | AI assistant scoped to general Q&A with a "talk to a provider" handoff | AI-Assisted Pregnancy Info |
| Pregnant Mothers | Want guidance specific to current stage, not generic content | 88% value stage-specific tips | Tips engine keyed to trimester/week | Personalized Pregnancy Tips |
| Rural respondents specifically | Feel disconnected from urban specialists | 51% say rural–urban referral connectivity is weak | Referral routing between rural health centers and urban specialists | Rural–Urban Connectivity |
| Mothers, Pregnant Mothers | Want peer support, less so Fathers | 73% / 63% interested; Fathers split | Opt-in community space, not forced participation | Community / Peer Support |

## Project Preview

<p align="center">
  <img src="./public/onboard.png" alt="Left Image" width="250" />
  <img src="./public/login.png" alt="Center Image" width="250" />
  <img src="./public/home.png" alt="Right Image" width="250" />
</p>

<p align="center">
  <img src="./public/doctor.png" alt="Left Image" width="250" />
  <img src="./public/call.png" alt="Center Image" width="250" />
  <img src="./public/chatbot.png" alt="Right Image" width="250" />
</p>