# SteganoLab

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**An educational web-based platform for learning PNG steganography, LSB embedding, and steganalysis techniques.**

SteganoLab is a comprehensive, browser-based tool designed to teach the fundamentals of steganography through hands-on experimentation with Least Significant Bit (LSB) embedding in PNG images. Built for students, educators, and security enthusiasts, it combines practical encoding/decoding capabilities with visualization tools and steganalysis techniques.

Tool currently hosted at <a>https://lsb.hiddenprofessor.com</a>

---

## Features

### **Encode & Decode**
- **LSB Steganography**: Hide text or binary data inside PNG images using LSB embedding across RGB channels
- **Dual Embedding Modes**:
  - **Sequential**: Linear LSB embedding for simplicity
  - **Password-Based**: Pseudorandom positioning using seeded PRNG (Fisher-Yates shuffle)
- **Capacity Calculator**: Real-time feedback on available embedding space
- **Visual Comparison**: Side-by-side original vs. encoded image display
- **LSB Plane Visualization**: Grayscale representation of LSB patterns in original vs. encoded images

### **Steganalysis Tools**
- **Visual LSB Plane Extraction**: Visualize aggregate LSB activity across color channels
- **Chi-Square Test**: Statistical analysis of even/odd value pair distribution
- **Histogram Pairing Analysis**: Detect anomalies in color value frequency
- **RS Steganalysis**: Educational implementation of Regular/Singular group analysis
- **Sample Pair Correlation**: Measure LSB correlation patterns
- **Heuristic Likelihood Assessment**: Automated indicators (Low/Moderate/Elevated) based on entropy, normalized chi-square, RS differential ratios, and correlation metrics

### **Educational Content**
- **Interactive Learning Modules**:
  1. What is Steganography? (Short history, applications, covert channels)
  2. How LSB Works (Bit manipulation, visual demonstrations)
  3. PNG vs. JPEG (File format trade-offs, compression artifacts)
  4. Detection & Limitations (Statistical patterns, forensic techniques)
- **Comprehensive About Page**: Pedagogical principles, ethical considerations, academic references
- **Inline Explanations**: Contextual guidance throughout the interface

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and **npm** (or equivalent package manager)
- Modern web browser with JavaScript enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/steganolab.git
   cd steganolab
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:5173` (or the URL shown in terminal)

### Build for Production

```bash
npm run build
npm run preview
```

The optimized build will be output to the `dist/` directory.

---

## Usage

### Encoding a Message

1. Navigate to the **Encode** page
2. Upload a PNG image (JPEG not supported due to lossy compression)
3. Enter your message (text) or upload a file (binary data)
4. Choose embedding mode:
   - **Sequential**: Simple linear embedding
   - **Password-Based**: Randomized positions (requires password)
5. Click **Encode Message**
6. Download the stego image or analyze pixel modifications

### Decoding a Message

1. Navigate to the **Decode** page
2. Upload the stego PNG image
3. Select the same embedding mode used during encoding
4. Enter password if password-based mode was used
5. Click **Decode Message**
6. View extracted text or download binary payload

### Analyzing an Image

1. Navigate to the **Analyze** page
2. Upload a PNG image (clean or suspected stego image)
3. Click **Run Analyses**
4. Review steganalysis results:
   - LSB plane visualization
   - Chi-square statistical test
   - Histogram pairing anomalies
   - RS analysis metrics
   - Sample pair correlation
   - Heuristic likelihood assessment

---

## 🛠️ Technical Details

### Architecture
- **Framework**: Svelte 5 with Vite
- **Image Processing**: HTML5 Canvas API for pixel-level manipulation
- **Steganography Algorithm**: LSB embedding with 32-bit length header
- **PRNG**: Linear congruential generator (LCG) with simple hash seeding

### Key Implementation Details

**LSB Embedding**:
- Embeds data in the least significant bit of RGB channels (alpha channel skipped)
- 32-bit header stores payload length for extraction
- Sequential mode: `O(n)` linear iteration
- Password mode: `O(n)` Fisher-Yates shuffle for position generation

**Steganalysis**:
- Chi-square test compares even/odd value pair frequencies
- RS analysis identifies regular vs. singular pixel groups
- Sample pair correlation measures LSB neighborhood dependencies
- Heuristic thresholds calibrated for educational demonstration (not forensic-grade)

**Security Considerations**:
> ⚠️ **This tool is for educational purposes only.** The password-based mode randomizes embedding positions but **does not encrypt data**. For production use cases requiring confidentiality, combine steganography with proper encryption (e.g., AES-256) before embedding.

---

## Educational Use

SteganoLab is designed for:
- **University cybersecurity courses** (information hiding, digital forensics)
- **Security awareness training** (media verification, trust evaluation)
- **Self-directed learning** (hands-on experimentation with steganography)

### Pedagogical Approach
1. **Visual First**: LSB plane visualizations and pixel-level comparisons
2. **Progressive Complexity**: Sequential → password-based → steganalysis
3. **Transparency**: All algorithms and limitations explicitly documented
4. **Ethical Framing**: Strict educational context with ethical guidelines

---

## Contributing

Contributions are welcome! This project is maintained as an educational resource.

### Areas for Contribution
- Additional steganalysis algorithms (SPA, weighted stego, JPEG support)
- Improved PRNG seeding (SHA-256 integration)
- Performance optimizations (Web Workers for large images)
- Accessibility enhancements (ARIA labels, keyboard navigation)
- Localization (i18n support)

### Guidelines
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit changes with clear messages
4. Push to your fork and submit a pull request
5. Ensure all changes maintain educational clarity

---

## 📄 License

This project is licensed under the **MIT License** - see below for details:

```
MIT License

Copyright (c) 2025 Hidden Professor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## ⚠️ Disclaimer

**SteganoLab is intended strictly for educational and research purposes.** Users are responsible for ensuring compliance with applicable laws and ethical guidelines. The authors do not condone the use of steganography for illegal activities, including but not limited to:

- Circumventing security measures
- Concealing malicious payloads
- Violating intellectual property rights
- Unauthorized data exfiltration

Steganography is a dual-use technology. Use responsibly.

---

## 📧 Contact

For questions, suggestions, or educational inquiries:
- **GitHub Issues**
- **Educational Context**: This project is maintained under the *Hidden Professor* pseudonym as part of ongoing cybersecurity pedagogy research
