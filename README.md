# Subfields 3D Website

The website for **Subfields 3D** by JPHON: a 3D stage and LED wall visualiser for Resolume Arena.

It is hosted free on **GitHub Pages**. There is no server or database. All text lives in one file (`docs/data/content.json`), and you edit it in the built-in **Admin panel**. It is built the same way as the MultiAngle Studio website.

- Live site: **https://jijialbor.github.io/SubFields3D/**
- Admin: **https://jijialbor.github.io/SubFields3D/admin/**
- Repository: https://github.com/jijialbor/SubFields3D

```
website/
├─ RUN_PREVIEW.bat          ← double-click to preview on your PC
├─ README.md
└─ docs/                    ← THE WEBSITE (GitHub Pages serves this folder)
   ├─ index.html            HOME
   ├─ tutorial.html         TUTORIAL
   ├─ download.html         DOWNLOAD
   ├─ about.html            ABOUT
   ├─ pricing.html          PRICING (licences, FAQ, contact)
   ├─ admin/                Admin panel (edit everything without touching code)
   ├─ data/content.json     All text, features, plans, tutorials, releases
   └─ assets/               CSS, JS, logo, uploaded images (screenshot)
```

---

## 1. Turn on GitHub Pages (one time)

1. Open https://github.com/jijialbor/SubFields3D → **Settings → Pages**.
2. **Source:** Deploy from a branch. **Branch:** `main`, folder **`/docs`** → **Save**.
3. Wait 1–2 minutes. The site is then live at **https://jijialbor.github.io/SubFields3D/**

---

## 2. Edit the website (Admin panel)

Open **https://jijialbor.github.io/SubFields3D/admin/**

The first time, you need a **GitHub access token**, which works as your private admin password:

1. GitHub → profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. **Repository access:** Only select repositories → `SubFields3D`
3. **Permissions → Repository permissions → Contents: Read and write** (nothing else)
4. Copy the token and paste it into the Admin login.

Edit any tab, then press **Save & publish**. The live site updates in about 1–2 minutes.

**Security:** anyone can open the admin page, but nobody can change anything without your token. The token is kept only in your browser, never in the website files. If it leaks, delete it on GitHub and make a new one.

| Tab | What you can change |
|---|---|
| Dashboard | Setup checklist: what's still missing |
| General & images | Name, tagline, links, **contact email**, logo, **hero screenshot** |
| Home page | Hero text, highlights, **who it is for**, mission, licence call-to-action |
| Features | Feature list. Only "Published" features are shown |
| Tutorials | YouTube tutorial videos and topics |
| Download | Versions, what's new, requirements, install steps, the licence request button |
| About page | Story, why, problems, philosophy, future goals, developer section |
| Pricing | **Licence plans and prices**, what every licence includes, FAQ, contact text |

---

## 3. Releases and the installer

Subfields 3D is **licensed**, so the Download page does **not** give the installer away by default.
When a release has **no download link**, the page shows **REQUEST A 30-DAY TRIAL**, which takes visitors to the contact section of the Pricing page.
You then send the installer to customers yourself.

To add a new version: Admin → **Download** → **Add release** → version, date, size, what's new → **Save & publish**.

If you want a public download (like MultiAngle Studio's **DOWNLOAD EXE** button): GitHub repo → **Releases → Draft a new release** → attach `installer_output\Subfields 3D Setup 1.4.0.exe` → **Publish**. Then paste the file's link into the release's *Download link*.
Do **not** put installers inside `docs/`: GitHub refuses files over 100 MB, and the site would get slow.

---

## 4. Preview on your PC (optional)

Double-click **`RUN_PREVIEW.bat`** (needs Python or Node.js). It opens:
- the website at http://localhost:8080/
- the Admin in **local test mode**: saving downloads a new `content.json` for you to put in `docs/data/`.

---

## Things to finish

- [x] **Contact:** email and phone are set, the same as MultiAngle Studio (Admin → General & images to change them).
- [x] **Hero screenshot:** a real screenshot of Subfields 3D (the example concert stage with the test pattern). Replace it with your own show at any time (Admin → General & images).
- [ ] **Prices:** plans show "Contact us for pricing" until you enter prices in Admin → Pricing. You can also add a note such as "Payment is for lifetime use. Every payment covers 3 updates" if you sell it that way (JPHON Software Manager supports lifetime licences with updates).
- [ ] **Download button:** optional public download through a GitHub Release (see section 3).
- [ ] **Tutorials:** no videos yet, so the page lists the planned topics. Add YouTube links in Admin → Tutorials.
- [ ] **Feature screenshots:** optional. Each feature can have one (e.g. the Preview Monitor with your own show).
- [ ] Read the **About** and **Pricing** texts and adjust them in your own words.
