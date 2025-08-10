# Responsive-Website-Example

##  Steps Followed :-

1. **Opened HTML page in VS Code**
   - Loaded the existing desktop-only HTML file.

2. **Identified Fixed-Width Elements**
   - Checked for elements with `width: px` and large images that break layout on smaller screens.

3. **Added Media Queries**
   - Used `@media screen and (max-width: 768px)` to apply changes for mobile devices.

4. **Adjusted Layout**
   - Changed multi-column layouts into a single column on mobile.
   - Reduced padding and font sizes for better readability.

5. **Responsive Navigation**
   - Converted horizontal navigation to a vertical stack for small screens.

6. **Tested Responsiveness**
   - Used Chrome DevTools Device Toolbar to simulate various mobile devices.

7. **Fixed Overflow Issues**
   - Added `overflow-x: hidden` to prevent unwanted scrolling.

8. **Ensured Images Scale Properly**
   - Used `max-width: 100%; height: auto;` for all images.

---

##  Example Media Query Used
```css
@media screen and (max-width: 768px) {
  .container {
    flex-direction: column;
  }
  .navbar ul {
    flex-direction: column;
    align-items: center;
  }
  img {
    max-width: 100%;
    height: auto;
  }
}
