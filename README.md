# Foundation Color Palette Visualization

A beautiful, interactive web visualization of foundation shades from Sephora and Ulta, organized by brand and displayed with their actual colors.

## Features

✨ **Beautiful Design**
- Modern glassmorphism UI with gradient backgrounds
- Smooth animations and hover effects
- Fully responsive design for all devices

🎨 **Color Visualization**
- 6,816+ foundation shades from major beauty brands
- Colors organized by brand (sorted by number of shades)
- Shades sorted from light to dark within each brand
- Actual hex colors extracted from product swatch images

📊 **Interactive Dashboard**
- Real-time statistics (total shades, brands, averages)
- Search functionality to filter brands
- Hover tooltips showing shade names and hex codes

🏷️ **Brand Coverage**
Includes popular brands like:
- bareMinerals (370 shades)
- Tarte (242 shades)
- Clinique (232 shades)
- SEPHORA COLLECTION (229 shades)
- MAC (185 shades)
- And many more...

## Data Source

This visualization uses data from [The Pudding's "The Naked Truth"](https://pudding.cool/2021/03/foundation-names) essay, which analyzed foundation naming conventions and color diversity. The dataset includes:

- Foundation shades scraped from Sephora and Ulta websites
- Programmatically extracted color information from swatch images
- HSL color space analysis for proper sorting
- Product names, descriptions, and shade identifiers

## How to View

1. **Local Development**: 
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`

2. **Direct File**: Open `index.html` in your web browser

## Technical Details

- **Frontend**: Vanilla HTML, CSS, and JavaScript
- **Data Format**: CSV file with hex colors and HSL values
- **Color Extraction**: Pre-processed using R packages (jpeg, magick, imager)
- **Responsive**: CSS Grid and Flexbox for adaptive layouts

## File Structure

```
├── index.html              # Main visualization website
├── foundation-names/       # Data directory
│   ├── allShades.csv      # Combined dataset with color information
│   ├── sephora.csv        # Raw Sephora data
│   ├── ulta.csv          # Raw Ulta data
│   └── README.md         # Original data documentation
└── README.md             # This file
```

## Color Processing

The visualization uses the pre-extracted color data from `allShades.csv`, which includes:
- **Hex codes**: For accurate color display
- **HSL values**: For intelligent sorting (light to dark)
- **Brand organization**: Grouped and sorted by shade count
- **Shade names**: Extracted from product descriptions

## Contributing

This is a data visualization project based on academic research. The original data collection and analysis was performed by [Amber Thomas](mailto:amber@pudding.cool) at The Pudding.

## License

Data used with attribution to The Pudding's original research. Visualization code is open source.

---

*Exploring the beautiful spectrum of foundation shades and the diversity (or lack thereof) in beauty product naming conventions.* 