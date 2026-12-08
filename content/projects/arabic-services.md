# Arabic Services (NPM Package)

## Overview

An open-source TypeScript NPM utility package with over 1.7k+ downloads, offering high-performance Arabic text processing, tashkeel (diacritics) stripping, normalization, and number-to-words conversion.

## Key Features

- **Tashkeel Removal**: Ultra-fast regex-optimized removal of all Arabic diacritical marks (Fat-hah, Dammah, Kasrah, Sukun, Tanween).
- **Text Normalization**: Standardizes variable Arabic character glyphs (Alef variations, Taa Marbuta vs Haa, Yaa vs Alef Maksura).
- **Dual Build Targets**: Published with ESM and UMD builds for seamless use across Node.js servers and browser clients.

## Installation & Usage

```bash
npm install arabic-services
```

```typescript
import { removeTashkeel, normalizeArabic } from 'arabic-services';

const raw = "بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ";
const cleaned = removeTashkeel(raw);
console.log(cleaned); // "بسم الله الرحمن الرحيم"
```
