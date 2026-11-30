# Image Use Design Rule

## Official Rule (Effective Immediately)

**No image shall be repeated if it only differs in color scheme (color vs. black & white) unless explicitly requested for thematic reasons.**

This rule applies to:
- ✅ Current website (all 8 show pages)
- ✅ All future updates
- ✅ Phase 2 performance photo integration
- ✅ Any subsequent image additions

## What This Means

### ❌ NOT ALLOWED (unless explicitly noted)
```
Page A: color (10 of 24)
Page A: bw (10 of 24)
```
Same image, same position in gallery, only difference is color treatment.

```
Page A Section 1: color (11 of 24)
Page A Section 2: color (11 of 24)
```
Same image repeated on same page even if in different sections.

### ✅ ALLOWED
```
Page A: color (10 of 24)
Page B: bw (10 of 24)
```
Same image on DIFFERENT pages is acceptable (portfolio consistency).

```
Page A: color (10 of 24)
Page A: color (11 of 24)
```
Different images on same page, even if expressions are similar (different image numbers = different shots).

```
Page A: color (10 of 24)
Page A: bw (3 of 24)
```
Color/B&W PAIR is OK if they're different images (different poses/angles).

## Explicit Exceptions (None Current)

Currently, no pages have explicit requests for color/B&W duplicates.

**To request an exception:**
- Must be for a specific thematic reason
- Document it in the page comments
- Example: `<!-- [INTENTIONAL: Images 10 color and B&W for ceremony formality contrast] -->`

## Why This Rule Exists

1. **Portfolio efficiency** - 48 images should showcase 48 different moments, not duplicate poses in different colors
2. **Visual variety** - Each location on the site should show different angles/expressions when possible
3. **Professional appearance** - Avoids looking like a "low effort" gallery with duplicate content
4. **Audience experience** - Visitors see more of your range instead of the same moments repeatedly

## Implementation for New Content

### When adding Phase 2 performance photos:
1. Get mix of color and B&W versions from photographer
2. Use DIFFERENT images in color and B&W (not the same pose twice)
3. If only one color/B&W version exists for a pose, use just that one
4. Never use both versions of the same performance moment on the same page

### When updating existing galleries:
1. Audit for any color/B&W pairs of same image number
2. If found, replace one with a different image
3. Maintain thematic consistency while adding variety

### When making future site changes:
1. Check all pages for accidental color/B&W duplicates
2. Use search for patterns like `color (X` and `bw (X` on same page
3. If both exist, ensure they're thematic intentional choices

## Audit Results - Current Status

### ✅ COMPLIANT PAGES (No color/B&W duplicates)
- **golden-spurs.html**: color (13) + bw (15) ✓ Different images
- **golden-hit-parade.html**: bw (1) + bw (17) ✓ Both B&W (different images)
- **gen-x-house-party.html**: color (9) + bw (22) ✓ Different images
- **the-vibe.html**: color (5) + color (1) ✓ Both color (different images)
- **best-of-one-man-cover-band.html**: color (1,3,5,9) ✓ All different
- **custom-show.html**: color (11,12) ✓ All different
- **index.html**: color (1) ✓ Single image

### ✅ FIXED - NOW COMPLIANT
- **weddings.html**: 
  - **Ceremony**: Now color (10) + color (3) ✓ Different images, both color
  - **Cocktail**: color (11) + color (12) ✓ Already compliant
  - **Reception**: color (1,2,4,7) ✓ All different
  - **Why Section**: Hidden performance slot ✓ Placeholder only

### Issues Fixed This Session
1. ✅ Removed bw (2 of 24) from Weddings Ceremony (created color/B&W duplicate with color 10/11 near-dupes)
2. ✅ Replaced broken bw (24 of 24) with bw (17 of 24) in Golden Hit Parade (file didn't exist)
3. ✅ Established design rule for future compliance

## Documentation

### For Code Comments
When a page intentionally breaks this rule (future special cases):
```html
<!-- [DESIGN RULE EXCEPTION: Intentional color/B&W pairing for thematic contrast] -->
```

### For Future Developers
- Always audit new images using this rule
- Run search: `grep -n "(color|bw) (\d+" *.html | grep -o "(\d\+ of"` to find potential duplicates
- Cross-reference image numbers on same page
- If same number appears in both color and B&W, evaluate thematic justification

## Testing Your Changes

To verify compliance:
1. For each page, list all gallery images by number
2. Check if any image number appears twice
3. If yes, verify one is NOT just a color/B&W duplicate
4. Document any exceptions with comments in HTML

## Future Integration Notes

### Phase 2 Performance Photos
When action shots from Natalie's live gig photos arrive:
- Ensure no same-pose color/B&W duplicates in final galleries
- Use this rule as template for selecting which versions to feature
- Maintain thematic consistency with existing studio photos

### Ongoing Content Updates
- Keep this document as reference
- Audit before committing changes
- Include in pull request descriptions if you're making image changes

---

**Rule Established**: November 29, 2026
**Status**: ✅ All current pages compliant
**Next Review**: When Phase 2 images arrive (estimated ~2 weeks)
