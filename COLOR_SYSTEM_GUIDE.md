# Tangwar Foods - Color System Guide
## 60-30-10 Rule Implementation

---

## 🎨 **COLOR PALETTE**

### **PRIMARY - Yellow (10% - Accent/Highlights)**
- **Main Yellow**: `#F4D03F` - Primary brand color
- **Light Yellow**: `#F7DC6F` - Gradients, light accents
- **Dark Yellow**: `#E6C435` - Hover states, depth

**Where to Use:**
- ✅ Hero carousel overlay (45-50% opacity)
- ✅ Footer background
- ✅ Product "Order Now" buttons
- ✅ Navigation link underlines (hover)
- ✅ Carousel indicators (active state)
- ✅ Team photo backgrounds
- ✅ Form focus borders (optional)

---

### **SECONDARY - Green (30% - Sections/Cards)**
- **Main Green**: `#5CB85C` - Freshness, farming
- **Light Green**: `#7ED67E` - Light accents
- **Dark Green**: `#4A9B4A` - Depth, shadows
- **Muted Green**: `rgba(92, 184, 92, 0.1)` - Subtle backgrounds

**Where to Use:**
- ✅ Mission section background
- ✅ Card hover borders
- ✅ Form input focus borders
- ✅ Subtle section accents
- ✅ Feature card hover states

---

### **TERTIARY - Blue (Text/Trust/Professional)**
- **Main Blue**: `#1A3C8E` - Trust, professionalism
- **Light Blue**: `#2A4C9E` - Light accents
- **Dark Blue**: `#0F2C6E` - Depth, hover states

**Where to Use:**
- ✅ All section titles/headings
- ✅ Primary CTA buttons ("View Products", "Contact Us")
- ✅ Navigation links (active/hover)
- ✅ Text on yellow backgrounds
- ✅ Product card titles
- ✅ Feature card titles
- ✅ Team member names

---

### **NEUTRAL - White (60% - Backgrounds)**
- **Pure White**: `#FFFFFF` - Main backgrounds
- **Off-White**: `#FAFAFA` - Subtle backgrounds
- **Light Gray**: `#F5F5F5` - Borders, separators

**Where to Use:**
- ✅ Main page backgrounds (60% of page)
- ✅ Card backgrounds
- ✅ Navigation bar
- ✅ About section
- ✅ Products section
- ✅ Team section
- ✅ Contact section
- ✅ Form inputs

---

## 📐 **60-30-10 RULE BREAKDOWN**

### **60% - White/Neutral Backgrounds**
- Main content areas
- Card backgrounds
- Section backgrounds (About, Products, Team, Contact)
- Navigation bar
- Form inputs

### **30% - Green Accents**
- Mission section background
- Card hover states
- Form focus states
- Subtle accents throughout

### **10% - Yellow Highlights**
- Footer
- Product buttons
- Navigation underlines
- Carousel indicators
- Hero overlay (with transparency)

---

## 🎯 **WHITE SPACE STRATEGY**

### **Purpose:**
Prevent color vibration between Yellow and Blue by creating visual breathing room.

### **Implementation:**

1. **Padding & Margins:**
   - Section padding: `100px 0` (increased from 80px)
   - Card gaps: `2.5rem` (increased from 2rem)
   - Grid gaps: `2.5rem` minimum

2. **Borders:**
   - Light gray borders (`#F5F5F5`) on cards
   - Creates separation without harsh lines
   - Transitions to green on hover

3. **Spacing Between Elements:**
   - Minimum 2rem between colored elements
   - White space between Yellow and Blue sections
   - Generous padding in cards and containers

4. **Visual Hierarchy:**
   - White backgrounds create "resting zones"
   - Colored sections (Green/Yellow) are "accent zones"
   - Blue text on white = high contrast, no vibration

---

## 🎨 **COLOR COMBINATIONS**

### **Safe Combinations (No Vibration):**
- ✅ Blue text on White background
- ✅ Blue text on Yellow background (with white shadow)
- ✅ White text on Green background
- ✅ White text on Blue background
- ✅ Yellow on White (with spacing)

### **Avoid Direct Adjacency:**
- ❌ Yellow background directly next to Blue text (add white space)
- ❌ Blue background directly next to Yellow (add white space)
- ❌ High saturation colors touching (use borders/spacing)

---

## 📱 **RESPONSIVE CONSIDERATIONS**

- Colors maintain same hierarchy on mobile
- White space may reduce slightly (padding: `60px 0` on mobile)
- Touch targets (buttons) maintain color contrast
- Text remains readable on all backgrounds

---

## 🔧 **QUICK REFERENCE**

```css
/* Primary Yellow (10%) */
background: var(--primary-yellow);
color: var(--text-on-yellow);

/* Secondary Green (30%) */
background: var(--secondary-green);
color: var(--text-on-green);

/* Tertiary Blue (Text) */
color: var(--tertiary-blue);
background: var(--tertiary-blue);

/* Neutral White (60%) */
background: var(--neutral-white);
color: var(--text-primary);
```

---

## ✅ **HERO SECTION FIX**

The hero carousel overlay now uses:
- Yellow overlay: `rgba(244, 208, 63, 0.45-0.5)` - 45-50% opacity
- Subtle green blend: `rgba(92, 184, 92, 0.05-0.08)` - 5-8% for harmony
- Backdrop blur: `0.5px` for smooth blending
- Image filter: `brightness(0.9) contrast(1.1)` for better image integration

This creates a harmonious blend that:
- ✅ Maintains brand yellow presence
- ✅ Allows images to show through
- ✅ Creates smooth transitions
- ✅ Prevents color vibration

---

**Last Updated:** 2025
**Designer:** Professional UI/UX Color System Implementation
