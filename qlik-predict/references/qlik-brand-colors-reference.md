# Qlik Brand Colors Reference for ML Strategy Reports

## Official Qlik Color Palette

| Color Name | Hex Code | Usage in Reports |
|------------|----------|------------------|
| **Qlik Green** | `#009845` | Primary brand color, highest priority badges, stat card gradients, CTA buttons, timeline markers |
| **Qlik Deep Blue** | `#19426C` | Header backgrounds, main section titles, dark accents, professional tone |
| **Qlik Ocean** | `#006580` | Medium priority badges, secondary headers (h3), gradients with Deep Blue |
| **Qlik Sky** | `#10CFC9` | Low/medium priority items, accent highlights, value metric gradients with Green |
| **Qlik Gray** | `#54565A` | Code block backgrounds, neutral text, borders |
| **Qlik Dusty Plum** | `#94579C` | Experiment type badges, feature category headers, accent color |
| **Qlik Mint** | `#4DB494` | Light green accent, stat card gradients with Green, subtle highlights |

## Color Usage Guidelines

### Header Section
```css
background: linear-gradient(135deg, #19426C 0%, #006580 100%);
```
- Deep Blue → Ocean gradient
- Professional, corporate feel
- Qlik brand identity

### Stat Cards
```css
background: linear-gradient(135deg, #009845 0%, #4DB494 100%);
box-shadow: 0 4px 15px rgba(0, 152, 69, 0.3);
```
- Green → Mint gradient
- Positive, growth-oriented
- Emphasizes business value

### Priority Badges
- **Highest Priority:** `#009845` (Qlik Green) - Most important, start here
- **High Priority:** `#006580` (Qlik Ocean) - Important, near-term
- **Medium Priority:** `#54565A` (Qlik Gray) - Optimize later

### Use Case Cards
```css
border-left: 5px solid #009845; /* Highest */
border-left: 5px solid #006580; /* High */
border-left: 5px solid #10CFC9; /* Medium */
```

### Code Blocks
```css
background: #54565A; /* Qlik Gray */
color: #e2e8f0; /* Light text for contrast */
```

### Timeline Visualization
```css
/* Vertical line */
background: linear-gradient(180deg, #009845 0%, #006580 100%);

/* Circular markers */
background: #009845;
border: 3px solid white;
```

### Section Headers
```css
h2 { 
    color: #19426C; /* Deep Blue */
    border-bottom: 3px solid #009845; /* Green underline */
}

h3 { 
    color: #006580; /* Ocean */
}
```

### Experiment Type Badges
```css
background: #94579C; /* Dusty Plum */
color: white;
```
- Binary Classification
- Regression
- Time Series
- Multiclass

### Value Metrics / ROI Sections
```css
background: linear-gradient(135deg, #009845 0%, #10CFC9 100%);
color: white;
```
- Green → Sky gradient
- Highlights financial impact
- Draws attention to business value

### Call-to-Action Section
```css
background: linear-gradient(135deg, #19426C 0%, #009845 100%);
color: white;
```
- Deep Blue → Green gradient
- Professional to growth
- Encourages action

### Feature Category Cards
```css
background: #f8f9fa; /* Light neutral */
border-left: 3px solid #94579C; /* Dusty Plum */
```

### Data Model Cards
```css
background: linear-gradient(135deg, #f5f7fa 0%, #e1e8ed 100%);
border-top: 4px solid #006580; /* Ocean */
```

## Accessibility Considerations

### Contrast Ratios (WCAG AA Compliant)

✅ **Good Contrast:**
- White text on #19426C (Deep Blue) - 9.2:1
- White text on #006580 (Ocean) - 6.8:1
- White text on #009845 (Green) - 4.5:1
- White text on #54565A (Gray) - 7.1:1

⚠️ **Check Carefully:**
- White text on #10CFC9 (Sky) - 2.3:1 (Use for backgrounds with dark text)
- White text on #4DB494 (Mint) - 2.8:1 (Use for backgrounds with dark text)

### Best Practices
1. Always use white text on Dark Blue, Ocean, Green, and Gray backgrounds
2. Use dark text (#19426C) on Sky and Mint backgrounds
3. Test color combinations before deploying
4. Provide sufficient color contrast for readability
5. Don't rely solely on color to convey information (use icons, text, borders)

## Example Color Combinations

### Professional Headers
```
Background: #19426C → #006580 gradient
Text: White
Subtitle: White with 90% opacity
```

### Success/Positive Metrics
```
Background: #009845 → #4DB494 gradient
Text: White
Numbers: White, bold
```

### Neutral Information
```
Background: #f8f9fa (light gray)
Border: #54565A (Qlik Gray)
Text: #19426C (Deep Blue)
```

### Code Examples
```
Background: #54565A (Qlik Gray)
Text: #e2e8f0 (light gray)
Comments: #4DB494 (Mint - greenish for code comments)
```

### Accent Highlights
```
Background: Transparent or white
Border: #94579C (Dusty Plum)
Text: #19426C (Deep Blue)
```

## Quick Reference: Where Each Color Appears

### Qlik Green (#009845)
- Primary stat cards
- Highest priority badges
- Timeline markers
- "Start Here" indicators
- Positive growth metrics
- Primary buttons

### Qlik Deep Blue (#19426C)
- Main header background
- H2 section titles
- Professional text
- Dark accents
- Corporate identity

### Qlik Ocean (#006580)
- Header gradients (with Deep Blue)
- High priority badges
- H3 subsection titles
- Medium-importance items
- Data model card borders

### Qlik Sky (#10CFC9)
- Medium priority badges
- Light accents
- Gradient highlights (with Green)
- Subtle backgrounds (with dark text)

### Qlik Gray (#54565A)
- Code block backgrounds
- Neutral borders
- Secondary text
- Technical elements

### Qlik Dusty Plum (#94579C)
- Experiment type badges
- Feature category borders
- Creative/ML-specific elements
- Purple accent throughout

### Qlik Mint (#4DB494)
- Stat card gradients (with Green)
- Light positive accents
- Subtle highlights
- Code comments

## Implementation Checklist

When creating a new ML Strategy Report, ensure:

- [ ] Header uses Deep Blue → Ocean gradient
- [ ] Stat cards use Green → Mint gradient
- [ ] Priority badges correctly colored (Green/Ocean/Sky)
- [ ] Code blocks use Gray background
- [ ] Section headers use Deep Blue with Green underline
- [ ] Timeline uses Green → Ocean gradient
- [ ] Experiment badges use Dusty Plum
- [ ] CTA section uses Deep Blue → Green gradient
- [ ] All text contrast ratios meet WCAG AA standards
- [ ] Report maintains consistent Qlik brand identity throughout

## Avoid These Common Mistakes

❌ Using generic blue/purple gradients (#667eea, #764ba2)
❌ Using non-Qlik greens (#28a745, #2ecc71)
❌ Using generic yellow warnings (#ffc107, #ffeb3b)
❌ Mixing Qlik colors with Bootstrap or Material Design colors
❌ Using Sky (#10CFC9) with white text (insufficient contrast)
❌ Overusing gradients (use strategically for impact)
❌ Inconsistent color usage across similar elements

## Brand Consistency

The Qlik color palette conveys:
- **Professionalism** (Deep Blue, Ocean)
- **Growth & Success** (Green, Mint)
- **Innovation** (Sky, Dusty Plum)
- **Reliability** (Gray)

Every ML Strategy Report should feel unmistakably "Qlik" through consistent color usage.
