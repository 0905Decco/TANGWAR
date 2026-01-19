# Tangwar Foods Website

## File Structure

```
tangwar/
├── index.html          (Main HTML file)
├── styles.css          (All CSS styles)
├── script.js           (All JavaScript functionality)
├── images/             (All image files)
│   ├── TAN 1.png
│   ├── TAN 2.jpg
│   ├── TAN 3.jpg
│   ├── TAN 4.jpg
│   ├── TANGWAR LOGO TEXT.svg
│   ├── TANGWAR LOGO.svg
│   └── ... (other images)
├── COLOR_SYSTEM_GUIDE.md (Color system documentation)
└── README.md           (This file)
```

## Important Notes for Upload

### 1. **File Paths**
- All image paths use URL encoding for spaces (e.g., `TAN%201.png` instead of `TAN 1.png`)
- Ensure all files are in the same directory structure when uploading

### 2. **Carousel Functionality**
- The carousel JavaScript is wrapped in `DOMContentLoaded` to ensure it loads after the page
- Make sure `script.js` is loaded at the end of the `<body>` tag
- The carousel automatically cycles every 5 seconds

### 3. **Browser Cache Issues**
If changes don't show up:
- **Hard refresh**: Ctrl+F5 (Windows) or Cmd+Shift+R (Mac)
- **Clear browser cache**
- **Check browser console** (F12) for any JavaScript errors

### 4. **Required Files**
When uploading, make sure these files are included:
- ✅ `index.html`
- ✅ `styles.css`
- ✅ `script.js`
- ✅ `images/` folder with all images
- ✅ All SVG logo files

### 5. **Testing Checklist**
Before uploading:
- [ ] All image paths work (check for 404 errors in console)
- [ ] Carousel cycles automatically
- [ ] Indicators are clickable
- [ ] Smooth scroll navigation works
- [ ] Mobile menu works
- [ ] All buttons function correctly

## Troubleshooting

### Carousel Not Working?
1. Open browser console (F12)
2. Check for JavaScript errors
3. Verify `script.js` is loading (Network tab)
4. Ensure `.hero-slide` elements exist in HTML
5. Check that CSS `.active` class is applied

### Images Not Loading?
1. Verify image file names match exactly (case-sensitive)
2. Check that images folder exists
3. Ensure spaces in filenames are URL-encoded (`%20`)
4. Check browser console for 404 errors

## Color System
See `COLOR_SYSTEM_GUIDE.md` for complete color palette and usage guidelines.

## Support
If issues persist after upload, check:
- Server file permissions
- File encoding (should be UTF-8)
- Web server configuration
