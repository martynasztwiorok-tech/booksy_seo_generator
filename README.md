# CASE STUDY: Booksy Sale Profile Architect
> **An AI-native tool that generates SEO-optimised "About Us" profiles for Booksy providers — built from inside the platform.**

| Info | Details |
| :--- | :--- |
| **Product** | Booksy Sale Profile Architect |
| **Author** | Onboarding Specialist, Booksy |
| **Application** | AI Native Engineer Program — Booksy |
| **Stack** | Python · Google Gemini API · Claude · Cursor |
| **Status** | Working prototype — portfolio submission |

---

## 1. The Challenge
As a Booksy Onboarding Specialist, I work directly with new providers. One pattern became impossible to ignore: salon owners and independent beauty professionals consistently struggle to write their own "About Us" sections.

This is not a writing problem — it is a **knowledge gap**. Most providers do not know:
* That search engines index Booksy profile text and match it against location-based queries.
* That the **city name must appear in its nominative (dictionary) form** to surface in Google — e.g., "Warszawa" instead of "w Warszawie".
* That the ratio of profile views to completed bookings is directly influenced by professional copy.

The result? Providers lose bookings they never knew were available, and Booksy loses independent booking volume.

## 2. The AI-Native Solution
**Booksy Sale Profile Architect** is a Python tool that takes raw inputs (services, prices, address, city) and uses an LLM to generate a polished, SEO-ready "About Us" section in seconds.

### Core Insight
The hardest part is not generating text — it is enforcing business logic (like the SEO city-name rule) within that text. LLMs handle the language; code enforces the rules.

### AI Tools Used in Development
* **Claude (Anthropic):** Logic design, prompt engineering, and stress-testing edge cases (e.g., Polish inflection).
* **Google Gemini API:** The production LLM called at runtime for content generation.
* **Cursor:** AI-assisted IDE used to write, debug, and refactor the Python codebase.

## 3. Technical Implementation

### 3.1 The City-Name SEO Rule (The "Mianownik" Logic)
The tool forces the nominative form by accepting `CITY` as a separate variable and injecting it directly into the prompt:

```python
# prompts.py
DESCRIPTION_PROMPT = """
2. CITY: Use "{city}" naturally at least once — as if a local
   client would search for it (SEO). Use the exact form provided.
   Do NOT decline or inflect the city name.
"""
