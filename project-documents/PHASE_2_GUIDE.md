# Phase 2: Performance Images Integration Guide

## Quick Reference

When the performance images from Natalie's live gig arrive (~2 weeks), follow this guide to integrate them seamlessly.

---

## 📍 Performance Slot Locations

### 1. Weddings Page - Reception Section
**File**: `weddings.html` (line ~95)
**Current placeholder**: Empty `<div class="performance-slot"></div>`
**Purpose**: Show live performance during wedding reception entertainment
**Suggested images**: 2-3 performance shots showing energy and engagement
**Gallery type**: `gallery-2` or `gallery-3`

### 2. Weddings Page - Why Couples Choose Section
**File**: `weddings.html` (line ~105)
**Current placeholder**: Empty `<div class="performance-slot"></div>` after wedding-reasons div
**Purpose**: Visual proof of professional performance capability
**Suggested images**: 1-2 high-quality performance shots showing professionalism
**Gallery type**: `gallery-2` (to match the section width)

### 3. Gen X House Party - CTA Section
**File**: `gen-x-house-party.html` (line ~25)
**Current placeholder**: Empty `<div class="performance-slot"></div>` after button
**Purpose**: Show energetic live performance matching Gen X theme
**Suggested images**: 2-3 dynamic performance shots with audience engagement
**Gallery type**: `gallery-2` or `gallery-3`

### 4. Best of One-Man Cover Band - CTA Section
**File**: `best-of-one-man-cover-band.html` (line ~27)
**Current placeholder**: Empty `<div class="performance-slot"></div>` after button
**Purpose**: Demonstrate versatility with live performance footage
**Suggested images**: 2-3 performance shots showing different songs/moods
**Gallery type**: `gallery-2` or `gallery-3`

---

## 🔄 Implementation Steps

### Step 1: Prepare Performance Images
- [ ] Receive photos from Natalie (photographer)
- [ ] Rename to: `perf (1 of X)_websize.jpg`, `perf (2 of X)_websize.jpg`, etc.
- [ ] Optimize for web (ensure under 500KB each)
- [ ] Copy to `/images/` directory

### Step 2: Create Gallery Markup
Replace each `<div class="performance-slot"></div>` with:

```html
<div class="image-gallery gallery-2">
  <figure class="gallery-item">
    <img src="images/perf (1 of X)_websize.jpg" alt="[Descriptive alt text]" />
  </figure>
  <figure class="gallery-item">
    <img src="images/perf (2 of X)_websize.jpg" alt="[Descriptive alt text]" />
  </figure>
</div>
```

**For gallery-3 (3 images)**:
```html
<div class="image-gallery gallery-3">
  <figure class="gallery-item">
    <img src="images/perf (1 of X)_websize.jpg" alt="[Descriptive alt text]" />
  </figure>
  <figure class="gallery-item">
    <img src="images/perf (2 of X)_websize.jpg" alt="[Descriptive alt text]" />
  </figure>
  <figure class="gallery-item">
    <img src="images/perf (3 of X)_websize.jpg" alt="[Descriptive alt text]" />
  </figure>
</div>
```

### Step 3: Write Descriptive Alt Text
Alt text should follow this pattern:
> `Nate Southerland performing live [specific context] with [instrument/audience interaction]`

**Examples**:
- `Nate Southerland performing live at venue with acoustic guitar during audience engagement moment`
- `Nate Southerland playing guitar on stage with dynamic energy and audience connection`
- `Nate Southerland performing live Gen X hits at private event with full audience participation`

### Step 4: Test Each Page
- [ ] Load each page in browser
- [ ] Verify images display correctly
- [ ] Check responsive layout on mobile (resize to <640px)
- [ ] Verify gallery items maintain 4:5 aspect ratio
- [ ] Test on different browsers (Chrome, Firefox, Safari, Edge)

### Step 5: Optimize Performance
- [ ] Run Lighthouse audit on each page
- [ ] Verify image loading time acceptable
- [ ] Check no console errors
- [ ] Test on slow connection (Chrome DevTools throttling)

### Step 6: Deploy to Production
- [ ] Commit changes: `git add .`
- [ ] Commit message: `Add performance photos to gallery pages (Phase 2)`
- [ ] Push to repository
- [ ] Deploy to hosting

