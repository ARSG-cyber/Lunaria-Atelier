# Lunaria Atelier

![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=1A1A1A)
![CSS](https://img.shields.io/badge/CSS3-Responsive-1572B6?logo=css3&logoColor=white)
![License](https://img.shields.io/badge/license-Not%20specified-lightgrey)

A polished, responsive website for **Lunaria Atelier**, a luxury beauty and skincare studio. The experience combines editorial storytelling, treatment discovery, studio imagery, journal content, and an interactive five-step appointment booking interface.

## Highlights

- Editorial desktop experience with a refined luxury visual system
- Mobile app-style layout and bottom navigation
- Responsive treatment catalogue with detailed ritual modals
- Interactive studio gallery with keyboard and button navigation
- Journal reader with full article layouts
- Five-step appointment scheduler:
  - Treatment selection
  - Specialist selection
  - Date and time selection
  - Guest details
  - Reservation confirmation
- Smooth navigation, mobile drawer, toasts, and newsletter feedback
- SEO metadata and Open Graph tags
- No framework dependencies; vanilla JavaScript modules compiled by Vite

## Preview

Run the project locally to explore the editorial website and switch to the mobile app preview using the **Preview Mobile App** control.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Semantic page structure |
| CSS3 | Design system, responsive layouts, and app-style presentation |
| JavaScript ES Modules | Interactive application behavior |
| Vite 6 | Development server and production bundling |

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```powershell
git clone https://github.com/ARSG-cyber/Lunaria-Atelier.git
cd Lunaria-Atelier
npm install
```

### Development

```powershell
npm run dev
```

Open the local URL shown by Vite, typically `http://localhost:5173`.

### Production Build

```powershell
npm run build
```

The optimized website is generated in `dist/`.

### Preview the Production Build

```powershell
npm run preview
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

## Project Structure

```text
.
├── index.html                  # Main website markup and SEO metadata
├── public/
│   └── images/                 # Publicly served editorial and studio assets
├── src/
│   ├── scripts/
│   │   ├── app-switcher.js     # Desktop/mobile app mode switcher
│   │   ├── booking.js          # Appointment engine and reservation state
│   │   ├── journal-reader.js   # Journal article modal reader
│   │   ├── lightbox.js         # Studio gallery lightbox
│   │   ├── main.js             # Application initialization
│   │   └── treatments-modal.js # Treatment catalogue and detail modals
│   └── styles/
│       ├── app-mode.css        # Mobile app presentation
│       ├── base.css            # Global reset and layout foundations
│       ├── components.css      # Buttons, navigation, modals, and reusable UI
│       ├── sections.css        # Page section layouts
│       └── variables.css       # Colors, typography, spacing, and design tokens
├── dist/                       # Generated production files
├── package.json
└── package-lock.json
```

## Key Interactions

### Treatment Discovery

Treatment cards open a detailed modal containing the ritual duration, price, experience steps, and recommended use cases.

### Studio Gallery

The studio gallery supports:

- Previous and next controls
- Keyboard arrow navigation
- Escape-key closing
- Click-outside closing

### Booking Experience

The scheduler currently runs entirely in the browser. It maintains selection state while moving through the booking steps and generates an on-screen reference code after confirmation.

> The booking, newsletter, and calendar interactions are front-end demonstrations. They do not send data to a server or create real appointments until a booking API, email service, and calendar integration are connected.

### Dual Layout Mode

The header toggle and floating desktop control switch the website between the full editorial desktop view and a mobile app-style presentation.

## Customization

- Update brand colors and typography in `src/styles/variables.css`
- Update treatments and specialist data in `src/scripts/booking.js`
- Update expanded treatment details in `src/scripts/treatments-modal.js`
- Update journal articles in `src/scripts/journal-reader.js`
- Update studio gallery content in `src/scripts/lightbox.js`
- Replace or add images in `public/images/`
- Update contact details and page copy in `index.html`

## Deployment

Deploy the contents of `dist/` to any static hosting provider, such as:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Azure Static Web Apps

Before deployment, update social images, domain metadata, contact information, and all placeholder links as needed.

## Browser Support

The website uses modern HTML, CSS, and JavaScript features and is intended for current versions of Chrome, Edge, Firefox, and Safari.

## Maintainer

**Lunaria Atelier Web Experience**

## License

No license has been specified for this repository. Add a license file before distributing or using this project outside your organization.
