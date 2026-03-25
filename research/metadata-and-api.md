# Human Resources - Metadata & API Endpoints

## NFT Metadata Schema

Each item in the collection contains the following fields:

### Core Fields
- `index` -- Token ID
- `filename` -- Image filename
- `roleName` -- Job title
- `jobNumber` -- Job number (001-100)
- `scoreClass` -- Class tier (0-9)
- `score` -- Rarity score
- `isClone` -- Boolean, whether this is a Clone

### Asset Layer Paths
- `skin_path` -- Base mannequin skin layer
- `clothing_path` -- Clothing composite
- `hair_path` -- Hair layer
- `facialHair_path` -- Facial hair layer
- `glasses_path` -- Glasses layer
- `hat_path` -- Hat layer
- `mask_path` -- Mask layer
- `vrGoggles_path` -- VR goggles layer
- `headsetBack_path` -- Headset back layer
- `headsetFront_path` -- Headset front layer
- `bg_path` -- Background layer
- `cloneBadge_path` -- Clone badge layer

### Trait Object (23 Properties)
Full traits object with all trait categories (Class, Job, Main Color, Genetic Material, Age, Mood, Hair, Hair Color, Beard, Glasses, Mask, Hat, Headset, Clothing Base, Clothing Layers, Extras, Generation, Special Ability, Vibe, Background, Terminated, etc.)

### Additional Fields
- `icon_path` -- Path to job icon
- `icon_name` -- Job icon name
- `icon_score` -- Icon rarity score
- `prompt` -- The AI prompt used for generation

## API Endpoints

### Metadata

| Endpoint | Description |
|----------|-------------|
| `https://tabcorp.industries/hr/newbatch/manifest.json` | Metadata manifest (10 batch files, 1000 items each) |
| `https://tabcorp.industries/hr/newbatch/batch-000.json` | Batch 0 (items 0-999) |
| `https://tabcorp.industries/hr/newbatch/batch-001.json` | Batch 1 (items 1000-1999) |
| `https://tabcorp.industries/hr/newbatch/batch-002.json` | Batch 2 (items 2000-2999) |
| `https://tabcorp.industries/hr/newbatch/batch-003.json` | Batch 3 (items 3000-3999) |
| `https://tabcorp.industries/hr/newbatch/batch-004.json` | Batch 4 (items 4000-4999) |
| `https://tabcorp.industries/hr/newbatch/batch-005.json` | Batch 5 (items 5000-5999) |
| `https://tabcorp.industries/hr/newbatch/batch-006.json` | Batch 6 (items 6000-6999) |
| `https://tabcorp.industries/hr/newbatch/batch-007.json` | Batch 7 (items 7000-7999) |
| `https://tabcorp.industries/hr/newbatch/batch-008.json` | Batch 8 (items 8000-8999) |
| `https://tabcorp.industries/hr/newbatch/batch-009.json` | Batch 9 (items 9000-9999) |

### Images

| Endpoint | Description |
|----------|-------------|
| `https://tabcorp.industries/hr/pfp-compressed/pfp_NNNNN_.jpg` | Compressed JPGs (92KB-739KB each) |
| `https://tabcorp.industries/hr/pfp-lossless/pfp_NNNNN_.png` | Lossless PNGs (2MB-8.7MB each, ~9GB total) |

### Thumbnail Sizes
- 32px
- 64px
- 128px
- 256px
- 512px

### Rarity Guide Images
`https://tabcorp.industries/rarities/images/job-NNN.png` (NNN = job number 001-100)

### External APIs
| API | URL |
|-----|-----|
| Alchemy NFT API | `https://eth-mainnet.g.alchemy.com/nft/v3/demo/` |
| ENS Resolution | `https://api.ensideas.com/ens/resolve/` |

## Gallery Features

### Sort Options
- Newest
- Oldest
- Corporate Level
- Rarity (TabCorp Official)
- Rarity (OpenSea beta)
- Price Low-to-High
- Best Value (rarity-to-price ratio)

### View Modes
- Grid
- List
- NFT mode (iframe)

### Features
- Heatmap toggle
- Lightbox gallery
- Owner lookup
- Search
