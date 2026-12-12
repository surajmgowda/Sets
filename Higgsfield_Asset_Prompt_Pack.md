# Higgsfield AI Visual Asset Pack & Android APK Guide
**Sets — Phase 4 Drop-In Pipeline**

## 1. Zero-Code Drop-In Folder Structure
Create an `assets/` folder in the root of your GitHub repository alongside `index.html`:

```text
your-repo/
├── index.html
├── .github/
│   └── workflows/
│       └── android-build.yml
└── assets/
    ├── manifest.json
    ├── cards/
    │   ├── tiger.webp
    │   ├── peacock.webp
    │   ├── lotus.webp
    │   └── ... (any subset works; missing cards auto-fallback to built-in icons)
    └── models/
        └── brass_bell.glb   (optional 3D prop)
```

---

## 2. Ready-to-Use `assets/manifest.json`
Save this file as `assets/manifest.json`. The Phase 3 `AssetPipeline` in `index.html` automatically detects it when hosted on GitHub Pages or compiled into your Android APK.

```json
{
  "cards": {
    "tiger": "assets/cards/tiger.webp",
    "peacock": "assets/cards/peacock.webp",
    "lotus": "assets/cards/lotus.webp",
    "elephant": "assets/cards/elephant.webp",
    "crown": "assets/cards/crown.webp",
    "diya": "assets/cards/diya.webp",
    "tabla": "assets/cards/tabla.webp",
    "chakra": "assets/cards/chakra.webp",
    "mango": "assets/cards/mango.webp",
    "dosa": "assets/cards/dosa.webp",
    "chai": "assets/cards/chai.webp",
    "biryani": "assets/cards/biryani.webp",
    "jalebi": "assets/cards/jalebi.webp",
    "coconut": "assets/cards/coconut.webp",
    "laddu": "assets/cards/laddu.webp",
    "chili": "assets/cards/chili.webp",
    "bat": "assets/cards/bat.webp",
    "trophy": "assets/cards/trophy.webp",
    "fire": "assets/cards/fire.webp",
    "ball": "assets/cards/ball.webp",
    "stadium": "assets/cards/stadium.webp",
    "medal": "assets/cards/medal.webp",
    "bolt": "assets/cards/bolt.webp",
    "gloves": "assets/cards/gloves.webp"
  },
  "props": {
    "bell": "assets/models/brass_bell.glb"
  }
}
```

---

## 3. Higgsfield AI Prompt Pack (Nano Banana Pro / GPT Image 2)
Use **1:1 square aspect ratio**, **transparent or clean ivory background**, and export as **WebP (`512x512`, < 60 KB each)** for instant mobile loading.

### Shared Style Suffix (append to every card prompt)
> `stylized Indian miniature royal emblem, crisp golden filigree accents, rich vibrant studio lighting, centered isolated icon on pure warm ivory background, mobile esports card game art, clean silhouette, no text, no playing card suit symbols`

### Pack 1: Royal Bharat (`royal`)
- **`tiger`**: Majestic Bengal tiger head wearing subtle royal Mysore gold ornament, fiery saffron glow + *[Shared Style Suffix]*
- **`peacock`**: Regal Indian peacock with fanned emerald and sapphire tail feathers, subtle gold shimmer + *[Shared Style Suffix]*
- **`lotus`**: Blooming pink sacred lotus floating on golden ripples, delicate dew drops + *[Shared Style Suffix]*
- **`elephant`**: Ceremonial Mysuru Dasara royal elephant with embroidered velvet and gold headpiece + *[Shared Style Suffix]*
- **`crown`**: Ornate Maharaja gold and ruby crown with emerald centerpiece + *[Shared Style Suffix]*
- **`diya`**: Hand-painted terracotta Diwali diya lamp with warm glowing golden flame + *[Shared Style Suffix]*
- **`tabla`**: Pair of classical Indian tabla drums with polished brass bayan and wood dayan + *[Shared Style Suffix]*
- **`chakra`**: Luminous royal sapphire and gold ornamental mandala chakra emblem + *[Shared Style Suffix]*

### Pack 2: Desi Flavors (`desi`)
- **`mango`**: Ripe golden Alphonso mango with fresh green leaf and glossy sheen + *[Shared Style Suffix]*
- **`dosa`**: Crispy golden-brown Mysore masala dosa roll on a banana leaf with tiny chutney bowls + *[Shared Style Suffix]*
- **`chai`**: Steaming glass of Indian cutting masala chai in a brass holder with star anise + *[Shared Style Suffix]*
- **`biryani`**: Ornate copper handi pot of fragrant saffron dum biryani with steam swirls + *[Shared Style Suffix]*
- **`jalebi`**: Spiral of glossy saffron-orange crispy jalebi with pistachio slivers + *[Shared Style Suffix]*
- **`coconut`**: Fresh green tender coconut (elaneer) with a bamboo straw and splash droplets + *[Shared Style Suffix]*
- **`laddu`**: Pyramidal stack of golden motichoor laddus garnished with silver varq + *[Shared Style Suffix]*
- **`chili`**: Fiery glossy red Guntur mirchi chili pepper with subtle spark glow + *[Shared Style Suffix]*

### Pack 3: Cricket Icons (`cricket`)
- **`bat`**: Pro English willow cricket bat with gold grip and dynamic energy swoosh + *[Shared Style Suffix]*
- **`trophy`**: Gleaming golden championship cricket trophy with emerald base + *[Shared Style Suffix]*
- **`fire`**: Blazing cricket ball trailing golden-orange sixer flames + *[Shared Style Suffix]*
- **`ball`**: Polished crimson leather cricket ball with crisp white stitched seam + *[Shared Style Suffix]*
- **`stadium`**: Illuminated night cricket stadium bowl with glowing floodlights + *[Shared Style Suffix]*
- **`medal`**: Gold MVP finisher medallion with emerald and saffron ribbon + *[Shared Style Suffix]*
- **`bolt`**: Electric purple-and-gold lightning bolt shattering wooden cricket stumps + *[Shared Style Suffix]*
- **`gloves`**: Pro wicketkeeper gloves catching a glowing cricket ball + *[Shared Style Suffix]*

### Optional 3D Prop (Higgsfield Multi-Image to 3D → `.glb`)
- **`brass_bell.glb`**: `Antique polished Indian royal brass desk bell with carved lotus pedestal, PBR metallic gold finish, clean centered studio turntable view, game-ready low-poly prop`

---

## 4. Mobile GitHub Upload → Android APK (3 Steps)
1. Create a new GitHub repo on your phone and upload **`index.html`** to the repo root (plus your optional `assets/` folder).
2. Create **`.github/workflows/android-build.yml`** and paste/upload the companion workflow file.
3. Open the **Actions** tab → run **Build Sets Android APK** → download **`Sets.apk`** from **Releases** (auto-configured for `sensorLandscape` on OnePlus 15R & Android).
