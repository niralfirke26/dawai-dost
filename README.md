# 💊 Dawai Dost — Your Family's AI Medicine Helper

> One photo of your medicine strips → a clear, spoken daily schedule in your own language.

**Built for:** Build with Gemini: Pune Metro Edition (GDG Pune) · 5th December 2026
**Theme:** Civic and Community Tools (Accessibility & Local Languages)
**Team:** Niral Firke (Solo)

> 🚧 **Status:** Project plan only. The prototype will be built live during the Metro Hackathon on 5th December, as required by the rules.

---

## 🩺 The Problem

Many elderly Indians take 5–10 medicines every day, prescribed by different doctors and bought as different brands. Labels are in tiny English print, prescriptions are hard to read, and timings are confusing. This leads to dangerous everyday mistakes:

- ❌ Missed or doubled doses
- ❌ The same salt taken twice under two brand names (e.g. Crocin + Dolo, both paracetamol)
- ❌ Expired medicines still being used
- ❌ No idea what each tablet is actually for

## 💡 The Solution

**Dawai Dost** is a simple, voice-friendly web app. Take one photo of all your medicine strips (and optionally the doctor's prescription), and it will:

1. **Identify each medicine** and explain what it's for in simple **Marathi, Hindi or English**
2. **Build a visual daily schedule** (☀️ morning · 🌤️ afternoon · 🌙 night, before or after food), based strictly on the prescription
3. **Catch dangerous mistakes:** duplicate salts, expired strips, and medicines not on the prescription
4. **Read everything aloud** for users who can't read easily
5. **Create a shareable medicine chart** to print or send on WhatsApp

## 🛡️ Safety by Design

- Never prescribes or changes doses
- Only reads what's printed on strips and the prescription
- Shows a confidence level for every reading
- Always advises confirming with a doctor or pharmacist

## 🧠 How Gemini Powers It

| Capability | Use in Dawai Dost |
|---|---|
| **Multimodal vision** | Reads several strips in one photo (brand, salt, strength, expiry) and printed or handwritten prescriptions |
| **Reasoning** | Matches medicines to the prescription, detects duplicate salts, checks expiry dates |
| **Structured output** | JSON that drives the visual schedule and warning cards |
| **Multilingual** | Explains everything in Marathi, Hindi or English |

## 🛠️ Planned Tech Stack

- **Gemini API** via **Google AI Studio** and **Antigravity**
- Mobile-friendly **web app**
- Browser **text-to-speech** for read-aloud
- Deployed on **Google Cloud Run**

## 🗺️ Planned Flow

```
📸 Photo of strips + prescription
        ↓
🧠 Gemini (vision + reasoning)
        ↓
📋 Structured JSON
        ↓
🗓️ Visual schedule  ·  ⚠️ Warnings  ·  🔊 Read aloud  ·  📤 Share chart
```

## 🔗 Links

- **Live app (Cloud Run):** _to be added on 5th December_
- **Demo video:** _to be added on 5th December_

## 🌍 Impact

Medicine mistakes among the elderly are common, dangerous and preventable. Dawai Dost turns a confusing pile of strips into a clear, spoken schedule in the user's own language, using only a phone camera. It gives seniors independence and gives families peace of mind.

---

⚠️ *Dawai Dost is a reading and reminder aid, not medical advice. Always consult your doctor or pharmacist.*

#BuildwithGemini · GDG Pune
