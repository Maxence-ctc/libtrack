# 📖 LibTrack — Your Reading Journey

LibTrack is a front-end-only Streamlit web application that combines an **online library platform** with **social reading features**. It promotes reading by allowing users to:

- Discover and borrow books
- Write reviews and share posts
- Track reading history and borrowings
- Earn badges and compete on leaderboards
- Receive personalized book recommendations

> **Important:** This project is **front-end only**. All data is mocked (fake). No real database, back-end, or API exists yet. Every button and form is prepared and commented for future API integration.

---

## 🚀 Quick Start (Step-by-Step for Beginners)

### Step 1 — Install Python

1. Go to https://www.python.org/downloads/
2. Download the latest version (Python 3.11 or newer)
3. During installation, **check the box that says "Add Python to PATH"**
4. Click Install

### Step 2 — Open VS Code Terminal

In VS Code, go to **Terminal → New Terminal** (at the top menu bar).

### Step 3 — Navigate to the project folder

In the terminal, type:
```bash
cd path/to/libtrack
```
Replace `path/to/libtrack` with the actual path where you saved this project.

### Step 4 — Install dependencies

```bash
pip install -r requirements.txt
```

This installs Streamlit and all required libraries.

### Step 5 — Run the app

```bash
streamlit run app.py
```

The app will open automatically in your browser at: **http://localhost:8501**

---

## 📁 Project Structure

```
libtrack/
│
├── app.py                      ← ENTRY POINT — Home Feed page
├── requirements.txt            ← Python dependencies
├── README.md                   ← This file
│
├── pages/                      ← All pages of the app
│   ├── 01_Login.py             ← Login form
│   ├── 02_Register.py          ← New account registration
│   ├── 03_Discovery.py         ← Browse and search books
│   ├── 04_Borrowings.py        ← Current loans, reservations, history
│   ├── 05_Book_Detail.py       ← Single book detail view
│   ├── 05_Posts_Reviews.py     ← Community feed + write review
│   ├── 06_Create_Review.py     ← Dedicated review writing form
│   ├── 06_Reading_History.py   ← Personal reading history
│   ├── 07_Create_Post.py       ← Create a community post
│   ├── 08_Profile.py           ← User profile page
│   ├── 09_Settings.py          ← Account settings and privacy
│   └── 10_Stats_Leaderboard.py ← Platform stats and leaderboard
│
├── components/                 ← Reusable UI elements
│   ├── ui_helpers.py           ← CSS, navbar, badges, avatars, helpers
│   └── __init__.py
│
├── data/                       ← Mock data
│   ├── mock_data.py            ← All fake data used in the app
│   └── __init__.py
│
└── assets/                     ← Static files (images, etc.)
```

---

## 📄 Page Descriptions

| Page | File | Description |
|------|------|-------------|
| Home Feed | `app.py` | Welcome, quick search, recommended books, community feed |
| Login | `01_Login.py` | Email + password login form |
| Register | `02_Register.py` | New account with genre preferences |
| Discovery | `03_Discovery.py` | Browse books by category, search, sort |
| Borrowings | `04_Borrowings.py` | Active loans, reservations, borrowing history |
| Book Detail | `05_Book_Detail.py` | Full book page with reviews and borrow options |
| Posts & Reviews | `05_Posts_Reviews.py` | Write reviews + view activity feed |
| Create Review | `06_Create_Review.py` | Dedicated review form |
| Reading History | `06_Reading_History.py` | Past borrowings with reading habits |
| Create Post | `07_Create_Post.py` | Create a community post |
| Profile | `08_Profile.py` | User profile with stats, badges, wishlist |
| Settings | `09_Settings.py` | Edit profile, privacy, recommendation preferences |
| Stats & Leaderboard | `10_Stats_Leaderboard.py` | Platform stats, most borrowed, leaderboard, badges |

---

## 🎨 Design System

The app uses a warm, elegant, library-inspired color palette:

| Color | Hex | Usage |
|-------|-----|-------|
| Dark green | `#1F3F2E` | Navbar, buttons, headings |
| Mid green | `#3E7255` | Book covers, highlights |
| Light green | `#DFF2DF` | Active sidebar, soft badges |
| Gold | `#D2B354` | Avatars, ratings, badges |
| Brown | `#654421` | Earthy accents |
| Beige | `#EFE5DA` | Physical tags, neutral badges |
| Background | `#FAFAF7` | Page background |

Fonts: **Playfair Display** (headings) + **Source Serif 4** (body) — loaded from Google Fonts.

---

## 🔌 Future API Integration

Every form input and button is annotated with comments explaining which API endpoint it will connect to. For example:

```python
# In production: POST /api/auth/login { email, password }
# Returns: { token, user_id }
```

When the back-end is ready, replace the mock validation logic with real `requests.post(...)` calls and replace `data/mock_data.py` with live API responses.

---

## ❓ Troubleshooting

**"streamlit: command not found"**
→ Try: `python -m streamlit run app.py`

**"ModuleNotFoundError"**
→ Make sure you ran `pip install -r requirements.txt` in the correct folder.

**Page doesn't load after clicking a button**
→ Streamlit refreshes the page on interaction — this is normal behavior.

**Font doesn't load**
→ Make sure you have an internet connection (fonts are loaded from Google Fonts).# libtrack
