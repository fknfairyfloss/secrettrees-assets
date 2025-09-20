# SecretTrees Assets Repository

Static assets for SecretTrees.io platform using GitHub + jsDelivr CDN.

## 📁 Structure

```
assets/
├── videos/          # Header videos, promotional content
├── images/          # Logos, graphics, photos
└── marketing/       # Marketing materials, banners
```

## 🌐 CDN URLs

All assets are served via jsDelivr CDN:

```
https://cdn.jsdelivr.net/gh/fknfairyfloss/secrettrees-assets@main/assets/[folder]/[filename]
```

### Examples:
- **Header video**: `https://cdn.jsdelivr.net/gh/fknfairyfloss/secrettrees-assets@main/assets/videos/header-hero.mp4`
- **Logo**: `https://cdn.jsdelivr.net/gh/fknfairyfloss/secrettrees-assets@main/assets/images/logo.png`

## 🎯 Usage in Code

```javascript
const getStorageUrl = (fileType, fileName) => {
  const GITHUB_REPO = 'fknfairyfloss/secrettrees-assets';
  const BRANCH = 'main';
  
  switch (fileType) {
    case 'header_video':
    case 'marketing_asset':
      return `https://cdn.jsdelivr.net/gh/${GITHUB_REPO}@${BRANCH}/assets/${fileName}`;
    default:
      return supabase.storage;
  }
};

// Usage
const headerVideoUrl = getStorageUrl('header_video', 'videos/header-hero.mp4');
```

## 📊 Benefits

- ✅ 100% Free hosting
- ✅ Global CDN (fast worldwide)
- ✅ No bandwidth limits
- ✅ Version control for assets
- ✅ Easy updates via git push

## 🎬 Current Assets

- `assets/videos/header-hero.mp4` - Main header video for SecretTrees.io

---

**🌳 Part of the SecretTrees.io ecosystem**