---

## 🎨 CSS Reference (Already Configured)

No CSS changes needed! The framework is ready. Reference for understanding:

```css
.image-gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);  /* Can be 3 or 4 for gallery-3/4 */
  gap: 1.5rem;
  margin: 3rem 0;
}

.gallery-item {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  aspect-ratio: 4 / 5;  /* Portrait orientation */
}

.gallery-item img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;  /* Fills space while maintaining aspect ratio */
}

/* Mobile responsiveness */
@media (max-width: 640px) {
  .image-gallery {
    grid-template-columns: 1fr;  /* Single column on mobile */
  }
}
```

---

## 📋 Recommended Image Distribution

### Weddings (3 performance photos)
- Reception section: 2 high-energy performance shots
- Why section: 1 professional performer shot (wider angle or crowd perspective)
- **Total**: 3 images

### Gen X House Party (2-3 performance photos)
- CTA section: 2-3 dynamic performance shots showing energy
- **Total**: 2-3 images

### Best of One-Man Cover Band (2-3 performance photos)
- CTA section: 2-3 versatile performance shots
- **Total**: 2-3 images

**Total performance photos needed**: 7-9 images

---

## 🛠️ Common Issues & Solutions

### Images Not Displaying
- Check file path: `src="images/perf (X of X)_websize.jpg"`
- Verify image files exist in `/images/` directory
- Check browser console for 404 errors

### Aspect Ratio Issues
- Ensure aspect-ratio: 4:5 is maintained in image metadata
- If needed, crop images in Lightroom/Photoshop before export
- Never override aspect-ratio in CSS

### Mobile Layout Issues
- Test with Chrome DevTools (F12 → Toggle Device Toolbar)
- Verify media query applies at <640px
- Clear browser cache (Ctrl+Shift+Delete)

### Image Quality Issues
- Verify exported images are at least 1200x1500px
- Use web-optimized compression (not too aggressive)
- Check image quality in multiple browsers

---

## 📐 Image Specifications

### Technical Requirements
- **Format**: JPG (web-optimized)
- **Resolution**: Minimum 1200x1500px (4:5 aspect ratio)
- **File size**: Under 500KB each
- **Color**: Color or B&W (consistent within gallery)
- **Quality**: High contrast, well-lit, sharp focus

### Naming Convention
- `perf (1 of X)_websize.jpg`
- `perf (2 of X)_websize.jpg`
- etc.
- **X** = total number of performance images

### Export Settings (Photoshop/Lightroom)
- Quality: 85-90% for JPG
- Dimension: 1200x1500px or larger
- Color profile: sRGB (web standard)
- Metadata: Include copyright, preserve description for alt text

---

## ✅ Pre-Deployment Checklist

Before pushing to production:

- [ ] All 4 performance slots filled with new images
- [ ] Alt text written for all images
- [ ] Images optimized for web
- [ ] All pages tested in browser
- [ ] Mobile responsiveness verified
- [ ] No console errors or warnings
- [ ] Lighthouse score maintained (90+)
- [ ] All image paths correct
- [ ] Git diff reviewed before commit
- [ ] Deployment checklist completed

---

## 📞 Support Reference

**Files to Edit**:
- `weddings.html` - 2 performance slots
- `gen-x-house-party.html` - 1 performance slot
- `best-of-one-man-cover-band.html` - 1 performance slot
- No CSS changes needed!

**Documentation**:
- `IMAGE_PLACEMENT_GUIDE.md` - Original placement recommendations
- `IMPLEMENTATION_STATUS.md` - Current implementation details
- `PHASE_1_COMPLETE.md` - Phase 1 completion summary

**Questions?**
Refer to the HTML comments marked `<!-- [RESERVED FOR PHASE 2] -->` in each file for exact locations.

---

## 🎉 Expected Result

Once complete, the website will feature:
- Professional performance photography throughout
- Visual proof of live performance capability
- Thematic consistency with portfolio images
- Engaging visual experience for potential clients
- Ready-to-book confidence for venue/event planners

Estimated time to complete: **30-45 minutes**
