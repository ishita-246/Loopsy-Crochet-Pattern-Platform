# 🧶 Loopsy — Your World, Stitched Together

> The all-in-one platform for crochet lovers, makers, content creators, and fashion enthusiasts.

![Loopsy Banner](docs/banner-placeholder.png)

---

## ✨ Features

| Feature | Description | Status |
|---|---|---|
| 🔍 **Search** | Search tutorials, patterns, tools, creators & listings | ✅ Prototype |
| 🎥 **Video Tutorials** | Curated YouTube tutorials by skill level & stitch type | ✅ Prototype |
| 📐 **Smart Patterns** | Written tutorials with adjustable measurements & unit conversion | ✅ Prototype |
| 🪄 **AI Pattern Finder** | Upload a photo → get a full crochet pattern via ML/AI | 🔨 In Progress |
| 🛒 **Tools & Supplies** | Shop hooks, yarn & accessories (Amazon + indie sellers) | ✅ Prototype |
| 🧶 **Marketplace** | Buy & sell handmade crochet items | 🔨 In Progress |
| 💬 **Community** | Posts, stitch-alongs, events, trending tags | ✅ Prototype |
| ⭐ **Creator Boost** | Featured placement & brand tools for crochet creators | 🔨 In Progress |

---

## 🎨 Design

**Color Palette**

| Swatch | Name | Hex |
|---|---|---|
| 🌸 | Blush | `#FFCFD8` |
| 🌺 | Petal | `#FFA6CA` |
| 🌹 | Rose | `#FF9CB4` |
| 💗 | Berry | `#F47EAB` |

**Typography**
- Display: `Playfair Display` (headings, brand)
- Body: `DM Sans` (UI, copy)
- Accent: `Cormorant Garamond` (labels, eyebrows)

---

## 🏗️ Tech Stack

```
Frontend     Next.js 14 (App Router) + TypeScript
Styling      Tailwind CSS + CSS Variables
Database     Supabase (PostgreSQL)
Auth         Supabase Auth / NextAuth.js
Storage      Cloudinary (images & uploads)
Payments     Stripe (marketplace transactions)
AI Feature   Claude Vision API / GPT-4o Vision
Video API    YouTube Data API v3
Affiliate    Amazon Product Advertising API
Hosting      Vercel
```

---

## 📁 Project Structure

```
loopsy/
├── public/                  # Static assets, icons, og-images
├── src/
│   ├── app/                 # Next.js App Router pages
│   │   ├── page.tsx         # Home / Landing
│   │   ├── tutorials/       # Video tutorials page
│   │   ├── patterns/        # Written patterns + adjuster
│   │   ├── marketplace/     # Buy & sell listings
│   │   ├── tools/           # Tools & supplies shop
│   │   ├── community/       # Feed, posts, events
│   │   ├── creators/        # Creator profiles + boost
│   │   └── ai/              # AI pattern finder
│   ├── components/          # Reusable UI components
│   │   ├── ui/              # Buttons, cards, inputs
│   │   ├── layout/          # Nav, Footer, Sidebar
│   │   ├── tutorials/       # TutorialCard, VideoPlayer
│   │   ├── patterns/        # PatternAdjuster, MeasurementSlider
│   │   ├── marketplace/     # ProductCard, ListingForm
│   │   ├── community/       # PostCard, CommentThread
│   │   └── creators/        # CreatorCard, BoostBadge
│   ├── lib/                 # Utilities & API clients
│   │   ├── supabase.ts
│   │   ├── stripe.ts
│   │   ├── youtube.ts
│   │   ├── amazon.ts
│   │   └── ai.ts
│   └── styles/
│       └── globals.css      # CSS variables & base styles
├── docs/                    # Design assets, wireframes
├── .env.example             # Environment variable template
├── .gitignore
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- Supabase account
- Stripe account (for marketplace)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/loopsy.git
cd loopsy

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Fill in your API keys (see below)

# 4. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see Loopsy running locally.

---

## 🔐 Environment Variables

Create a `.env.local` file based on `.env.example`:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
STRIPE_PUBLIC_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

# YouTube Data API
YOUTUBE_API_KEY=

# Amazon Product Advertising API
AMAZON_ACCESS_KEY=
AMAZON_SECRET_KEY=
AMAZON_ASSOCIATE_TAG=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# AI (Claude or OpenAI for vision)
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
```

---

## 🗺️ Roadmap

### v0.1 — MVP (Current)
- [x] Static HTML prototype
- [x] Design system & color palette
- [x] Interactive pattern adjuster (cm / inches)
- [x] UI for all 8 core features

### v0.2 — Core App
- [ ] Next.js migration
- [ ] Supabase database + auth
- [ ] Real YouTube tutorial search
- [ ] Pattern database with adjustable measurements

### v0.3 — Marketplace
- [ ] Listing creation & management
- [ ] Stripe payments integration
- [ ] Seller profiles & reviews

### v0.4 — AI Feature
- [ ] Photo upload pipeline
- [ ] Vision AI stitch detection
- [ ] Pattern generation from image

### v1.0 — Full Launch
- [ ] Community feed & stitch-alongs
- [ ] Creator Boost program
- [ ] Mobile app (React Native)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Commit your changes
git commit -m "feat: add your feature"

# Push and open a PR
git push origin feature/your-feature-name
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 💌 Contact

Built with 🧶 and love. Questions? Open an issue or reach out via the community forum.

---

*Loopsy — For Makers, Dreamers & Creators.*
