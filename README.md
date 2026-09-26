# ENT Endoscopy System

A comprehensive medical reporting system for ENT (Ear, Nose, Throat) endoscopy procedures and PhilHealth CF4 claim forms.

## 📁 Project Structure

```
ENT-Endoscopy-report/
├── index.html              # Main menu / Dashboard
├── nasalEndoscopy.html     # Nasal Endoscopy Report Form
├── laryngealEndoscopy.html # Laryngeal Endoscopy Report Form
├── cf4Form.html            # PhilHealth CF4 Claim Form
├── settings.html           # Application Settings (Endoscopy + CF4)
├── manifest.json           # PWA Manifest
├── sw.js                   # Service Worker (Offline support)
│
├── function/               # JavaScript Logic
│   ├── index.js            # Main application logic (all pages)
│   └── cf4.js              # CF4 form specific logic
│
├── js/lib/                 # Local library copies (work fully offline)
│   ├── jspdf.umd.min.js    # jsPDF 2.5.1 (PDF generation)
│   ├── html2canvas.min.js  # html2canvas 1.4.1 (PDF rendering)
│   ├── cropper.min.js      # Cropper.js 1.6.2 (image cropping)
│   ├── pdf.min.js          # PDF.js 3.11.174 (PDF text extraction)
│   └── pdf.worker.min.js   # PDF.js worker (offline)
│
├── css/lib/                # Local stylesheet copies
│   └── cropper.min.css     # Cropper.js styles
│
├── style/                  # Stylesheets
│   ├── index.css           # Main stylesheet (all pages)
│   └── cf4.css             # CF4 form specific styles
│
├── image/                  # Images & Logos
│   ├── ent-logo.webp       # ENT logo
│   ├── rmci-logo.png       # RMCI logo
│   ├── cumc-logo.png       # CUMC logo
│   └── philhealth-logo.webp # PhilHealth logo
│
├── docs/                   # Reference Documents
│   ├── CF4_CF4_Form.pdf    # CF4 Form reference
│   └── WAFO_CF4_Form.pdf   # WAFO CF4 Form reference
│
└── README.md               # This file
```

## 🚀 Features

### Endoscopy Reports
- **Nasal Endoscopy** - Create detailed nasal endoscopy reports
- **Laryngeal Endoscopy** - Create detailed laryngeal endoscopy reports
- Image attachment with cropping and video-to-image capture
- Auto-generated impressions and recommendations
- Editable PDF export (text-based, not image-based)
- **Save Draft** - Saves the whole report (fields + images) as a JSON draft file so you can continue editing later
- **Open Draft** - Restores a saved draft file so you can keep editing a report
- Native print support
- Auto-save to localStorage

### CF4 Form
- PhilHealth CF4 Claim Form (February 2020 version)
- Auto-fill HCI information from settings
- Checkbox grids for symptoms and physical examination
- Editable PDF export
- Print support

### Settings
- **Endoscopy Settings** - Clinic info, header styling, logos, procedure templates, physician lists
- **CF4 Form Settings** - HCI defaults for the CF4 form
- Dark mode support
- **Full offline capability (PWA)** - All pages, PDF generation, image cropping, and PDF.js run from local copies, so the system works with NO internet connection. Open the app once while online so the service worker caches the files, then it works offline anywhere.

## 🎨 Design

- Professional medical teal/blue color palette
- Clean, modern card-based layout
- Responsive design for mobile and tablet
- Dark mode support
- Sticky headers with auto-collapse on scroll

## 🛠️ Development

To run locally, simply open `index.html` in a browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

Then visit `http://localhost:8000`

## 📱 PWA Installation

The app is a Progressive Web App (PWA) and can be installed on:
- **Android**: Chrome menu → "Add to Home screen"
- **iOS**: Share button → "Add to Home Screen"
- **Desktop**: Install icon in browser address bar

## 📄 License

For internal clinic use only.